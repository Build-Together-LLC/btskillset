# <Feature> — spec <revision>

Status: DRAFT · Owner: <role> · App/base: <app@SHA> · Approval: <human decision reference, date>

Replace prompts with decisions; explain any N/A. Keep acceptance IDs stable. For a large
feature link separate phase files from this index; don't send every file to each executor.

## Outcome and boundaries

- Persona, problem today, example input → expected user-visible result:
- Included / excluded / success measure:
- Existing route and callers; source references and REUSE / EXTEND / NEW rationale:
- Owning app, versions, hard dependencies in install order, optional behavior if absent:
- Decisions and trade-offs; questions still blocking approval:

## Data, access and transitions

| DocType / owning app | Fields, types, links and source of truth | Ownership and Company boundary | Query, index or uniqueness rule and why |
|---|---|---|---|
| <record> | <required fields, defaults> | <scope, server derivation> | <filters, expected volume, contention> |

| Persona / role | List and read scope | Create / change / cancel | Explicit denials and enforcement point |
|---|---|---|---|
| <include Guest and non-owner> | <row and field limits> | <allowed states> | <direct ID, other Company> |

- State machine: <from → event/actor → to; invalid transitions, expiry, timezone>
- Concurrency: <transaction, lock or constraint, idempotency key scope, duplicate outcome>
- Money: <Company, pricing authority, currency, precision, taxes and rounding order>.
  Server recomputes totals from trusted inputs; specify stale quote and tampering behavior.
- Migration/backfill, compatibility, audit effects and rollback:

## Interaction contract

| UI route or caller | Existing operation or endpoint + verb | Inputs, validation, authorization | Response, errors, side effects and retry |
|---|---|---|---|
| <action> | <path/signature> | <trusted vs client fields> | <success and conflict> |

- Components and states: <loading, empty, success, error, keyboard, mobile, themes>
- External boundaries: <jobs, delivery guarantees, provider sandbox and live gaps>

## P1 — <one user outcome>

Depends on: <accepted phases/PRs>. In scope: <paths, callers>. Out of scope: <limits>.
Trace: <UI/caller → method → persisted effect → permission checks → verification>.

| ID | Given / when | Then, including forbidden effects | Required test and evidence |
|---|---|---|---|
| P1-A | <authorized actor and input> | <visible result after reload> | <integration + UI proof> |
| P1-B | <unauthorized actor or race> | <denial and unchanged data> | <negative test> |

Repeat per slice. Record approved amendments with old/new decision, reason, affected IDs,
review reference and revalidation required. Don't mark implementation status in the spec.
