---
status: accepted
date: 2026-10-17
decision-makers: asmith
consulted: []
informed: []
---

# ADR-0070: `Queue` port with Cloudflare Queues and RabbitMQ adapters

## Context and Problem Statement

Plane dispatches 49 Celery `@shared_task`s (32 task modules) over RabbitMQ (with Redis as result/cache layer) from `apps/api/plane/bgtasks` **[S]**: activity
recording, notifications, webhooks, emails, versioning, link crawling. The target replaces Celery/RabbitMQ with Cloudflare Queues on the
CF adapter set, and must keep a self-hosted adapter (ADR-0002). The interview ([I] round 3) decided "Queues + Workflows + Cron Triggers"
for CF and portability via interfaces ("Queues vs RabbitMQ").

## Decision Drivers

* Same producer/consumer code on both adapter sets.
* At-least-once delivery with idempotent consumers (events come from the transactional outbox, ADR-0046).
* Retries with backoff, dead-letter handling, bounded concurrency.
* Message payloads must stay small (references, not blobs).
* Not a Celery-compat layer: avoid porting Celery semantics (ETA/countdown chains) 1:1.

## Considered Options

* Option 1: Narrow `Queue` port (publish, batch consume with ack/retry/delay, DLQ) with Cloudflare Queues and RabbitMQ adapters
* Option 2: Wide "Celery-compatible" task API (named tasks, `apply_async`, countdown, chains) with adapters
* Option 3: DB-backed queue (outbox table polled) on both sets, no broker
* Option 4: Cloudflare Queues only (no self-hosted adapter)

## Decision Outcome

Chosen option: **Option 1**, because it matches the interview decision, keeps the port small enough to implement twice, and pushes
workflow-shaped needs (long, multi-step, sleep/retry) to the Workflow port (ADR-0071) instead of re-creating Celery chains.
Source: interview round 3.

Port sketch:

```rust
// crate: thrust-ports (round 25: Rust sketch; replaces the earlier TypeScript sketch)
pub struct SendOpts { pub delay: Option<Duration>, pub idempotency_key: Option<String>, pub ordering_key: Option<OrderingKey> }

#[async_trait]                      // Send futures on every target (round 26, ADR-0002): Cloudflare adapters wrap JS futures in SendFuture
pub trait Queue: Send + Sync {
    async fn send(&self, topic: Topic, msg: Envelope, opts: SendOpts) -> Result<(), QueueError>;
    async fn send_batch(&self, topic: Topic, msgs: Vec<Envelope>) -> Result<(), QueueError>; // ≤100 msgs / 256 KB
}

#[async_trait]
pub trait QueueConsumer: Send + Sync {           // driving adapter registers handlers
    async fn handle(&self, batch: Vec<Delivery>) -> Result<(), ConsumerError>; // per-message ack()/retry(Duration)
}
```

`Envelope` carries `{id, type, tenantId, occurredAt, traceId, schemaVersion, payload}` (contract in ADR-0046).

### Consequences

* Good, because Cloudflare Queues provides batching (`max_batch_size`, `max_batch_timeout`), `max_retries`, `retry_delay`,
  `dead_letter_queue`, and `max_concurrency` as consumer settings (wrangler configuration docs); RabbitMQ has equivalents (prefetch,
  DLX, TTL).
* Good, because retention is configurable 60 s–14 days (default 4 days; 24 h on Workers Free, CF changelog) — adequate for outbox relays.
* Bad, because semantics differ at the edges (ordering, delay maximums, visibility); the contract suite must pin the common subset:
  **at-least-once, ordering only per `ordering_key` (see below), message ≤ 128 KB, batch ≤ 100 messages / 256 KB, delay ≤ 86,400 s (24 h, the Cloudflare maximum; RabbitMQ needs the delayed-message plugin or TTL + dead-letter exchange to match)**.
* **Ordering mechanism (round 25; owner: ordering per work item only, Q-0070.2).** The producer sets `ordering_key = (workspace_id, entity_id)`. Cloudflare Queues has no ordering primitive, so the CF adapter guarantees order by **single-consumer-per-key**: either routing keyed messages through a Durable Object that serialises them, or a **per-entity sequence number checked by the consumer** (stale/out-of-order messages are retried with a short delay). RabbitMQ uses a **consistent-hash exchange or single-active-consumer** per key. Un-keyed messages carry no ordering guarantee. The same rule is referenced from ADR-0046.
* Neutral: pull consumers exist for off-Cloudflare consumption (up to 5,000 msg/s per queue, batch ≤ 100, visibility timeout ≤ 12 h) —
  a possible bridge if a self-hosted worker must consume a CF queue.

### Confirmation

* Port contract suite (ADR-0121): publish/consume, retry→redelivery, DLQ after N failures, delayed delivery, idempotent re-delivery,
  against workerd/Miniflare Queues and RabbitMQ testcontainer.
* Lint rule (e.g. `cargo-deny` bans / a workspace dependency check): no direct Cloudflare `worker::Queue` or RabbitMQ client (`lapin`) imports outside adapter crates.

