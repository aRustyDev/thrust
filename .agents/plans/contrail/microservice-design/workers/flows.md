# Worker flows and state models

[Index and crossing contracts](README.md) · [system deployment](../system.md). Arrows are proposed logical flows unless the linked spec identifies committed behavior; state transitions are qualification targets, not proof of implemented recovery. The preview controller and W-COL are future components.

## Component and operation map

```mermaid
flowchart LR
 B[Browser or API] -->|X-01| E[W-EDGE]
 E -->|production or selected Preview| A[W-APP]
 A -->|X-02| D[(Postgres)]
 A -->|X-04| R[(R2 bytes)]
 A -->|X-03| Q[Queue and DLQ]
 Q --> A
 A -. X-07 gated P1 .-> C[W-COL and Yrs room]
 O[Operator or trusted automation] -->|X-05| P[W-PROV]
 O -->|X-06| M[W-MIG]
 P -. proposed .-> K[Separate cluster controller]
 K -. provision and verify .-> T[(Preview resources)]
 M --> T
```

## Edge selection

```mermaid
sequenceDiagram
 actor B as Browser
 participant E as W-EDGE
 participant F as Flagship
 participant A as W-APP production
 participant P as Validated Preview
 B->>E: Opt in with Access audience
 E->>E: Validate Access and sign expiring pin
 B->>E: Request with pin
 E->>F: Evaluate allowed target
 alt Valid target
  E->>P: Forward with Access service credential
  P-->>E: Response or upstream error
 else Invalid pin or target
  E->>A: Forward via THRUST binding
  A-->>E: Response
 end
 E-->>B: Return selected upstream result
```

```mermaid
stateDiagram-v2
 [*] --> Production
 Production --> Pinned: authorized opt-in
 Pinned --> Production: opt-out or expiry
 Pinned --> Production: invalid target or flag error
 Pinned --> Preview: target validated
 Preview --> Pinned: request completed
 Preview --> Unavailable: selected upstream error
 Unavailable --> Pinned: next request
```

## Browser, API and assets

