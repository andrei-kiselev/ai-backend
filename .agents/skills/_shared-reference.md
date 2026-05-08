# Shared Skill Contract Reference

Use this shared reference to keep all reusable workflow skills aligned on artifact structure, evidence quality, and decision semantics.

## Canonical IDs

- `ACTOR-*`: actor records in domain artifacts
- `UC-*`: use cases
- `TERM-*`: canonical glossary terms when terminology needs normalization
- `ENTITY-*`: domain entities or aggregates when stable IDs help traceability
- `VO-*`: value objects when stable IDs help traceability
- `BR-*`: business rules that inform the domain model but are not the canonical invariant reference
- `INV-*`: invariants and business rules that downstream artifacts must preserve
- `TRANS-*`: state transitions
- `MODULE-*`: architectural modules
- `PORT-*`: ports exposed by the architecture
- `ADAPTER-*`: adapters that implement or call ports
- `CONTRACT-*`: external contracts
- `SLICE-*`: implementation slices
- `ISSUE-*`: review findings, contradictions, traceability gaps, and blocking defects
- `RULE-*`: review or gate rules

## Required Input Semantics

- `required input`: the skill must not continue correctly without it
- `optional input`: useful context that can sharpen the artifact but is not mandatory
- `missing_required_inputs`: required inputs not present or too vague to support a reliable result
- `BLOCKED`: use when missing required inputs prevent a correct artifact or decision
- `approved artifact`: an upstream artifact whose metadata explicitly records `approval_status: approved`

## Decision Semantics

- `PASS`: the reviewed scope satisfies the stated acceptance criteria and blocking rules
- `WARN`: the reviewed scope has non-blocking gaps that stage policy may allow
- `FAIL`: at least one blocking rule is violated or a required invariant is not preserved
- `BLOCKED`: the review cannot produce a valid decision because required upstream artifacts or rules are missing

Use `PASS`, `WARN`, `FAIL`, and `BLOCKED` only when the skill has the required gate inputs:

- `acceptance_criteria`
- `blocking_rules`
- `required_invariants`
- reviewed artifacts

If those inputs are absent, return a structured review report rather than inventing gate semantics.

## Artifact Metadata

Every reusable artifact should carry metadata near the top of the output:

- `artifact_id`: stable identifier for the artifact instance when useful
- `artifact_type`: domain-model, architecture, contracts, slice-plan, implementation-report, review, gate-report, workflow-state, or similar
- `artifact_status`: draft | current | superseded
- `approval_status`: pending_review | approved | changes_required | rejected
- `approved_by_gate_profile`: gate profile name or `none`
- `gate_report_ref`: file path, artifact ref, or `none`
- `upstream_artifact_refs`: list of upstream artifact refs used to produce this artifact

Producer skills should initialize metadata with `approval_status: pending_review` unless an approved artifact is explicitly being revised in-place.
Gate skills should return metadata updates that can mark artifacts as approved or changes_required.

## Evidence Format

Every issue or violation must be grounded in evidence:

- `evidence_source`: exact upstream artifact or reviewed file
- `evidence_excerpt_or_reference`: short quote, identifier, or section reference
- `impact`: why the issue matters downstream

Evidence should be short, reproducible, and directly tied to the reported issue.

## Traceability Rules

- Every downstream artifact must reference upstream IDs instead of only prose.
- Architecture must reference the `UC-*` and `INV-*` records it supports.
- Contracts must reference the `UC-*`, `PORT-*`, and `INV-*` records they map to.
- Slice plans must reference the `UC-*`, `CONTRACT-*`, `INV-*`, and likely `MODULE-*` records they touch.
- Implementation reports must reference the `SLICE-*` record implemented and the contracts and invariants validated.
- Review artifacts must identify broken or missing links explicitly as `traceability_gaps`.

## Refusal And Scope Control

- Refuse to widen scope beyond the skill's stated purpose.
- Prefer `BLOCKED` over silent invention when required inputs are missing.
- Record non-blocking uncertainty under `assumptions` or `open_questions`.
- Do not redesign upstream artifacts while reviewing downstream ones.
- Do not bypass approval status that a downstream skill depends on.

## Issue Classification

- `blocking_issue`: must be fixed before the next stage
- `non_blocking_issue`: should be fixed, but may be allowed by stage policy
- `required_fix`: concrete remediation needed to clear a blocking issue
- `traceability_gap`: a missing or broken upstream-downstream link that weakens correctness or reviewability

## Stable Artifact Expectations

Reusable skills should emit stable, inspectable artifacts:

- producers return a fixed output structure with IDs and open questions
- reviewers return structured findings with evidence and required fixes
- implementation skills return a mandatory implementation report, not only a diff
- downstream skills should be able to verify approval state from artifact metadata instead of relying on operator memory
