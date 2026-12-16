# From a brief to an approved slice

## Give the agent the right information

A **model** generates likely outputs, including proposed tool calls. A **harness**
assembles instructions, selects a model, exposes tools, enforces permissions and
returns results. A browser, shell, repository reader or MCP connector is a **tool**;
access to one does not imply authority to use every operation. A **skill** supplies a
repeatable method, not new permissions. Check actual tool availability and privacy
policy; never send private source to an unapproved model or service.

**Tokens** are model-specific chunks of input and output. The **context window** is
finite working space for instructions, conversation, retrieved content, tool results
and generation, not durable project memory or a subscription quota. Read a few relevant
files, request targeted outputs and save decisions outside chat. Start fresh at phase
and role boundaries or when context is unreliable, not at a universal percentage.
Choose a model for the task's risk, supported tools, privacy and measured cost on a
representative slice. Compaction, a larger model or a second opinion does not verify facts.

Keep stable, reviewed project facts in one instruction source. Check which files the
harness actually loads and resolve conflicts with the owner rather than copying global
preferences into every app. See [agent rules](../templates/agent-rules.md). Put optional
methods in skills, scope in the spec, and transient decisions and evidence in the logs.

## Audit before proposing

- **Greenfield:** capture who does what today, sample inputs and expected outputs,
  failure costs, delivery surface (Desk, portal, SPA, API), accessibility, target Frappe
  branch, deployment constraints, integrations, scale and non-goals. Select a comparable
  working app on the same branch for permissions, tests, CI and assets. Identify what
  needs an approved scaffold; do not bootstrap a bench in planning mode.
- **Brownfield:** map the current route or event through client, method, controller,
  hooks/jobs and tables to its callers and tests. Inspect shipped JSON **and** permitted
  site metadata for custom fields, workflows, permissions and fixtures. Trace migrations,
  exports, public contracts and other apps reading or writing shared data. Capture the
  reported failure as evidence; don't rerun it just to believe it.
- **Both:** read the installed version's Frappe and relevant upstream app source, plus
  custom apps. Check standard document operations, whitelisted methods, query filters,
  existing extensions, validation and tests, not just documentation. For each candidate
  record `app@revision:path/symbol | callers | REUSE/EXTEND/NEW | reason`. Prefer
  permission-aware standard operations. Justify a new endpoint with a concrete gap
  (e.g. an atomic reservation, not a wrapper around CRUD). Own customizations in the
  designated app; don't patch upstream to make a local feature work.

## Ask decision questions, not a questionnaire

Use a “grill me” interview without needing a separate skill. Ask the highest-impact
unresolved question first. Offer a recommendation, alternative and consequence. Save
answers, follow the selected branch and stop when acceptance can be tested. For example:

1. “Is capacity attached to the venue or each independently bookable resource? I suggest
   the resource so two rooms can be reserved simultaneously. Is a room ever shared?”
2. “Are anonymous holds allowed? Signed-in only avoids an ownership recovery flow.
   If guests are essential, how do they prove control, expire a hold and cancel?”
3. “Which timezone and cutoff govern cancellation? Should an expired hold free capacity
   immediately? What happens when the last space is claimed twice?”
4. “Which Company owns the resource and price? Are taxes included? Which currency,
   precision and rounding policy apply? May the server reject a changed quote?”

Use the [spec template](../templates/spec.md). Walk a human through the role matrix,
state transitions, unauthorized direct calls, schema and indexes, concurrency rule,
release dependencies, test cases and exclusions. Do not infer approval from silence.

## Example: book one resource

Illustrative decisions, not defaults: signed-in members, exclusive pre-defined slots,
no overlapping slots per resource, no online payment. A Company owns each resource.

| Phase | Working tracer bullet | Acceptance example |
|---|---|---|
| P1 | Member opens availability → permitted list → Company/resource/time query → render selectable slots | Own Company visible; changing the request cannot expose another Company's slots; empty day explained |
| P2 | Member reserves → atomic server action → booking plus capacity change → confirmation after reload | Two distinct members race for the last slot: one booking, one conflict. A retry by the winner with the same key cannot create a second booking or change the server price |
| P3 | Owner cancels → authorized transition → release once → slot visible again | Another member cannot cancel by ID; a duplicate cancellation cannot release twice |

Don't split into “all DocTypes”, then “all APIs”, then “all screens”. Split a large slice
again by persona or outcome. Preserve the existing stack and components: Desk, Vue with
Frappe UI, or React with the project's SDK and shadcn/ui if chosen. Check installed
component examples and API client conventions; do not force an SDK migration or rewrite.
For uncertain choices, agree on a time-boxed, isolated POC with the same fixture and
comparison criteria for each option. Have the human pick one; don't merge experiments
as product code. Make additional UX polish a separate approved phase with before/after
criteria; usable states, permissions and responsive checks still belong in each slice.
