# Repository Guidelines

## Role of Codex
Codex is a development assistant for this repository. Codex helps plan, implement, review, and document work, but it is not part of Project Forge's runtime architecture.

## Working Rules
Work milestone by milestone using [Plan.md](F:\research\agent_flow\Plan.md) as the source of truth. Do not implement future milestones early, even if the next step looks obvious. For substantial work, write or update a plan before coding and restate the in-scope requirements at the start of implementation.

Keep diffs small, reviewable, and easy to revert. Prefer narrow changes that finish one acceptance target at a time. Avoid mixing refactors, dependency changes, and new features in the same patch unless the milestone requires it.

## Delivery Discipline
Complete one milestone before starting the next. Each milestone should end with:
- code and tests for the milestone only
- validation evidence
- documentation updates in [Documentation.md](F:\research\agent_flow\Documentation.md)

Stop when the current milestone is complete, blocked, or reveals a plan gap that needs approval.

## Validation
Run validation after every change set. Validation should match the work performed and may include unit tests, linting, type checks, smoke tests, and manual verification notes. Do not claim completion without validation output.

## Safety Rules
Ask before destructive actions such as deleting branches, rewriting history, removing large sections of code, or wiping data. Ask before adding major dependencies, external services, or new infrastructure. If a task would materially expand scope, stop and get approval instead of folding it into the current milestone.
