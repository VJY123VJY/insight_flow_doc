# TRACE_DOCTRINE_v1

## 1. Scope

This doctrine defines the trace rules required for Insight runtime convergence. It locks what trace continuity means before Flow, Bridge, Core, SVACS, NICAI, Bucket, and transport bindings attempt live integration.

Trace is not governance. Trace does not grant legitimacy, create policy, or decide truth. Trace is the auditable continuity layer that lets the stack reconstruct causality, retries, branches, fan-out, fan-in, quarantine, degradation, and human override events without inventing missing runtime facts.

## 2. Trace Purpose

Trace exists to provide:

- Transport continuity across every boundary.
- Causal lineage between parent, child, branch, retry, and replay events.
- Replay reconstructability from recorded event order and parent references.
- Failure visibility without allowing failure handling to become hidden orchestration.
- Audit continuity for operator, institutional, and high-stress deployment review.

Trace must never be used as:

- A policy engine.
- A governance layer.
- A substitute for runtime ownership.
- A reason to accept malformed data.
- A way to infer missing schema, retry, or authority behavior.

## 3. Required Trace Envelope

Every runtime event that crosses a boundary must carry a trace envelope with the following fields:

| Field | Required | Purpose |
| --- | --- | --- |
| `trace_id` | Yes | Stable root correlation for one causal execution. |
| `span_id` | Yes | Current processing segment. |
| `parent_span_id` | Required except genesis | Immediate causal parent. |
| `transport_segment_id` | Yes | Boundary-specific segment for HTTP, Kafka, queue, stream, file, or internal dispatch. |
| `lineage_event_id` | Yes | Unique doctrine-level event identity. |
| `lineage_type` | Yes | `root`, `retry`, `branch`, `fan_out`, `fan_in`, `quarantine`, `degraded`, `override`, `replay`, or `handoff`. |
| `attempt` | Required for retries | Retry attempt number, starting at `0` for first execution. |
| `branch_id` | Required for branches | Branch identity for divergent execution. |
| `join_id` | Required for fan-in | Join identity proving which fan-out children converged. |
| `quarantine_id` | Required for quarantine | Containment identity for rejected or held events. |
| `degradation_marker` | Required for degraded mode | Declared degraded capability and owning participant. |
| `override_id` | Required for human override | Human override reference, operator role, and approval record pointer. |
| `schema_version` | Yes | Contract version used by the event. |
| `producer` | Yes | Producing system or participant. |
| `consumer` | Required on handoff | Intended receiving system or participant. |
| `created_at` | Yes | Event timestamp from the producing boundary. |

Sensitive data must not be placed in portable trace fields. Trace metadata may identify lineage and ownership but must not expose confidential payload content.

## 4. W3C Position

### Interim Baseline

Insight uses W3C Trace Context as the interim propagation baseline for HTTP-compatible transport. The minimum compatible headers are:

- `traceparent` for distributed trace identity and parent relation.
- `tracestate` for vendor or stack-specific trace state where allowed.

For non-HTTP transport, such as Kafka or queue bindings, the same identity model must be carried in message headers or explicit metadata fields. The propagated identity must map back to the same `trace_id`, current `span_id`, and parent reference without regenerating lineage.

OpenTelemetry-style context propagation may be used for instrumentation, but OpenTelemetry is not the doctrine authority. Instrumentation must conform to this doctrine when it conflicts with convenience defaults.

### Future TANTRA Posture

TANTRA posture is planned as the stack-specific trace authority posture for richer causal, replay, retry, branch, quarantine, degradation, and override lineage. TANTRA may add stricter lineage fields and replay semantics, but it may not remove W3C-compatible propagation at public or external boundaries until every participant has an accepted replacement.

TANTRA must remain below governance authority. It can prove continuity. It cannot decide legitimacy.

## 5. Doctrine Regions

| Region | Doctrine Classification | Runtime Evidence In Current Workspace | Locked Doctrine |
| --- | --- | --- | --- |
| Trace purpose | IMPLEMENTED | No runtime code present in `C:\Users\Admin\Desktop\insight_flow`. | Trace is audit continuity, not governance. |
| Transport continuity | IMPLEMENTED | No transport binding present. | Every boundary must preserve trace identity or explicitly record discontinuity. |
| Causal lineage | IMPLEMENTED | No runtime code present. | Every event must have a parent except genesis. |
| Replay reconstructability | IMPLEMENTED | No replay artifact present. | Replay must reconstruct from lineage events without inferred missing state. |
| Retry lineage | IMPLEMENTED | No retry implementation present. | Retries must remain children of the original failed attempt and increment `attempt`. |
| Branch lineage | IMPLEMENTED | No branch implementation present. | Branches must carry `branch_id`, parent span, and branch reason. |
| Fan-out lineage | IMPLEMENTED | No fan-out implementation present. | Every fan-out child must reference the parent span and shared fan-out group. |
| Fan-in lineage | IMPLEMENTED | No fan-in implementation present. | Fan-in must record all joined child spans and reject missing child ambiguity. |
| Quarantine lineage | IMPLEMENTED | No quarantine runtime present. | Quarantine must preserve original trace and add containment identity. |
| Degraded runtime lineage | IMPLEMENTED | No degraded-mode runtime present. | Degraded participation must be declared, traceable, and owner-labeled. |
| Human override lineage | IMPLEMENTED | No override runtime present. | Overrides must preserve original trace and record operator approval reference. |
| Cross-transport continuity | IMPLEMENTED | No cross-transport proof present. | Identity must survive HTTP, Kafka, queue, file, and internal dispatch boundaries. |

