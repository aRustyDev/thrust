# System projection and first usable slice

[Overview](README.md) · [operation ownership](inventory.md) · [dispositions](dispositions.md)

## Deployment and containment

```mermaid
flowchart LR
  Browser[Stock React browser] --> Edge[Edge routing Worker]
  Edge --> App[Application Worker: auth, API, commands, reads, assets, relay, activity, scheduler]
  Public[Spaces separate hostname: target] --> App
  App -. P1 room when qualified .-> Collab[Separate collaboration Worker and Yrs Durable Object: accepted target]
  App --> HD[Hyperdrive / private connectivity]
  HD --> PG[(Postgres: authoritative scoped records and outbox)]
  App --> R2[(R2 asset bytes)]
  App --> Q[Queue]
  Q --> App
  Operator[Authorized operator] --> Provisioner[Access-gated preview provisioner]
  Operator -. proposed authority .-> Controller[Separate privileged preview cluster controller]
  Controller -. candidate and receipt .-> Preview
  Operator --> Executor[Guarded migration executor: activation gated]
  Executor --> Preview[(Preview database resources)]
```

The diagram shows current code boundaries and configured dependencies, not proof that every deployment enables them. The application, edge, provisioner and executor are distinct Rust Worker crates; relay, activity and maintenance remain embedded roles. The preview isolated cluster/controller/VPC/Hyperdrive design is proposed, distinct from legacy shared schemas. See [#57 plan](../preview-57.md). Production network, database and authorization controls require their own environment evidence.

```mermaid
flowchart TB
  subgraph Trust1[Untrusted browser / API client]
    B[User requests]
  end
  subgraph Trust2[Application authorization boundary]
    A[Identity, session, tenant and project checks]
    C[Commands and reads]
    A --> C
  end
  subgraph Trust3[Private data boundary]
    D[(Scoped PostgreSQL records and outbox)]
    O[(Scoped object bytes)]
  end
  B --> A
  C --> D
  C --> O
  subgraph Control[Separate operator control boundary]
    P[Preview provisioner and migration authorization]
  end
  P --> D2[(Isolated preview data, proposed)]
```

The native server uses memory blob storage and an in-process queue even in Postgres mode; its sweeper defaults off. Both are lost on process restart. Durable local blobs and durable delivery are target capabilities, not the current native configuration; restart fault tests and reconciliation are required. The native server uses an in-process scheduler. See [server composition](../../../../crates/server/src/main.rs). It does not inherit Cloudflare Access or edge guarantees; its own ingress and operator authentication must be configured. See [self-hosted ADR](../adrs/infra/0091-self-hosted-twin.md). Spaces is the separate-hostname target in [ADR-0022](../adrs/ux/0022-public-spaces.md), served by the same application Worker with the SPA/Rust head and same-origin API; publication, unpublication, purge and anonymous denial need qualification. ADR-0090 accepts a separate collaboration Worker hosting the Yrs room Durable Object when the P1 room lands; implementation, authorization, native counterpart, reconnect and restore remain gated. External delivery remains a candidate.

## Browser create/list and event replay

```mermaid
sequenceDiagram
  actor User
  participant UI as Stock React
  participant App as Application and auth
  participant DB as Scoped Postgres
  participant Relay as Embedded relay
  participant Q as Queue
  participant Activity as Embedded activity consumer
  User->>UI: Sign up, create workspace and project
  UI->>App: Create work item with session
  App->>DB: Check scope and read maximum sort order
  App->>DB: Transaction: allocate sequence, item, attributes, outbox
  DB-->>App: Commit
  App-->>UI: Created item
  UI->>App: List work items
  App->>DB: Scoped read
  DB-->>UI: Committed item
  Relay->>DB: Read pending outbox
  Relay->>Q: Send event
  Q->>Activity: Deliver, possibly more than once
  Activity->>DB: Check source-order eligibility before visible history
  Activity->>DB: Deduplicate and record complete history
```

This is the minimum useful M1 loop specified in [traceability](../TRACEABILITY.md), with eventual history added as an explicit operational consequence, not a claim that the cited browser journey tests history. Source is [work-item use case](../../../../crates/core/usecases/src/issues.rs) and [outbox ADR](../adrs/data/contracts/0046-event-outbox-contract.md). The sort maximum is read before the transaction: the sequence transaction alone does not prove R-F2 sort-order concurrency. Validate the existing R-F2 workload and controls. Wrong-tenant reads and writes must fail; rollback must leave neither item nor outbox event; replay after lost relay response and duplicate queue delivery must make one logical history entry; consumer recovery must drain or expose dead letters. In native mode a crash after dispatch marking and before consumption can strand activity; the sweeper only recovers unstamped rows. Durable native delivery and repair must be qualified with restart fault injection. A lost browser POST response is a separate command-idempotency question and is not solved by event deduplication. Browser and native evidence must each identify target, revision and suite; #45/46 and #58 cover different interfaces.

## Preview lifecycle

```mermaid
sequenceDiagram
  actor Operator
  participant Control as Access-gated legacy provisioner
  participant Auth as Trusted automation and authorization
  participant Controller as Separate privileged cluster controller
  participant Verify as Independent readiness verifier
  participant Exec as Migration executor
  participant Resources as Preview resources
  Operator->>Control: Request preview for PR and revision
  Operator->>Auth: Check authority, lease and approved artifact
  Auth-->>Operator: Grant or deny
  Operator->>Controller: Request isolated candidate from sealed base
  Controller->>Resources: Create candidate and verify private connectivity
  Controller-->>Operator: Identity-bound receipt
  Auth->>Exec: Authorized migration (activation gated)
  Exec->>Resources: Apply migration to scoped preview
  Verify->>Resources: Independently check schema and effective bindings
  Verify-->>Operator: Readiness result
  Operator->>Auth: Recheck current head and lease
  alt Fresh head and lease match
    Auth->>Resources: Controlled first publication
  else Mismatch or unavailable
    Auth-->>Operator: Refuse publication and preserve prior Preview
  end
  Operator->>Control: Retire / reconcile expired preview
  Operator->>Controller: Retire isolated resources in dependency order
  Operator->>Resources: Independently read back deletion
```

The sequence is a target lifecycle, not evidence that isolated resources exist or that retirement is complete. There is no committed direct provisioner-to-executor invocation; trusted automation supplies authorization and provenance. Exact PR head, artifact, lease, sealed base, new cluster, connectivity receipt and binding IDs precede cutover; retain the last usable candidate on failure. Retirement must independently read back Preview, Flagship, VPC, Hyperdrive, database, bucket, Queue and credentials. Retries, failed migrations and cleanup ownership are gates in [preview plan](../preview-57.md).

## Fresh-environment bootstrap and open gates

Start with native/local Postgres and the stock browser. An operator establishes their identity and isolated state backend, chooses environment and credentials, provisions a disposable database and identifies the current volatile blob and queue limitations, applies migrations, starts the server, then exercises the browser create/list loop and a deep database check. Before work inventory existing resources; during work record created resources and failure checkpoints; after work stop processes, revoke disposable credentials, destroy the test database and temporary files, and independently verify their absence. The actual commands and prerequisites must be qualified from the repository for the selected revision; this is not an executed run.

For Cloudflare, use operator-controlled OpenTofu/Terraform and documented self-service steps where provider coverage exists, then Wrangler to bind and deploy the qualified application. Establish account/tier, zone and operator identity, state backend, narrowly scoped control-plane credentials, secrets and rotation ownership; provision database and private connectivity, Hyperdrive, R2, Queue and Worker bindings in dependency order; migrate, deploy, deep-check the database and run the browser loop. Capture evidence for permissions, account limits and deletion. Roll back the deployment and migrations only using a tested data-safe procedure; retire in reverse dependency order and read back each provider resource, database and credential independently. Local cleanup alone is not proof of provider-side disposal.

[Workers VPC](https://developers.cloudflare.com/workers-vpc/), [private Hyperdrive](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database/), [preview resources](https://developers.cloudflare.com/workers/previews/resources/) and [Queue delivery](https://developers.cloudflare.com/queues/reference/delivery-guarantees/) are starting points for current provider qualification, not a claim of account-specific availability. Gate private connectivity, preview isolation, credential custody and cleanup on documented self-service capability and an operator's reproducible checks. If a guarantee requires private enablement, unavailable quotas or provider-only recovery, narrow the operating envelope or hold that capability; retain the independent native slice. Verify queue duplicate/retry and retention assumptions at the selected tier. TLS evidence in [database ADR](../adrs/infra/0094-postgres-hosting-cnpg-tunnel-vpc.md) is environment-specific and does not prove peer identity for every environment. No support-ticket workflow is part of this design.
