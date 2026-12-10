---
status: proposed
date: 2026-12-10
decision-makers: unassigned
consulted: []
informed: []
---

# ADR-0095: Isolated Preview authority and activation

## Context and Problem Statement

Issue #57's existing legacy path uses Access, dedicated Hyperdrive and restricted `thrust_preview_provisioner` login with execute grants on `preview_admin` schema functions. Optional isolated per-PR infrastructure introduces separate source verification, controller, migration, readiness, publishing and cleanup authorities that are not owned end-to-end by one existing ADR. [ADR-0092](0092-secrets-and-environments.md), [0093](0093-iac-tooling.md), [0094](0094-postgres-hosting-cnpg-tunnel-vpc.md), [0110](../cd/0110-deploy-pipeline.md) and [0111](../cd/0111-one-hostname-n-targets.md) retain their respective decisions. A parser result or 204 alone does not prove provenance or verified schema readiness. The legacy path and M1 owner journey may continue within their qualified scope.

## Decision Drivers

* Limit authority and prevent production or neighboring PR access; preserve the last usable Preview on failure.
* Bind exact PR head, artifact, lease, private database and effective resources to independently observable evidence.
* Establish operator-controlled self-service bootstrap, recovery, teardown and independent logical readback without Support, private enablement or quota exceptions.
* Keep resource, storage, recovery time, shared-base custody and disposal costs visible.

## Considered Options

1. Retain the restricted per-PR schema lane.
2. Create isolated per-PR clusters from a sealed, fingerprinted base.
3. Create isolated per-PR clusters without snapshot reuse.

## Decision Outcome

**Decision pending — [Q-0095](../../QUESTIONS.md).** Option 2 is an unapproved working hypothesis, not an accepted infrastructure change. Product decision maker, operator, controller and independent verifier owners are unassigned. No stage review is owner approval. Controlled first publication requires the authority, trust, TLS, infrastructure, migration, independent readiness and fresh head/lease gates in steps 1–4. Lifecycle/close evidence in step 5 is required before broad adoption and legacy retirement. Otherwise retain the independently usable basic/native and qualified legacy paths.

### Consequences

* Isolated candidates can narrow blast radius but introduce controller, state, credential, connectivity, quota and retirement obligations. Shared bases need reference-aware lifecycle controls.
* A separate controller and verifier add operational cost and complexity; compare measured provisioning and restore time, full system cost and cleanup for each option before deciding.
* A failed candidate must leave the last usable Preview intact. Shared release targets may use production data and production room code; they are not isolated previews.

### Confirmation

Before controlled first publication, require receipts 1–4 below, each identifying revision, exact resource IDs, environment, grants, controls and independent observer. Receipt 5 follows the controlled first publication and gates broad adoption and legacy retirement:

1. `PREVIEW-TRUST`: trusted source workflow produces bounded bytes for the exact PR head. Independent read-only verifier checks source/run, digest, current head and lease. CI has no Kubernetes authority; parser validation proves shape only.
2. `PREVIEW-TLS` and `PREVIEW-RECEIPT`: a separately authorized namespace-scoped controller provisions a unique CNPG cluster/PVC/role/service, VPC and Hyperdrive from the selected base and returns a receipt binding actual IDs, version and lease. Deny neighbor and production access. Require a documented self-service private-CA `verify_full` path for the exact private hostname with expected-peer success and wrong-host/wrong-CA refusals; earlier `verify_ca` evidence does not prove hostname. Hold this capability if unavailable.
3. `MIG-M-APPLY`: trusted automation invokes default-closed per-PR W-MIG only on the verified target. W-PROV has no established direct invocation. Executor checks bounded request, configuration and bound user/database; 204 can mean applied, current or baseline. Inspect ledger and schema after ambiguous outcomes before retry.
4. `PREVIEW-READY`: independent verifier checks origin, schema, grants, effective resource binding IDs and triggers, including R2 and Queue; isolated Preview has no cron or Queue consumers. Publisher rechecks head/lease before Flagship cutover. A binding name alone is not resource identity.
5. **Before broad adoption and legacy retirement:** `PROV-R-LIFECYCLE`, `MIG-R-RECONCILE`, `RET-PREVIEW`: exercise real PR open → authorized apply → readiness → publish → replace → close → absent, including missed-close/interrupted Actions and retained prior candidate. Withdraw target, stop traffic, drain or explicitly retire events, revoke credentials, detach and remove dedicated resources. Independently read provider and SQL inventory. Remove Queue only when unbound; recheck a detached nonempty R2 bucket after its one-day lifecycle expiry. Preserve referenced sealed bases, logs and backups under their own policies. API absence proves logical readback only, not physical disposal.

All Wasm components are Rust. No Support workflow is assumed; account access, scope, quotas, TLS, backup and disposal that cannot be qualified hold only the dependent path. [Task graph](../../microservice-design/tasks/graph.md), [permissions](../../microservice-design/permissions.md), [lifecycle](../../microservice-design/lifecycle.md).

## Pros and Cons of the Options

### Option 1: Restricted schema lane

Uses existing restricted function interface and lower incremental controller complexity. Shared database and schema boundaries provide weaker failure and resource isolation; qualify ownership, cleanup and SQL grants.

### Option 2: Isolated cluster from sealed base

Provides per-PR data and failure isolation and may reduce provisioning time via a shared base. A compromised or incorrectly retained base can affect candidates; validate fingerprint, reference ownership, storage, restoration and cleanup costs.

### Option 3: Fresh isolated cluster without snapshot reuse

Avoids shared-base dependency but may increase initialization time, cost and operational load. Measure reproducibility, resource limits, isolation and cleanup before choosing.

## Open Questions

* [Q-0095](../../QUESTIONS.md) — option and ownership, trust/lease fencing, supported self-service TLS, recovery, cost and cleanup qualification.

## More Information

[Preview plan](../../preview-57.md) · [canonical stages](../../microservice-design/stages/canonical.md) · [Worker specifications](../../microservice-design/workers/README.md). No deployment, restore, resource deletion or benchmark is claimed by this proposal.
