# Project Forge Documentation

## Current Status
Project Forge is in pre-implementation setup. The repository currently contains planning and operating documents only. No application code has been added yet.

## Major Decisions
- The working directory `F:\research\agent_flow` is the project root for Project Forge.
- Delivery will follow milestones M1-M7 in [Plan.md](F:\research\agent_flow\Plan.md).
- Codex is a development assistant only and is not part of the runtime architecture.
- Future implementation should favor small, reviewable changes with validation after each step.

## How to Run
There is no runnable application yet.

Current repository workflow:
1. Review [Prompt.md](F:\research\agent_flow\Prompt.md) for the project goal and v1 boundaries.
2. Use [Plan.md](F:\research\agent_flow\Plan.md) to select the active milestone.
3. Follow [Implement.md](F:\research\agent_flow\Implement.md) during execution.

## Known Issues
- No repository skeleton, source tree, or tests exist yet.
- No build, lint, test, or packaging commands are defined yet.
- The enclosing git root is currently `F:\research`, not `F:\research\agent_flow`.

## Retrospective
Initial project setup is intentionally documentation-first. This reduces the risk of accidental scope creep and creates a clear contract for milestone-driven implementation.
