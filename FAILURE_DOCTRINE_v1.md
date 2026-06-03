# FAILURE_DOCTRINE_v1

## 1. Scope

This doctrine locks failure ownership and behavior for Insight convergence. It does not create new runtime authority. It defines what each layer may do when failure appears, who owns the response, who explicitly does not own it, and how the trace, visibility, replay, allowed actions, and forbidden actions must behave.

No inferred runtime behavior is allowed. If a behavior is not explicitly listed here or in a later approved doctrine revision, it is not authorized.

## 2. Global Failure Rules

- Failure handling must preserve trace continuity.
- Failure handling must not create governance authority.
- Failure handling must not hide owner accountability.
- Retry, quarantine, degradation, escalation, and emergency action must each produce explicit lineage.
- A fail-closed action is allowed only where explicitly listed or approved by the responsible authority before runtime.
- A fail-open action is forbidden unless it is explicitly documented as a fail-closed exception with owner, scope, and expiration.
- Replay must show failure sequence as it happened, including partial, blocked, and degraded states.

## 3. Failure Ownership Matrix

| Behavior | Owner | Does Not Own | Trace Behavior | Visibility Behavior | Replay Behavior | Allowed Actions | Forbidden Actions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Retry ownership | Insight Core owner, currently Raj for routing/retry/coordination semantics | Insight Bridge, SVACS, NICAI, product reviewers | Preserve `trace_id`, create retry child span, increment `attempt`, record retry reason and policy | Retry attempts visible to Core, producing participant, validation reviewer | Replay must show original failure plus each retry attempt | Retry transient coordination failures within explicit limit; stop on non-transient failure | Bridge-initiated retries; hidden retry loops; resetting trace as new root |
| Quarantine authority | Boundary owner that detects invalidity: Bridge for ingress contract/trace violations, transport binding for header discontinuity, participant owner for local unsafe output | Core as governance owner, product as runtime quarantine executor | Preserve original trace and add `quarantine_id` child event | Quarantine reason visible to owner, Core, validation, and final review | Replay must show original event, quarantine decision, and re-entry if any | Hold, reject, or route to review queue within explicit boundary | Silent discard; silent re-entry; quarantine as policy creation |
| Degraded participation | Participant owner declaring degraded state; Core records coordination impact | Bridge, unrelated participants, governance body inferred from runtime | Add `degradation_marker`, owner, scope, start, and exit condition | Degraded status visible to Core and all downstream consumers receiving affected output | Replay must show degraded capability and downstream impact | Continue only explicitly supported degraded behavior; label output as degraded | Pretend full capability; use degradation to expand authority |
| Operator escalation | Owning participant plus Akash for final product/architecture convergence review where cross-system decision is needed | Bridge, Core, trace layer | Add escalation event with owner, reason, urgency, and linked failure | Escalation visible to owner, validation, and final convergence review | Replay must show escalation and resulting decision event | Escalate blocked, ambiguous, emergency, or high-risk failure | Use operator escalation to bypass trace or contract validation |
| Emergency behavior | Pre-approved emergency owner named in deployment runbook; product/architecture review for doctrine changes | Bridge and Core as unilateral emergency authorities | Add emergency event, owner, scope, expiration, and post-event review pointer | Emergency status must be visible before downstream acceptance | Replay must show emergency trigger, action, and exit | Fail closed; isolate affected participant; pause routing; require human review | Create policy at runtime; hide emergency mode; keep emergency override open-ended |
| Fail-closed exceptions | Product/architecture owner with explicit exception record; validation owner verifies scope | Bridge, Core, participant runtime alone | Add exception id, owner, expiration, and affected trace scope | Exception visible to validation and downstream consumers | Replay must show why fail-closed was not applied | Allow narrowly scoped exception with expiration and rollback condition | Permanent undocumented exception; fail-open by default |
| Government or high-stress deployment handling | Deployment authority and product/architecture owner; participant owners for their systems | Bridge, Core, trace layer | Preserve full trace; add stress/deployment context marker if approved | Status visible to operations and authorized oversight | Replay must show stress marker and all overrides | Fail closed on unknown authority, schema, or trace; escalate to named owner | Invent institutional policy; relax trace continuity; auto-grant legitimacy |
| Transport discontinuity | Transport binding owner; consumer owner detects missing or malformed incoming trace | Bridge as global transport owner, Core as governance owner | Emit discontinuity event and start new root only with link to discontinuity | Discontinuity visible to producer, consumer, Core, and validation | Replay must show gap and block full reconstruction claim | Reject, quarantine, or mark partial depending on boundary doctrine | Silently continue as full trace; regenerate root without discontinuity |
| Schema divergence | Flow schema owner, currently Nupur for Flow schemas and nullable handling; Bridge validates boundary conformance | Core, SVACS, NICAI unless they own the schema segment | Record schema version, mismatch field, and rejecting boundary | Divergence visible to schema owner, producing participant, and validation | Replay must show payload version and mismatch | Reject, quarantine, or request schema reconciliation | Coerce nullable or missing fields without schema rule |
| Dependency failure | Owner of failed dependency; Core records coordination impact | Bridge as dependency owner, unrelated participants | Add dependency failure event with dependency id and impact | Failure visible to caller if user-facing, Core, and affected participants | Replay must show dependency state and chosen behavior | Fail closed, degrade if approved, retry if Core policy allows | Pretend dependency success; route around dependency by assuming truth |
| Partial outage handling | Core for coordination; participant owner for local outage; product/architecture for external commitments | Bridge as orchestration authority | Trace outage start, affected participants, routing decision, and exit | Outage visible to validation, participant owners, and affected consumers | Replay must show unavailable surfaces and continued surfaces | Continue unaffected paths, label partial state, stop unsafe paths | Claim full convergence; backfill missing participant output as inferred |
| Multilingual or institutional deployment complexity | Product/architecture owner with integration owner for locale/institution; schema owner for contract fields | Bridge, Core, LLM output, trace layer | Add locale/institution marker only if defined by schema | Complexity visible to reviewers and consuming systems | Replay must show exact declared context and owner | Reject unsupported locale/institution; route to owner review; use approved translation path | Infer institutional rules; auto-translate policy-critical meaning without approved owner |

