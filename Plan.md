# Project Forge Plan

## Planning Rules
- Deliver milestones in order.
- Treat the current milestone as the only implementation scope.
- Re-open planning before any scope expansion.

## M1 Repository Skeleton
### Goal
Establish the initial repository structure, development workflow, and baseline validation.
### Scope
Set up source, tests, config, docs, and minimal entry points needed to start implementation safely.
### Non-Scope
Business logic for approvals, tools, orchestration, memory, or scheduling.
### Acceptance
The repo has a clear layout, baseline tooling, and a repeatable local development path.
### Validation
Run formatting, lint, test discovery, and a basic startup or import smoke check.
### Risks
Picking a structure that is too rigid or too heavyweight for early milestones.
### Stop Conditions
If M1 requires runtime behavior beyond skeleton concerns, stop and defer to M2+.
### Rollback
Revert repository scaffolding and tooling changes as a single unit.

## M2 Thread / Turn / Event Flow
### Goal
Define and implement the core domain flow for threads, turns, and events.
### Scope
Core models, lifecycle transitions, event emission, and persistence boundaries needed for the flow.
### Non-Scope
Approval policy logic, tool execution, long-term memory, and scheduling decisions.
### Acceptance
A thread can process turns and produce auditable events through the intended lifecycle.
### Validation
Run unit tests for models and flow transitions plus end-to-end smoke coverage of the basic lifecycle.
### Risks
Ambiguous lifecycle boundaries can cause rework in approvals and orchestration.
### Stop Conditions
If approval or tool semantics are required to finish the core flow, define interfaces only and stop.
### Rollback
Revert the flow implementation to the last passing skeleton baseline.

## M3 Approvals
### Goal
Add explicit approval handling to the core flow.
### Scope
Approval requests, approval states, policy hooks, and blocked or resumed execution paths.
### Non-Scope
Tool-specific policy logic, memory strategies, and scheduling features.
### Acceptance
The system can pause for approval, record decisions, and continue or halt correctly.
### Validation
Run scenario tests for approve, reject, timeout, and retry behaviors.
### Risks
Approval logic may leak into orchestration or tool layers if interfaces are weak.
### Stop Conditions
If approvals need tool execution internals not yet designed, stop at interfaces and document the gap.
### Rollback
Disable approval integration points and revert to the M2 event flow.

## M4 Tools
### Goal
Introduce the tool execution layer.
### Scope
Tool registration, invocation contracts, execution results, and failure handling.
### Non-Scope
Full orchestration policy, advanced scheduling, and production-scale security hardening.
### Acceptance
The runtime can execute allowed tools, capture outputs, and surface failures consistently.
### Validation
Run unit tests for tool contracts and integration tests for success, failure, and invalid invocation paths.
### Risks
Tool APIs may grow ad hoc and become difficult to secure or validate.
### Stop Conditions
If orchestration rules are required to proceed, add extension points only and stop.
### Rollback
Revert tool execution changes and preserve the approved flow without tool calls.

## M5 Orchestration
### Goal
Connect flow, approvals, and tools into a coherent orchestrator.
### Scope
Execution sequencing, state coordination, retry boundaries, and observable orchestration outcomes.
### Non-Scope
Long-term memory optimization, scheduler-driven automation, or advanced scaling.
### Acceptance
The orchestrator can drive a full request path across the implemented components deterministically.
### Validation
Run end-to-end tests covering normal flow, failure recovery, and approval-mediated tool execution.
### Risks
Cross-component coupling may make later hardening expensive.
### Stop Conditions
If memory or scheduler requirements become mandatory, stub interfaces and defer to M6.
### Rollback
Revert orchestrator composition and fall back to validated component-level execution.

## M6 Memory + Scheduler
### Goal
Add memory and scheduling foundations without destabilizing the orchestrator.
### Scope
Short- and long-horizon memory boundaries, scheduler triggers, deferred work handling, and recovery paths.
### Non-Scope
Distributed scheduling, advanced ranking, and speculative autonomous behaviors.
### Acceptance
The system can persist needed context and resume or trigger work on a defined schedule.
### Validation
Run tests for persistence, resume behavior, scheduled execution, and restart recovery.
### Risks
State consistency and replay behavior may become difficult under failure conditions.
### Stop Conditions
If hardening work is needed to safely ship memory or scheduler features, stop and defer to M7.
### Rollback
Disable scheduler paths and revert to direct orchestration with minimal memory support.

## M7 Hardening
### Goal
Make the v1 system reliable, observable, and ready for controlled use.
### Scope
Robust validation, logging, metrics, error handling, configuration cleanup, and operational safeguards.
### Non-Scope
Net-new product features or expansion beyond the v1 architecture.
### Acceptance
The implemented system meets the v1 done-when bar with documented limits and stable validation.
### Validation
Run the full test suite, linting, type checks, smoke tests, and milestone regression coverage.
### Risks
Late hardening may expose foundational design weaknesses from earlier milestones.
### Stop Conditions
If hardening requires architectural changes outside v1 intent, stop and re-plan explicitly.
### Rollback
Revert the hardening batch in slices, keeping the last stable milestone-complete state.
