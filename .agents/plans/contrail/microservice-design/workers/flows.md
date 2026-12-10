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
 B->>E: Opt in with Access audience and target query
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
 U->>A: Create asset with session and tenant scope
 A->>D: Store pending metadata and grant digest
 A-->>U: One-time expiring upload URL
 U->>A: Cookie-less PUT with asset and token
 A->>D: Consume grant before validating bytes
 A->>R: Store validated bytes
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
 alt Valid and source-order eligible
  C->>D: Commit complete deduplicated projection
  C-->>Q: Acknowledge
 else Valid but source-order gap
  C->>D: Retry or durably buffer under qualified contract
  Note over C,D: Recover gaps without starving other keys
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
 Dispatched --> Gap: source-order not eligible
 Gap --> Dispatched: missing predecessor recovered
 Dispatched --> Projected: eligible and complete projection committed
 Dispatched --> DeadLetter: poison handled
 Dispatched --> Purged: creation age exceeds cutoff
 Projected --> Purged: dispatched and creation age exceeds cutoff
 DeadLetter --> Dispatched: authorized replay
```

These states describe desired observable recovery, not a single implemented event-state schema. In native mode crash after dispatch marking and before in-process consumption can strand activity; pending-only sweep is insufficient. Retention independently purges rows with a dispatched marker when their creation age exceeds the configured window, even if projection has not completed; it does not purge undispatched rows. Queue ordering is not guaranteed. Source-order eligibility and gap handling are target requirements under accepted Q-0070.2; Q-0070.3 leaves the implementation open and a named consumer exception needs owner approval. Event deduplication does not solve browser command idempotency.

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
 participant K as Separately privileged cluster controller
 participant V as Independent readiness verifier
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
 V->>D: Check schema and effective bindings
 V-->>T: Independent readiness result
 T->>T: Recheck current head and lease
 alt Fresh head and lease match
  T->>D: Controlled first publication
 else Mismatch or unavailable
  T->>T: Refuse publication and preserve prior Preview
 end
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
 Ready --> Active: independent readiness and fresh head and lease
 Ready --> Failed: head or lease mismatch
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

## Decision flowcharts

These flowcharts add decision paths to the sequences and state models above; dashed or open outcomes remain targets requiring qualification.

### Edge routing

```mermaid
flowchart TD
 A[Request] --> B{Opt-in request?}
 B -->|Yes| C{Access valid and target supplied?}
 C -->|No| D[Deny or return 400]
 C -->|Yes| E{Flagship allows valid Preview URL?}
 E -->|No| F[Deny opt-in]
 E -->|Yes| G[Issue signed pin]
 B -->|No| H{Valid pin and allowed target?}
 H -->|No| I[Scrub and use THRUST production]
 H -->|Yes| J[Scrub then add Preview credential]
 J --> K[Forward and return selected upstream result]
```

### Browser command and read

```mermaid
flowchart TD
 A[Receive browser command] --> B{Authenticated and scoped?}
 B -->|No| C[Deny]
 B -->|Yes| D[Read max sort order]
 D --> E[Transaction: sequence, item, attributes, outbox]
 E --> F{Commit succeeds?}
 F -->|Confirmed rollback| G[Report error]
 F -->|Committed| H{Response reaches browser?}
 F -->|Unknown outcome| J[Reconcile before retry and resolve idempotency]
 H -->|Yes| I[Scoped list sees committed item]
 H -->|Lost| J
```

### Asset lifecycle

```mermaid
flowchart TD
 A[Create asset request] --> B{Authorized scope?}
 B -->|No| C[Deny]
 B -->|Yes| D[Create pending metadata and one-time upload grant]
 D --> N[Cookie-less PUT consumes grant before validation]
 N --> E{Validate and store bytes succeeds?}
 E -->|No| F[Issue new grant or clean intent]
 E -->|Yes| G{Finalize metadata succeeds?}
 G -->|No| H[Reconcile orphan bytes]
 G -->|Yes| I[Serve scoped asset]
 I --> J[Delete metadata and bytes]
 J --> K{Both absent?}
 K -->|No| L[Retry reconciliation]
 K -->|Yes| M[Record verified deletion]
```

### Outbox delivery and independent retention

```mermaid
flowchart TD
 A[Committed outbox] --> B{Dispatched?}
 B -->|No| C[Relay sends or retries]
 C --> D[Mark dispatched after send]
 B -->|Yes| E[Consumer receives or redelivers]
 D --> E
 E --> F{Valid event?}
 F -->|Yes| N{Source-order eligible?}
 N -->|Yes| G[Commit complete dedup projection before ack]
 N -->|No| O[Retry or qualified durable buffer and recover gap]
 O --> P[Continue unrelated keys without starvation]
 F -->|No| H[Send to DLQ before settlement]
 D --> I{Created before retention cutoff?}
 I -->|Yes| J[Purge dispatched row regardless of projection]
 I -->|No| K[Retain until cutoff]
```

Native crash between dispatch mark and consumption can strand activity; purge may later remove the dispatched source row. Neither this path nor dedup makes a browser retry safe.

### Publication and revocation

```mermaid
flowchart TD
 A[Publication request] --> B{Owner authorized?}
 B -->|No| C[Deny]
 B -->|Yes| D[Commit published state]
 D --> E[Anonymous read]
 E --> F{Still published in authority?}
 F -->|Yes| G[Return published data only]
 F -->|No| H[Deny]
 D --> I[Unpublish and invalidate hints]
 I --> F
```

### Preview provisioning and migration

```mermaid
flowchart TD
 A[Preview request] --> B{Access and PR identity valid?}
 B -->|No| C[Deny]
 B -->|Yes| D[Separate privileged controller provisions candidate]
 D --> E{Lease and connectivity receipt valid?}
 E -->|No| F[Keep last usable preview and reconcile]
 E -->|Yes| G{Trusted provenance and current head verified?}
 G -->|No| F
 G -->|Yes| H[Trusted caller invokes executor]
 H --> I{Migration and readiness verified?}
 I -->|No| F
 I -->|Yes| L{Independent readiness and fresh head and lease match?}
 L -->|No| F
 L -->|Yes| J[Controlled first publication]
 J --> K[Retire old resources and read back deletion]
```

### Long jobs

```mermaid
flowchart TD
 A[Authorized job submission] --> B[Persist scoped job and enqueue ID]
 B --> C{Claim lease available?}
 C -->|No| D[Wait or retry]
 C -->|Yes| E[Run idempotent step]
 E --> F{Step outcome?}
 F -->|Success| G[Persist checkpoint]
 G --> H{More steps?}
 H -->|Yes| E
 H -->|No| I[Complete and expose result]
 F -->|Transient failure| J[Retry under policy]
 F -->|Permanent failure| K[Record error]
 D --> L[Reclaim expired lease and resume checkpoint]
 J --> L
 L --> E
 I --> M[Expire and verify result cleanup]
```

### Collaboration

```mermaid
flowchart TD
 A[Request document room] --> B{Application permission valid?}
 B -->|No| C[Deny]
 B -->|Yes| D[Issue qualified short-lived ticket]
 D --> E{Upgrade scope and ticket valid?}
 E -->|No| C
 E -->|Yes| F[Sync Yrs room]
 F --> N[Wait for next update]
 N --> G{Persist update succeeds?}
 G -->|No| H[Report unavailable and recover]
 G -->|Yes| I[Acknowledge and fan out]
 I --> J{Evicted or reconnecting?}
 J -->|Yes| K[Restore snapshot and replay]
 K --> F
 J -->|No| N
```