## Pros and Cons of the Options

### Option 1: Narrow port, two adapters

* Good, because small surface; semantics documented once.
* Bad, because features Celery gave for free (ETA, rate limits, chains) must be handled elsewhere (Workflow/Cron/consumer logic).

### Option 2: Celery-compatible wide API

* Good, because eases porting of the 32 task modules.
* Bad, because Cloudflare Queues cannot natively express ETA/chains/rate limits, so the adapter would emulate them, hiding costs.

### Option 3: DB-backed queue

* Good, because trivially portable and transactional with the outbox.
* Bad, because polling load on the system-of-record DB (Hyperdrive/D1) and no native DLQ/backoff; throughput ceiling.

### Option 4: CF Queues only

* Good, because least work.
* Bad, because violates ADR-0002.

## Update — interview round 20 (2026-10-18)

Ordering is guaranteed **only per work item** (per-item key where needed) (Q-0070.2).

## Update — review fixes, round 25 (2026-10-18)

* Rust sketch replaces the TypeScript one (ADR-0006); Cloudflare Queues limits verified in the independent review: **message ≤ 128 KB, batch ≤ 100 messages / 256 KB, delay 0–86,400 s, retention 60 s–14 d** — this **closes Q-0070.1**; `Envelope` payloads stay small (IDs, not content).
* The ordering mechanism for Q-0070.2 is named (per-`(workspace_id, entity_id)` key; single consumer per key). The earlier "no ordering guarantee" common subset is narrowed accordingly.
* Note: `workers-rs` marks Queues as beta (feature flag `queue`); confirmed by spike 0001.

## Update — spike results, round 26 (2026-10-18)

The `?Send` sketch above is corrected: ports return `Send` futures (ADR-0002).