## 4. Retry Doctrine

Core owns retry coordination because retry changes execution sequence. Bridge may reject malformed retry metadata, but Bridge may not decide to retry a failed business or coordination operation.

Required retry fields:

- `retry_policy_id`
- `retry_owner`
- `attempt`
- `max_attempts`
- `retry_reason`
- `retry_parent_span_id`
- `retry_class`: `transient`, `dependency`, `transport`, `schema`, or `operator_requested`

Allowed:

- Retry transient failures within explicit limit.
- Retry dependency failures only if dependency owner allows retry.
- Stop retry when trace continuity is broken.

Forbidden:

- Infinite retry.
- Retrying schema divergence as if it were transient.
- Retrying quarantine release without owner approval.

## 5. Quarantine Doctrine

Quarantine is authorized containment at a boundary. It does not decide truth and does not grant governance legitimacy.

Quarantine must include:

- Original trace envelope.
- Quarantine reason.
- Boundary owner.
- Payload reference or safe hash.
- Visibility target.
- Release condition.
- Replay marker.

Quarantine release requires a new traced release event. The release event must reference the quarantine event and the owner who approved release.

## 6. Degraded Participation Doctrine

Degraded participation is a declared, traceable operating state. It must be visible before downstream consumers treat output as complete.

A degraded participant may:

- Continue approved limited behavior.
- Emit reduced output with a degradation marker.
- Request Core to avoid unsupported routes.

A degraded participant may not:

- Claim full readiness.
- Hide missing capability.
- Change schema interpretation.
- Assume governance or truth authority.

## 7. Operator Escalation Doctrine

Operator escalation is required when:

- Failure ownership conflicts.
- Emergency behavior is requested.
- Quarantine release is contested.
- Schema divergence affects multiple participants.
- Government or institutional deployment context changes allowed behavior.
- Runtime proof cannot be reconstructed.

Escalation must produce a trace event and a reviewable decision pointer. Unrecorded operator action is invalid for doctrine-grade replay.

## 8. Emergency Doctrine

Emergency behavior is fail-closed by default. The stack may stop, isolate, or quarantine. It may not invent new governance, policy, or truth authority.

Emergency action must record:

- Trigger.
- Owner.
- Scope.
- Start time.
- Expiration or review time.
- Affected participants.
- Allowed temporary actions.
- Forbidden actions.

Emergency mode cannot be permanent. It must exit through a traced review event.

## 9. Fail-Closed Exception Doctrine

Fail-closed exceptions are high-risk and must be rare. A valid exception must include:

- Exception id.
- Owner.
- Reason.
- Scope.
- Expiration.
- Rollback condition.
- Impacted traces.
- Reviewer.

Without those fields, fail-closed remains mandatory.

## 10. Government And High-Stress Deployment Doctrine

Government and high-stress deployment handling increases strictness. It never relaxes authority ceilings.

Required behavior:

- Preserve trace across all boundaries.
- Fail closed on unknown institutional authority.
- Escalate unsupported language, policy, identity, schema, or deployment context.
- Mark partial and degraded runtime honestly.
- Prevent Bridge and Core from becoming governance substitutes.

Forbidden behavior:

- Auto-creating institutional policy.
- Inferring legal or administrative authority from runtime metadata.
- Treating trace continuity as legitimacy.
- Hiding partial outages behind normal success output.

## 11. Failure Doctrine Change Control

Failure doctrine may be changed only through an explicit revision:

- New file or version section.
- Owner approval.
- Validation test update.
- Review packet update.
- Runtime evidence requirement.

Runtime behavior not present in this file is not authorized by implication.

