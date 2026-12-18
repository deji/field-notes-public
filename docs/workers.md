# Worker notes

This file holds only what is specific to this repository. Orchestration lives in
the global `t3-cheap-workers` (T3 Code) and `orca-cheap-workers` (Orca) skills,
and the workflow reference is `docs/agent-workflow.md`; nothing from those
belongs here. `agent-workflow-migrate upgrade` keeps this file unless
`--refresh-workers-doc` is passed, so fill in the placeholders and keep them
current.

## File ownership

- Workers may edit: <!-- TODO: paths, packages, or "anything not listed below" -->
- Workers must not edit: <!-- TODO: paths, generated files, vendored code -->

## Acceptance gates

```bash
./scripts/test-workflow.sh
./scripts/test-workflow.sh
```

<!-- TODO: name the app-level gate (browser/e2e/scene script) the coordinator
runs before review. -->

## Commits

Workers do not commit unless this section says so. Commits go through
`./scripts/agent-commit.sh`.

<!-- TODO: say who commits in this repository. -->

## Deploy

<!-- TODO: "none", or the deploy steps and the runtime they target. -->

## Local traps

<!-- TODO: processes or ports not to touch, slow suites, generated files. -->

## Triage notes

<!-- TODO: repository-specific notes for issue-triage (architecture splits, key paths, or "none"). -->