Classification note: `IMPLEMENTED` here means the doctrine is explicitly locked by this artifact. It does not claim runtime implementation. Runtime implementation status is separately classified in `RUNTIME_CONVERGENCE_REALITY_CHECK.md`.

## 6. Transport Continuity Doctrine

Transport continuity means a boundary may transform how trace data is encoded, but it may not silently create a new root trace for the same causal execution.

Allowed:

- Map W3C `traceparent` into Kafka headers.
- Map Kafka headers into internal dispatch metadata.
- Add a new child span at each service boundary.
- Record a discontinuity event when an incoming carrier is missing, malformed, or blocked.

Forbidden:

- Generate a new root trace without marking the previous trace as discontinued.
- Drop parent identity during retry, queue, or consumer handoff.
- Treat `trace_id` equality alone as replay proof.
- Hide transport discontinuity behind normal success status.

## 7. Causal Lineage Doctrine

Every event must be causally explainable by one of these lineage types:

| Type | Required Parent | Required Extra Fields | Doctrine |
| --- | --- | --- | --- |
| `root` | No | `entry_boundary` | Starts one execution. |
| `handoff` | Yes | `producer`, `consumer` | Moves execution across a participant boundary. |
| `retry` | Yes | `attempt`, `retry_reason` | Re-executes a failed attempt without creating a new root. |
| `branch` | Yes | `branch_id`, `branch_reason` | Creates a divergent path that must be separately replayable. |
| `fan_out` | Yes | `fanout_group_id`, `fanout_index` | Creates parallel child work. |
| `fan_in` | Yes | `join_id`, `joined_span_ids` | Converges known child work. |
| `quarantine` | Yes | `quarantine_id`, `quarantine_reason` | Contains unsafe or invalid work. |
| `degraded` | Yes | `degradation_marker`, `capability_delta` | Declares reduced runtime participation. |
| `override` | Yes | `override_id`, `operator_reference` | Records human intervention without erasing machine lineage. |
| `replay` | Yes | `replay_run_id`, `replay_source` | Reconstructs from recorded lineage. |

## 8. Replay Reconstructability Doctrine

Replay reconstructability requires:

- Deterministic ordering by parent relation plus event timestamp.
- Explicit schema version per event.
- No replay step may infer missing payload shape, retry behavior, or owner authority.
- A replay gap must produce a replay discontinuity finding, not a guessed reconstruction.
- Replay output must identify whether it is full, partial, blocked, or degraded.

Replay lineage differs from retry lineage:

- Retry lineage records a live re-attempt while the system is handling a failure.
- Replay lineage records after-the-fact reconstruction from stored traces and events.

A retry may later be replayed, but replay does not become a retry.

## 9. Retry Lineage Doctrine

Retries must:

- Preserve the original `trace_id`.
- Create a new `span_id`.
- Reference the failed attempt through `parent_span_id` or explicit `retry_parent_span_id`.
- Increment `attempt`.
- Record `retry_owner`, `retry_reason`, `retry_policy_id`, and `retry_limit`.

Retries must not:

- Hide the original failure.
- Reset lineage to look like a clean first attempt.
- Cross the configured retry limit.
- Move retry ownership from Core to Bridge.

## 10. Branch, Fan-out, And Fan-in Doctrine

Branch lineage applies when execution diverges because of routing, participant selection, institutional context, degraded mode, or human intervention. Every branch must carry:

- `branch_id`
- `branch_reason`
- `branch_owner`
- `parent_span_id`
- `allowed_merge_policy`

Fan-out applies when one parent intentionally creates multiple child executions. Fan-in applies when child executions converge. Fan-in must list every joined child span. Missing children must be visible as missing and must not be treated as successful convergence.

## 11. Quarantine Lineage Doctrine

Quarantine is containment, not punishment and not governance. Quarantine events must preserve:

- Original trace envelope.
- Boundary that quarantined the event.
- Quarantine reason.
- Owning participant.
- Re-entry conditions, if any.
- Replay visibility status.

Quarantined data may not be silently reintroduced. Re-entry requires a new traced event that references the quarantine event.

## 12. Degraded Runtime Lineage Doctrine

Degraded participation must be explicit. A participant may declare degraded runtime only by recording:

- Degraded capability.
- Missing capability.
- Owner.
- Scope.
- Start event.
- Exit condition.
- Trace behavior.

Degraded mode must never be used to silently expand authority or skip trace continuity.

## 13. Human Override Lineage Doctrine

Human override may alter routing, release, quarantine review, or emergency handling only if it records:

- Original trace.
- Override event.
- Operator role or approval reference.
- Reason.
- Expiration or review condition.
- Resulting action.

Human override cannot erase prior lineage and cannot grant Bridge or Core governance authority.

## 14. Cross-Transport Continuity Doctrine

For each transport:

| Transport | Required Continuity Behavior |
| --- | --- |
| HTTP | Use W3C-compatible headers where available and map into internal trace envelope. |
| Kafka | Carry trace metadata in message headers; consumer must continue parent relation or emit discontinuity. |
| Queue | Store trace envelope with message metadata; delayed execution must preserve parent and attempt. |
| Stream | Each emitted record must carry or inherit trace metadata with segment identity. |
| File or bucket | Object metadata or sidecar manifest must bind object to trace envelope. |
| Internal dispatch | Dispatch context must include trace envelope, not rely on process globals. |

If a transport cannot preserve trace identity, that transport is not integration-ready for 20-50 run convergence.

