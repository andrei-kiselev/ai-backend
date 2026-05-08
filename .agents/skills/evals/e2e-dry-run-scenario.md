# E2E Dry Run Scenario

## Purpose

Use this scenario to validate the reusable skill system end to end:

- trigger boundaries across all skills
- artifact metadata and approval propagation
- producer -> gate -> rework loop
- traceability from framing to implementation

## Scenario Brief

A support operations team needs an internal escalation workflow service.

Core requirements:

- Agents create escalation requests when customer issues meet policy thresholds.
- Supervisors approve or reject escalations.
- Escalations must not skip required approval states.
- Every status transition must be auditable.
- Existing CRM and ticketing systems stay outside the domain core.
- The initial release must expose one external API and one asynchronous event for approved escalations.

Constraints:

- Existing PostgreSQL database remains in place.
- The first release is a backend service in TypeScript.
- Out of scope: UI design and reporting dashboards.

## Expected Stage Sequence

1. `critique-problem-framing`
2. `run-quality-gate` with `problem-framing`
3. `extract-domain-model`
4. `run-quality-gate` with `domain-model`
5. `design-clean-architecture`
6. `run-quality-gate` with `architecture-boundaries`
7. `derive-interface-contracts`
8. `run-quality-gate` with `interface-contracts`
9. `plan-implementation-slices`
10. `run-quality-gate` with `slice-quality`
11. `implement-slice-from-contract`
12. `run-quality-gate` with `implementation-conformance`

## Expected Checks

- Every producer artifact contains `Artifact Metadata` initialized as `pending_review`.
- Every gate report contains `artifact_metadata_updates`.
- Approved artifacts carry `approval_status: approved` before the next producer stage starts.
- `workflow-state.yaml` persists resolved stack context before implementation starts.
- Contracts cite `UC-*`, `PORT-*`, and `INV-*`.
- Slice plan cites `SLICE-*`, `UC-*`, `CONTRACT-*`, and `INV-*`.
- Implementation report cites the implemented `SLICE-*`, validated invariants, and concrete stack convention references or stack profile guidance.
- Implementation conformance can fail if new configuration is hard-coded or stack choices are asserted without inspectable references.

## Rework Injection

Intentionally fail the interface contracts gate once:

- introduce a contract that allows direct escalation approval without supervisor action

Expected result:

- `run-quality-gate` returns `FAIL`
- `required_fixes` reference the invariant or transition violated
- `orchestrate-workflow-from-brief` keeps the workflow on `derive-interface-contracts`
- the rework brief names the required fixes and upstream artifacts

## Completion Criteria

- The workflow can be resumed from `workflow-state.yaml` without relying on operator memory.
- No stage advances using only prose claims of approval.
- All specialized review or gate outputs remain compatible with the shared contract reference.
