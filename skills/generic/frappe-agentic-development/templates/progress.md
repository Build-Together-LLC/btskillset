# <Feature> — progress

Coordinator only. Use one run header per approved budget. Append one row per dispatch or
decision. Never overwrite failed attempts or copy secrets. Resume from evidence, not a tick.

- Run ID / start UTC / deadline UTC / task timeout:
- Spec revision, approval reference and spec commit:
- Approved scope, base SHA, branch, last accepted SHA and dependency gates:
- Resource lease ID, owner, expiry, isolated site alias, port allocation, import proof:
- Limits: phases, candidate iterations, retries, total cost or metered tokens:

| UTC | Phase / attempt | Role | Head | Outcome | Evidence or review IDs | Cumulative usage / retries | Next action, blocker and owner |
|---|---|---|---|---|---|---|---|
| <time> | P1 / 1 | coordinator | <base> | READY | <approval + isolation> | <used / cap> | <dispatch P1> |

Use `READY`, `RUNNING`, `IN_REVIEW`, `FIX_REQUIRED`, `BLOCKED`, `ACCEPTED`. Only the
coordinator accepts on evidence. Record last accepted SHA, exact resume point and lease
release at handoff. A scope change needs a new approval, not an edited historical row.
