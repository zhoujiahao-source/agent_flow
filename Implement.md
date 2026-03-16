# Project Forge Implementation Rules

## Source of Truth
Use [Plan.md](F:\research\agent_flow\Plan.md) as the source of truth for sequencing and scope. If implementation pressure conflicts with the plan, the plan wins until it is explicitly updated.

## Execution Rules
- Work one milestone at a time.
- Before coding, restate the active milestone goal and scope.
- Do not pull work forward from a future milestone.
- Keep changes small enough for straightforward review and rollback.

## Validation Rules
- Run milestone-specific validation after coding.
- Do not mark a task complete without validation evidence.
- If validation fails, fix the current milestone or stop and document the blocker.

## Documentation Rules
After each milestone:
- update [Documentation.md](F:\research\agent_flow\Documentation.md) with status
- record major decisions and known issues
- add a short retrospective note

## Escalation Rules
Stop and ask before destructive actions, major dependency additions, or scope changes that cross milestone boundaries.
