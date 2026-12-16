# Project rules template — not active instructions

Adapt only after reviewing existing project rules and obtaining approval. Keep one
canonical source (`AGENTS.md` or the harness's supported equivalent); don't overwrite
other instructions. Replace brackets, delete irrelevant lines and verify commands locally.

## Working in [app]

- Purpose: [users and outcomes]. Own [paths]; read [upstream and sibling apps] only.
- Supported versions, dependency order and optional boundaries: [source references].
- Start here: [route, server entry, DocType, permission and test examples].
- Use [existing client, components, naming and framework conventions]. Reuse upstream
  before adding endpoints. Enforce ownership, Company scope and totals on the server.
- Read [approved spec location], [progress] and [reviews]. One phase per fresh executor.
  Record drift for human review; separate fixes from new scope. Independent QA required.
- Use only [isolated environment procedure]. Verify worktree imports, site and origin.
  No production writes. Obtain secrets through [approved mechanism], never in this file.
- From [working directory] run [verified scoped unit/integration and caller commands];
  UI: [browser command, fixtures and screenshot location]; lint: [verified command].
- Use [commit convention and PR target policy]. Include Why / What / How, evidence,
  gaps and dependency gates. Never stage unrelated edits, force push or auto-merge.