The create/list and relay sequence is in [system](../system.md#browser-createlist-and-event-replay). This flow emphasizes the cross-store failure boundary.

```mermaid
sequenceDiagram
 actor U as User
 participant A as W-APP
 participant D as Postgres metadata
 participant R as R2
 U->>A: Authorized upload
 A->>D: Check tenant scope and create metadata intent
 A->>R: Upload scoped bytes
 R-->>A: Result
 A->>D: Finalize metadata after confirmed bytes
 A-->>U: Asset result
 Note over A,R: Failed finalize or delete requires reconciliation
```

```mermaid
stateDiagram-v2
 [*] --> Intent: authorized
 Intent --> BytesStored: upload confirmed
 Intent --> Denied: invalid scope
 Intent --> Retry: upload failed
 BytesStored --> Ready: metadata finalized
 BytesStored --> Orphan: finalize failed
 Ready --> Deleting: authorized deletion
 Deleting --> Deleted: metadata and bytes verified absent
 Deleting --> Retry: partial deletion
 Orphan --> Deleted: reconciliation
 Retry --> Intent: safe retry
```

## Outbox, DLQ and retention

```mermaid
sequenceDiagram
 participant A as W-APP command
 participant D as Postgres
 participant R as Embedded relay
 participant Q as Queue
 participant C as Embedded consumer
 participant L as DLQ
 A->>D: Commit item and outbox together
 R->>D: Read pending event
 R->>Q: Publish event ID
 R->>D: Mark dispatched after send
 Q->>C: Deliver or redeliver
 alt Valid event
  C->>D: Commit deduplicated projection
  C-->>Q: Acknowledge
 else Poison event
  C->>L: Send dead letter
  L-->>C: Confirm before settlement
 end
 Note over R,C: Lost replies and DLQ outages require recovery
```

```mermaid
stateDiagram-v2
 [*] --> Pending: transaction committed
 Pending --> Sent: publish confirmed
 Sent --> Dispatched: mark committed
 Sent --> Pending: ambiguous send and replay
 Dispatched --> Projected: dedup transaction committed
 Dispatched --> DeadLetter: poison handled
 Dispatched --> Retained: delivery complete
 Projected --> Retained
 Retained --> Purged: dispatched retention elapsed
 DeadLetter --> Dispatched: authorized replay
```

These states describe desired observable recovery, not a single implemented event-state schema. In native mode crash after dispatch marking and before in-process consumption can strand activity; pending-only sweep is insufficient. Retention does not purge undispatched rows. Queue ordering is not guaranteed; event deduplication does not solve browser command idempotency.

## Public Spaces publication

```mermaid
sequenceDiagram
 actor Owner
 participant A as W-APP
 participant D as Postgres
 participant C as Cache or hint
 actor Guest
 Owner->>A: Publish board with authorization
 A->>D: Commit publication state
 Guest->>A: Request same-origin public view
 A->>D: Check current published state
 A-->>Guest: Published data only
 Owner->>A: Unpublish
 A->>D: Revoke publication
 A->>C: Purge or invalidate bounded hints
 Guest->>A: Request after unpublish
 A-->>Guest: Deny after authoritative check
```

Publish/unpublish, purge and anonymous denial remain qualification gates; KV cannot be sole revocation authority.

## Preview provision, migration and retirement

```mermaid
sequenceDiagram
 actor T as Trusted operator or automation
 participant P as W-PROV
 participant K as Proposed cluster controller
 participant M as W-MIG
 participant D as Candidate preview database
 T->>P: X-05 authorized provision request
 T->>K: Request candidate lease and sealed base
 K->>D: Create and verify private connectivity
 K-->>T: Candidate receipt
 T->>T: Verify exact PR head and artifact provenance
 T->>M: X-06 authorized migration request
 M->>D: Apply to bound candidate
 M-->>T: Status and migration outcome
 T->>D: Verify schema and readiness before cutover
 T->>P: Retire previous preview when safe
 T->>K: Retire candidate resources
 T->>T: Independently read back deletion
```

```mermaid
stateDiagram-v2
 [*] --> Requested
 Requested --> Denied: invalid authority or head
 Requested --> Candidate: valid lease and sealed base
 Candidate --> Ready: connectivity receipt and migration verified
 Candidate --> Failed: provision or migration failure
 Failed --> Candidate: reconcile safely
 Failed --> Retired: abandon candidate
 Ready --> Active: cutover approved
 Active --> Retiring: replacement or expiry
 Retiring --> Retired: deletion independently verified
 Retiring --> Failed: cleanup incomplete
```

Keep last usable candidate during failure. Direct W-PROV to W-MIG invocation is not established. Artifact validation is neither provenance nor migration success.

## Collaboration sync and recovery

```mermaid
sequenceDiagram
 actor B as Editor
 participant A as W-APP
 participant C as W-COL and scoped Yrs room
 participant S as Snapshot and update store
 B->>A: Request document access
 A->>A: Check tenant and document permission
 A-->>B: Short-lived ticket when qualified
 B->>C: WebSocket upgrade with ticket
 C->>C: Validate scope and sync Yrs state
 C->>S: Persist updates and snapshots
 C-->>B: Fan out updates and awareness
 Note over B,S: On eviction or reconnect restore and replay before resuming
```

```mermaid
stateDiagram-v2
 [*] --> Authorizing
 Authorizing --> Denied: invalid or revoked
 Authorizing --> Syncing: qualified ticket
 Syncing --> Active: state synchronized
 Active --> Persisting: update
 Persisting --> Active: durable acknowledgement
 Persisting --> Unavailable: store failure
 Active --> Evicted: idle or restart
 Evicted --> Restoring: reconnect
 Restoring --> Syncing: snapshot and replay verified
 Restoring --> Unavailable: restore failed
 Active --> Denied: permission revoked
```

Ticket, persistence, acknowledgement, revocation and native parity contracts remain open; the diagram is a target and must not be read as a deployed implementation.
