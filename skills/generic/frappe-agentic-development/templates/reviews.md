# <Feature> — independent evidence

Append a section per candidate; retain stale and failed attempts. Coordinator records
both roles' reports. Link sanitized artifacts that the next session can actually read.

## <run / phase / attempt> — <base..head> against <spec revision>

- Fresh QA session / independent reviewer session / UTC:
- Environment and import proof, browser target revision, fixture and provider mode:

| Acceptance ID | Command or browser steps + role | Expected → observed | Exit, case counts, skips and retries | Result | Evidence link |
|---|---|---|---|---|---|
| <ID> | <exact sanitized action> | <specific effect> | <numbers or manual> | BLOCKED | <artifact or missing reason> |

| Finding ID | Severity / criterion | File:line and reproduction | Required correction | Resolution SHA and independent recheck |
|---|---|---|---|---|
| <ID> | <impact> | <observed vs required> | <scope> | OPEN |

Record `none` if no findings. Include regression baseline/fixed outcomes, screenshot
matrix, dependency checks, untested gaps and any spec drift. Append this outcome object
with actual values; the initial blocked state is not a verdict. Each role must cite its
own evidence. Never parse free text as a completion signal.

```json
{
  "run": "<run>", "phase": "P1", "attempt": 1, "head": "<sha>", "spec": "<revision>",
  "criteria": {"P1-A": "BLOCKED", "P1-B": "BLOCKED"},
  "qa": "BLOCKED", "review": "BLOCKED", "open_findings": [],
  "evidence": [], "gaps": ["Awaiting verification"],
  "decision": "BLOCKED", "next": "Obtain independent evidence"
}
```

Criterion and role values: `PASS`, `FAIL`, `BLOCKED`. Decisions: `ACCEPTED`,
`FIX_REQUIRED`, `BLOCKED`. Require exactly the approved criterion IDs and verify links,
observations, head and unresolved findings before accepting. A pipeline verdict, if
required, ends its separate QA report, not this ledger.