Spike 0001 evidence (`[tested]` on local workerd and wrangler's Queues emulation only): the producer (`send_raw`) and the consumer (`#[event(queue)]`) are native in workers-rs 0.8.7 (the `queue` feature is marked beta upstream). **Send messages as JSON text:** passing a struct through serde-wasm-bindgen turns `serde_json::Value` objects into JS `Map`s that `JSON.stringify` renders as `{}` (derived from reading the code, not reproduced); text encoding avoids it. Consumer idempotency on `event_id` is verified by a redelivery test (the first "exactly once" test was vacuous and is now backed by a mutation control). Measured create-to-activity delivery was about 1.05 s with `max_batch_timeout = 1`, which is probably a batching floor (not varied, local only).

**Not tested:** `retry_with_options`, `max_retries`, the DLQ, the 128 KB message ceiling (Q-0070.1 stays as verified from the vendor docs), real delivery semantics, and ordering. Cloudflare Queues has no ordering primitive, so the per-key mechanism above (a single consumer per key through a DO, or a per-entity sequence check) still has to be built and tested.

## Update — review round 29 (2026-10-19)

Per FR-05 (`reviews/2026-10-19-fable-architecture-review.md`; the owner's decision is its §5 table: apply now, all five cuts), the self-hosted `Queue` adapter is the transactional outbox (ADR-0046) in a single process: the in-process fast path after commit, plus the sweeper. RabbitMQ and `lapin` are dropped from the self-hosted set. The Cloudflare adapter stays Cloudflare Queues.

This is the shape the native server already runs: `crates/thrust-server/src/main.rs:57` wires `MemoryQueue`, which hands each message to the in-process consumer through `Background` (`crates/thrust-adapters-memory/src/lib.rs:298-326`), and the sweeper is an in-process timer (`crates/thrust-server/src/main.rs:93-106`, enabled by `THRUST_SWEEP_INTERVAL_SECS`; ADR-0072). "Single process" is the recorded self-hosted shape. A broker is reconsidered only when a second native process exists. Ordering per key (Q-0070.2) is trivial in-process, because one process sees every key: the adapter serialises delivery per `ordering_key` locally, with no consistent-hash exchange and no single-active-consumer. Today's `MemoryQueue` spawns one task per message and does not do this yet.

This supersedes the Decision's RabbitMQ adapter, the RabbitMQ sentences in the Consequences (prefetch, DLX and TTL equivalents; the delayed-message plugin; the consistent-hash exchange), the RabbitMQ testcontainer in the Confirmation, and the `lapin` part of its lint rule. Option 3's "polling load" objection does not apply to the self-hosted set: the outbox sweeper already polls the database every minute. Workflow-shaped needs no longer go to ADR-0071: long jobs are queue messages with a `jobs` table and idempotent steps (ADR-0071, round 29).

Per FR-21 (`reviews/2026-10-19-fable-architecture-review.md`; the owner's decision is its §5 table, backlog, and answers Q-0006.5), the consumer's failure policy is decided by what the failure means for the message. `EventConsumer::handle` returns a `ConsumerError`, which the sketch above names and the port did not have: `Permanent` (the message is wrong, so delivering it again cannot help) is set aside at once, `Transient` (something the consumer needed was not there) is delivered again with a growing delay and set aside when the deliveries run out, and a body that is not an event is set aside as raw text before it is acknowledged, instead of being acknowledged and dropped. Natively the dead letters are a `dead_letters` table. Issue #53 built it; the next section says what it settled.

## Update — issue #53 (2026-11-18)

Issue #53 built the FR-21 policy of the round-29 note, on the in-process queue (native, and the Worker's in-memory target) and on the Worker's consumer of Cloudflare Queues alike.

| What arrives | What happens |
|---|---|
| a body that is not an event | set aside at once, as it came, with no event id; the consumer is not asked |
| an event the consumer accepts | acknowledged |
| `Permanent`: `Invalid` (an event with no `project_id`), `NotFound`, the authorization errors, `TooLarge` | set aside at once |
| `Transient`: `Internal` (every port error reaches core as this), `Upstream`, `RateLimited`, `Conflict` | delivered again after 5, 10 and 20 s; set aside at its fourth delivery |

What it settled where the note and the code could have differed:

* **The kind is chosen in core, by variant, in `consumer_error`**, whose `match` names every `CoreError` and has no wildcard arm, so a new variant cannot be added without a decision. A database that is down is transient and a message with no `project_id` is permanent, which is what matters. One known misclassification: a history row for a work item the adapter does not have comes back as `DbError::Backend`, so it is transient. It is delivered four times and then set aside with its reason, which costs three retries and loses nothing.
* **`MAX_DELIVERIES` is 4**: the first delivery and three retries. The Worker's `max_retries = 3` is the same number, so Cloudflare's own limit only backs the policy up, and the deploy parity test reads the constant from `thrust-ports` and holds both configs to it.
* **One policy, in `thrust-ports`:** `disposition` and `retry_delay` decide for every adapter, and `settle` and `settle_dead_letter` are the Worker's side (decode, ask, decide; and read the dead-letter queue), so the Worker is a shell that reads a message and acts. They are tested natively.
* **Setting aside is a row of `dead_letters`** (migration 0020; no tenant, because a body that does not decode names none). Its `id` is the queue's own id for the message, so a message delivered again is one row. `attempts` is nullable: Cloudflare's dead-letter queue starts the count again (research 0004, F4), so a message the queue moved there has none. Text is stored with a NUL replaced by U+FFFD, because Postgres cannot store one and a body is whatever a producer sent.
* **The Worker sends a `DeadLetterMessage` to the dead-letter queue and consumes that queue itself**, and does not write the row from the events handler. One writer then makes the same row whether the Worker set the message aside or Cloudflare moved it after its retries, and a failed database write is delivered again (the queue holds the message) and not lost. A message near the 128 KB ceiling cannot be wrapped (the wrapper adds the reason and escaping): it reaches the table by Cloudflare's backstop, with no count and no reason.
* **A dead letter whose own write fails four times is lost** on the in-process queue, which counts it (`MemoryQueue::lost_count`); on the Worker the dead-letter queue's consumer has `max_retries = 10` and nothing behind it. Nothing reads the count yet.
* **A queue has one active consumer**, so the Worker now owns each environment's dead-letter queue: check that nothing else is attached before the first deploy of a build that consumes it.

The test that holds it, `permanent_consumer_error_is_dead_lettered_without_retry`, runs on every contract target against `GET /internal/dead-letters` (test routes, the admin token), with `worker_bindings_undecodable_message_is_dead_lettered` for the body that is not an event, which only a probe can send (`/internal/inject-event` takes a valid envelope). The planted `mutant_invalid_is_transient` is its control. What is not shown is in `docs/src/testing/status.md`, G-47.

## Open Questions

* Q-0073 — which tasks are Queue consumers vs Workflow vs Cron vs sync (mapping in ADR-0073).
* Q-0070.1 — **closed (round 25)**: 128 KB per message in the common subset.
* Q-0070.2 — **answered (round 20)**: ordering per work item only; mechanism above.

## More Information

* Plane: `apps/api/plane/celery.py`, `plane/bgtasks/*`; compose service `plane-mq` (rabbitmq 3.13.6).
* CF: Queues pull consumers <https://developers.cloudflare.com/queues/configuration/pull-consumers/>; wrangler config (queue consumer settings).
* Related: [[ADR-0002]], [[ADR-0046]], [[ADR-0071]], [[ADR-0073]], [[ADR-0121]].

## Design qualification note — 2026-12-10

Q-0070.2 remains answered: per-work-item ordering is required. Neither an ordering hint, unordered Queue delivery nor native task-per-message spawning demonstrates it. Open Q-0070.3 compares transaction-assigned per-entity sequence with gap/late handling and a serialized design that establishes source order; serialization of already reordered arrivals alone is insufficient. Relaxation for named commutative consumers requires owner approval. `APP-EVENTS` needs reversed mutations, independent keys/tenants, duplicates, partial history, lost acknowledgements, restart, gaps, poison, retention and starvation controls; projection owner unassigned. This note records an open qualification and does not change this ADR’s approval status.
