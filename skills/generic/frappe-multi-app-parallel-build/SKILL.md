---
name: frappe-multi-app-parallel-build
description: >
  Coordinate a suite of several Frappe apps built by many parallel agent lanes on one bench:
  lane and worktree layout, per-lane test sites and locks, stacked PRs, shared-checkout safety,
  hook and patch ordering, local lint gates when CI is unavailable, handoff briefs, honest
  verification and a merge protocol. Use when more than one app or more than one agent writes
  to the same bench at once. Each lane runs frappe-agentic-development for its milestones;
  for a single feature in one app use frappe-agentic-development alone.
---

# Parallel build of a multi-app Frappe suite

Act as coordinator. Split work so each lane owns one repository and one milestone chain.
Agents never share a writable checkout, a site or a lock. Report only what a tool returned.

## Roles

| Role | Owns | Never does |
|---|---|---|
| Coordinator | Plan, briefs, lane assignment, merge order, status | Edit a lane's checkout while the lane is live |
| Lane | One repo, one milestone chain, own worktree, own site | Touch another repo, merge its own PR |
| Reviewer | One frozen head, fresh context | Fix what it reviews |
| Verifier | Clean-site install and full suites on `main` | Mark green without output |

## Inside a lane: the agentic loop

Each lane is one [frappe-agentic-development](../frappe-agentic-development/SKILL.md) run,
scoped to its repo. This skill adds the cross-lane layer; that one governs the milestone.

- Spec: the lane brief points at the approved spec revision. A milestone is one or more of its
  vertical slices; a lane never plans or reapproves scope on its own.
- Per milestone: one slice to a fresh executor, then fresh QA and a separate read-only reviewer
  on the frozen head, then the [decision table](../frappe-agentic-development/references/loop.md).
  Only `ACCEPTED` opens the next stacked milestone; `FIX_REQUIRED` and `BLOCKED` stop the chain.
- Records: the lane keeps its own `progress.md` and `reviews.md` from that skill's templates;
  the coordinator links them from the handoff and the PR's Verification section.
- Isolation: [lane setup](references/lane-setup.md) satisfies its
  [writer isolation](../frappe-agentic-development/references/verification.md); if a lane cannot
  get its own worktree, site and lock, it returns `BLOCKED` instead of sharing.

## Start a lane

1. Write the brief from [templates/lane-brief.md](templates/lane-brief.md): repo, base branch,
   spec line ranges, acceptance, test command, PR base, handoff path. Read only those ranges.
2. Create the isolated setup from [references/lane-setup.md](references/lane-setup.md): worktree,
   `PYTHONPATH`, site, lock, port, then validate the import path before any bench command.
3. Branch each milestone from the previous unmerged branch of the same chain, else the freshly
   fetched `origin/main`. One milestone, one branch, one PR, one commit per step.
4. Open the PR as soon as the milestone is green, then start the next one stacked on it.

## Rules every lane keeps

- Quality gates run locally on every commit: install the repo's hook dispatcher once, never
  re-run a destructive installer in a shared repo. Lint, format, import sort and the
  test-pairing check must pass before the commit exists. CI is a second opinion, not the first.
- Every new source file ships with a paired test. Count only tests you saw run.
- Keep an app importable and migratable at every moment: create the module and controller before
  any hook, patch, modules.txt or JSON points at it; add hook and patch entries last; run
  `python -c "import <app>.hooks"` before saving hook files.
- Schema changes in code use `frappe.db.sql_ddl` or `frappe.db.add_index`.
- Never change an existing Custom Field's fieldtype; add a new fieldname and delete the old one
  in the installer, with an upgrade test.
- Nothing hard-coded to a tenant, company, country or domain: settings and master data only.
- Two apps never define the same hook key as scalars; use lists.
- Purge your site's queued jobs after runs that enqueue; benches without workers overflow.
- Secrets live in the approved store and are used by reference. Never print or commit values.

## Pull requests

Use [templates/pr-description.md](templates/pr-description.md) for every PR, merged ones included.
Attach viewed desktop and phone screenshots when a screen changes. Author commits and PRs as the
configured identity only; add no tool or assistant attribution when the owner forbids it.

## Merge protocol

1. Dependency order: a PR merges after the PRs it stacks on; retarget to the base after each merge.
2. A PR merges only with evidence for its exact head: lint and pairing, its paired suite, a
   migrate on a clean site, and an `ACCEPTED` entry in the lane's `reviews.md` from a fresh QA
   and reviewer, or the owner's explicit local gate when hosted CI or reviewers are unavailable.
   State which gate was used in the PR.
3. Draft PRs are not mergeable; mark ready only after the above.
4. Draft status, held status and a failing hosted check each get a one-line reason in the PR.
5. After the batch, run the verifier lane on `main`: fresh site, install in dependency order,
   migrate, full suite per app. Fix regressions before new scope.

## Honest status

Report estimates as estimates and measured results as results. Separate: implemented, merged,
verified on a clean site, externally certified. Stale spec text never counts as progress.

## Hand off

Each lane writes a handoff: shipped, PR links, exact test counts seen, deviations, requests to
other lanes, open risks, next action. The coordinator appends one paragraph to the shared
context file (append only) and clears worktrees, sites and branches the lane owned once merged.

## Cleanup

Delete scratch sites and databases, worktrees and merged branches only after the owner confirms
the scope, never ones another lane may use, and never production. Look at each target first.
