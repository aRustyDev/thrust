# Worker specifications and crossings

Input `44fcc450c0acc8f86dbfac1204bb00c21de756cb`. These are proposed specifications grounded in committed code and decisions, not evidence of live deployment. [System](../system.md) · [Inventory](../inventory.md) · [flows and states](flows.md). Independent review at the resulting exact candidate is required.

| ID | Deployment / status | Spec |
|---|---|---|
| W-APP | Application Worker; one P0/M2 composition (#43), with embedded relay, activity, jobs and maintenance | [Application](application.md) |
| W-EDGE | Edge routing Worker; current code, deployment qualification environment-specific | [Edge](edge.md) |
| W-PROV | Access-protected preview provisioner; current legacy schema interface, isolated controller proposed | [Provisioner](provisioner.md) |
| W-MIG | Preview migration executor; present but closed by default | [Migration executor](migration.md) |
| W-COL | Separate collaboration Worker and Yrs DO accepted when P1 room lands; implementation gated | [Collaboration](collaboration.md) |

External delivery is a candidate only; no separate Worker is approved. The Workflow shim/port is withdrawn. K2 and D1 are not current authority. [Disposition ledger](../dispositions.md) records split criteria and native differences.

## Crossing register

Version names marked **open** require agreement and are not implemented schema claims. Rejection, retries and settlement belong to the receiving operation, not this register alone.

| ID | Producer → consumer; interface/version | Authentication and authority | Settlement, replay and evidence |
|---|---|---|---|
| X-01 | Browser/API client → W-EDGE → W-APP; HTTP, Plane compatibility and v1 route contracts | Edge validates opt-in Access audience and signed pin; W-APP independently authenticates session or API key and scope. | HTTP response; selected upstream error is returned, not production failover. [Edge](edge.md), [app](application.md), #44–46/#58. |
| X-02 | W-APP → Postgres through Hyperdrive; scoped repository transaction | Runtime binding and DB role; application is authoritative writer for item, sequence, attributes and outbox. | Commit makes item visible; rollback publishes none; retry command only with defined command idempotency. [App](application.md). |
| X-03 | W-APP relay → Queue → W-APP consumer; ADR-0046 event envelope | Binding authority; event ID and scope are validated; DB outbox is authoritative, activity derived. | At-least-once with no broker ordering guarantee. Before visible projection or acknowledgement, qualify source-order eligibility; on a gap retry or durably buffer under a qualified settlement contract and recover without starving unrelated keys. Commit deduplicated complete projection before ack. Q-0070.3 remains open; only an owner-approved exception for a named consumer can relax the accepted per-work-item requirement. Poison to DLQ; retry and reconciliation required. [App](application.md), #53/#59. |
| X-04 | W-APP ↔ R2; blob port / metadata contract | App checks scope; Postgres owns metadata/grants; R2 owns bytes. | Scoped pending metadata and an expiring one-time token authorize cookie-less upload to Thrust; consumption precedes validation/storage, so failure needs a new grant. Finalize/delete needs orphan reconciliation; ProjectCover has its own anonymous random-ID read path. [App](application.md). |
| X-05 | Operator/automation → W-PROV; `/v1/previews` HTTP | Cloudflare Access application/service credential and restricted `thrust_preview_provisioner` login through dedicated `HYPERDRIVE`, with execute grants on the `preview_admin` function schema; no Kubernetes credential in Worker. | Idempotent reconciliation and independent resource readback; [provisioner](provisioner.md), #57. |
| X-06 | Trusted automation → W-MIG; `POST /v1/migrate`, current wire shape in source | Trusted caller enforces provenance and current PR head, with per-PR binding and scoped credentials; executor validates artifact shape, not provenance. | 204 applied, current or baseline (successful reconciliation), 409 older, 400 malformed, 413 too large, 503 disabled/unavailable; apply result is not proven by validation alone. No committed direct W-PROV invocation. [Migration](migration.md). |
| X-07 | W-APP/browser → W-COL; short-lived document ticket and WebSocket, version **open** | Application permission seam authorizes; signature format, revocation and upgrade checks **open**. | Yrs update/snapshot persistence and replay protocol **open**; denied, expiry, reconnect and restore must be qualified. [Collaboration](collaboration.md), #54. |
| X-08 | Anonymous browser → Spaces on W-APP; same-origin HTTP, publication contract **open** | Application verifies published state; no KV-only authority. | Unpublish and purge must deny anonymous subsequent reads; stale-cache window and verification open. [App](application.md). |

## Common operator lifecycle

Before a stage, operator inventories account/tier, environment, credentials, existing resource identifiers, state backend and data ownership; selects disposable names and records rollback and deletion plans. Provision with operator-controlled OpenTofu/Terraform where supported and self-service Wrangler steps otherwise; supply scoped secrets out of band. During deployment record IDs, binding versions and checkpoints; perform both allowed and denied smoke tests plus deep dependency checks. After tests or retirement, roll back only with a tested data-safe procedure, stop traffic, revoke temporary credentials, remove resources in dependency order and independently read back their absence. Inventory retained logs, backups and shared resources separately; a local deletion is not provider-side proof. If capability, quota, ownership or self-service recovery cannot be qualified, hold the affected feature and keep the native/basic path usable. These are plans, not executed bootstraps; no Support dependency.

<!-- OBS-v1 -->
## Worker observability acceptance

Each active role inherits the stage-specific signal contract and operation proof. Embedded work uses the serving host. Preserve explicitly disabled roles and document their activation gate. See [Thrust OBS-v1](../observability.md#task-observe).
