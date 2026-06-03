# AUTHORITY_CEILING_LOCK

## 1. Purpose

This artifact permanently locks the authority ceilings for Insight Bridge and Insight Core during convergence. The goal is to prevent boundary enforcement, trace continuity, routing, dispatch, or coordination from drifting into governance, orchestration sovereignty, legitimacy granting, policy creation, or truth ownership.

Authority ceilings apply even during degraded runtime, emergency operation, high-stress deployment, government deployment, replay, testing, and human override.

## 2. Insight Bridge Ceiling

### Insight Bridge Can

Insight Bridge can:

- Validate incoming and outgoing contracts.
- Reject malformed, unauthorized, unsupported, or trace-broken payloads.
- Enforce contract boundaries.
- Enforce trace continuity at the boundary.
- Emit quarantine events for boundary violations it detects.
- Record boundary-level visibility metadata.
- Refuse to pass events that fail explicit doctrine.
- Mark transport discontinuity when trace context cannot be preserved.

Bridge quarantine is containment only. It is not governance and not a truth decision.

### Insight Bridge Can Never

Insight Bridge can never:

- Govern.
- Orchestrate.
- Grant legitimacy.
- Create policy.
- Own truth.
- Decide institutional authority.
- Invent schema compatibility.
- Retry Core-owned operations.
- Absorb participant ownership.
- Convert validation into sovereignty.
- Treat trace continuity as proof of correctness.
- Treat rejection as a policy decision beyond explicit contract enforcement.

## 3. Insight Core Ceiling

### Insight Core Can

Insight Core can:

- Coordinate.
- Route.
- Dispatch.
- Apply explicit retry semantics.
- Record coordination state.
- Mark partial, blocked, dependency-gated, or degraded routing state.
- Preserve trace lineage across routing and dispatch decisions.
- Stop dispatch when required doctrine fields are missing.

### Insight Core Can Never

Insight Core can never:

- Become orchestration sovereignty.
- Assume governance.
- Assume truth authority.
- Absorb enforcement authority.
- Grant legitimacy to participants.
- Override Bridge boundary rejection.
- Create institutional policy.
- Invent schema meaning.
- Convert routing preference into governance rule.
- Hide participant failure by synthesizing successful output.

## 4. Authority Separation

| Surface | Bridge Ceiling | Core Ceiling | Explicit Non-Authority |
| --- | --- | --- | --- |
| Contract boundary | Validate, reject, quarantine boundary violations | Consume only valid contract events | Neither creates policy |
| Trace continuity | Enforce at boundary | Preserve during coordination | Neither treats trace as truth |
| Retry | Validate retry metadata format only | Own explicit retry coordination | Bridge cannot retry Core operations |
| Routing | Reject invalid route requests | Route within explicit semantics | Core cannot become sovereign orchestrator |
| Participant output | Validate envelope and trace | Dispatch to or from participant | Neither owns participant truth |
| Degraded mode | Require marker and contract conformance | Coordinate declared degradation | Neither can hide degradation |
| Emergency | Reject unsafe boundary events | Pause or isolate dispatch if doctrine allows | Neither can create emergency policy |
| Human override | Validate override envelope | Coordinate approved override route | Neither can approve itself |

## 5. Anti-Orchestration Protections

The following protections are mandatory:

- Core routing tables must not be described as governance rules.
- Core dispatch order must not be described as sovereignty.
- Bridge rejection must be tied to explicit contract, trace, schema, or authorization rule.
- Bridge must not select participants based on inferred policy authority.
- Participant declarations must remain owned by participants.
- Human override must carry an external approval reference; Bridge and Core cannot self-approve.
- Emergency behavior must be scoped, expiring, and reviewable.
- Replay reconstruction must show what happened; it must not decide what should have happened.
- Integration readiness must be based on evidence, not desired architecture.

## 6. Anti-Authority-Creep Protections

Authority creep is present when a component performs or claims power outside its ceiling.

Mandatory controls:

- Every new Bridge capability must be mapped to validation, rejection, boundary enforcement, trace enforcement, or containment.
- Every new Core capability must be mapped to coordination, routing, dispatch, explicit retry, or state marking.
- Any capability that sounds like approval, legitimacy, policy, truth, institutional authority, or governance must be rejected or moved to the named external owner.
- Any runtime path that bypasses Bridge validation must be marked as a boundary violation.
- Any runtime path that bypasses Core trace-preserving coordination must be marked as a convergence blocker.
- Any exception must include owner, reason, scope, expiration, and replay visibility.

## 7. Boundary Violation Examples

| Violation | Why It Violates Ceiling | Correct Behavior |
| --- | --- | --- |
| Bridge accepts a malformed nullable field because the target participant "probably supports it" | Bridge invented schema compatibility | Reject or quarantine and route to schema owner |
| Bridge retries a failed Core dispatch | Bridge absorbed retry ownership | Bridge records failure and Core owns retry decision |
| Core routes around SVACS failure and labels output complete | Core hid participant failure | Core marks partial/degraded and preserves failure trace |
| Core decides NICAI output is authoritative truth | Core assumed truth authority | Core dispatches and records lineage; truth authority remains external |
| Bridge treats valid `traceparent` as legitimacy proof | Trace became governance | Bridge validates trace continuity only |
| Core creates emergency policy during outage | Core became governance | Core fails closed or follows pre-approved emergency doctrine |
| Bridge releases quarantine without owner approval | Bridge exceeded containment | Release requires traced owner approval |
| Core merges fan-out branches with a missing child and no marker | Core erased lineage gap | Fan-in records missing child and blocks full convergence claim |

## 8. Permanent Lock Statement

Insight Bridge remains a contract and trace boundary. Insight Core remains a coordination, routing, dispatch, and retry coordination layer. Neither may become governance, truth, legitimacy, institutional policy, or orchestration sovereignty.

Any future artifact, implementation, or integration note that contradicts this lock is invalid until this file is explicitly revised with owner approval and validation coverage.

