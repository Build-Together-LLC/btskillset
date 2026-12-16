# Fresh-session prompts

Replace bracketed values. Start with planning, then paste the common packet plus **one**
role into a new session per dispatch. Use the same pinned candidate for both reviewers.
If the harness cannot open an independent session, give the packet to the human operator.

## Planner — no edits

```text
Plan [outcome] for [personas] in [app/source, branch] with [constraints and non-goals].
Read project rules. Trace existing callers and a working example through upstream and
custom code. Show reuse/extend/new with paths and reasons. Ask one high-impact unresolved
decision at a time with a recommendation and trade-off. Use the spec template at [path].
Describe ownership, roles, Company, trusted totals, endpoints, indexes, contention,
install order and acceptance evidence. Slice by user outcome, not layers. Return the
spec for human review. No code, provisioning, commits or launch of another phase.
```

## Common packet for each subsequent role

```text
Run [ID], phase [ID], attempt [n]. Read [project rules], [approved spec path + revision
and approval], [progress path], [reviews path] and [relevant source references].
Base [SHA], candidate or starting head [SHA], allowed branch/worktree [location], scope
[paths], lease/test site/ports [aliases], test recipe [path]. Limits [deadline, task
timeout, remaining cost/tokens and retries]. Verify identity before acting. Sandbox only;
no live calls, credentials in output, installs, pushes, issue changes or merges. Stop on
wrong environment, unowned changes, scope conflict or exhausted budget. Return observed
facts, commands, exits, case counts, head, artifacts, gaps and next action in [reviews
template] format to the coordinator. Do not edit shared ledgers or start another role.
```

## Implementer — one slice

```text
Implement only the specified phase end to end. Follow the existing UI/client and server
patterns, include authorized and denied paths, and exercise the real persisted effect.
Add scoped regression coverage. After the last edit test changed code and callers and
capture UI evidence as applicable. With [commit authority] make a small scoped commit
or return the exact proposed diff for an authorized commit. Flag spec mismatches instead
of changing acceptance. Do not certify your own work or begin the next phase.
```

## QA — independent acceptance

```text
Derive the expected outcomes from the approved phase before reading implementation.
Independently run the scoped checks at the candidate head. Exercise negative cases,
isolation, money and concurrency where relevant. For UI attach sanitized desktop/mobile
and light/dark evidence. Report each acceptance ID with expected vs observed, actual
cases, skips, retries and artifacts. Identify missing proof and give precise reproductions.
Return PASS, FAIL or BLOCKED. No product edits or self-remediation.
```

## Reviewer — independent, read-only

```text
Review the actual base-to-head diff against the approved scope and callers, not the
executor's summary. Check reuse, data migration, optional imports, access and Company
boundaries, transaction races, price authority, indexes and test adequacy. Report each
finding with ID, severity, criterion, file:line, impact and reproduction. Reconcile any
spec drift. Return PASS, FAIL or BLOCKED with evidence. No fixes or posting comments.
```

## Remediation — new writer, same phase

```text
Resolve only [finding IDs] on [candidate SHA]. Explain the cause, fix the affected path
and callers, and add a regression test where appropriate. Do not waive checks or change
the approved spec. Repeat affected verification after your last edit. Return resolution
per finding, scoped commit or diff under [commit authority], test evidence and remaining
gaps. Stop for fresh QA and independent review; never mark your own finding closed.
```
