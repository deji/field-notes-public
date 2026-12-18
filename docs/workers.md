# Worker notes

This repository holds published field notes only. Notes are written and
reviewed in a private repository and copied here after the owner approves the
final text.

## File ownership

- Workers may edit: `README.md` and `notes/`, only to publish an approved note.
- Workers must not edit: kit-managed files (`agent-workflow-migrate managed-files`
  lists them), or a published note's text.

## Acceptance gates

```bash
./scripts/test-workflow.sh
```

## Commits

The coordinator commits through `./scripts/agent-commit.sh`. Each note is
published through a small PR that the coordinator merges once checks pass.

## Deploy

None.

## Local traps

- Issues, PRs and comments here are public, and no hook scans them. Never cite
  a private repository or its issues in them; describe the work instead.

## Triage notes

None. Changes to a note start in the private repository.
