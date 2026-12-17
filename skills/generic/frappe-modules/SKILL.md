---
name: frappe-modules
description: >
  Module-by-module map of Frappe Framework for development: where each subsystem lives in
  code and how to extend it, covering model, database, desk, core, automation, workflow,
  printing, email, realtime, search, permissions, custom, integrations and testing. Trigger
  on "where in Frappe is X", "how does the framework do Y", "which file handles Z", or any
  framework internals question. For building features see frappe-framework-development; for
  ERPNext see erpnext-modules; for HR see hrms-modules.
---

# Frappe Modules

Frappe 16.60.2 in this bench. Frappe is organised as Python packages under `frappe/`, not as
ERPNext-style modules. Paths below are relative to `apps/frappe/frappe`.

## Model — `model/`

The Document lifecycle. `document.py` is the base class: `insert`, `save`, `_submit`,
`_cancel`, `load_from_db`, and the hook runner `run_method`.

- `db_query.py` builds list queries and applies permission conditions.
- `naming.py` resolves autoname and naming series.
- `mapper.py` copies one doctype into another via a map definition.
- `workflow.py` applies the Workflow doctype during save.
- Change it here only when the behaviour is genuinely framework-wide. For one doctype, use a
  hook or `override_doctype_class`.

## Database — `database/`

`database.py` wraps MariaDB and Postgres behind one API: `get_value`, `set_value`, `sql`,
`exists`, `count`. Query building goes through `frappe/query_builder/`, which emits dialect-correct
SQL. Write new queries with the query builder rather than raw SQL so they survive a database
change.

## Desk — `desk/`

The admin UI server side. `form/`, `listview.py`, `reportview.py` and `query_report.py` back
the screens. `doctype/` here holds desk-only doctypes such as Workspace and Desktop Icon.

## Core — `core/doctype/`

The doctypes every site needs: DocType, DocField, User, Role, Has Role, File, Communication,
System Settings, Module Def, Page, Report, Server Script, Scheduled Job Type. This is the
schema of the framework itself.

## Automation — `automation/` and `workflow`

`automation/` runs Assignment Rules, Auto Repeat and Milestones. Workflow state transitions
live in `model/workflow.py` backed by the Workflow doctype. An Email Account set as default
outgoing is what delivers the notifications.

## Email — `email/`

`doctype/email_account`, `email_queue` and `sendmail`. All outgoing mail passes through the
queue, drained by a scheduler job. Inbound mail is pulled by the same account on a schedule.

## Printing — `printing/`

`print_format` and the PDF renderer. Print formats are Jinja or the drag-and-drop builder.
Override a print format per doctype; don't edit the standard one.

## Realtime — `realtime/`

`publish_realtime` fans events out through the socketio process (`node`). Nothing arrives in
the browser unless that process is running.

## Search — `search/`

Global search and the link-field search backend. `full_text_search` powers the desk search
bar. Search indexing runs in the background, so a freshly imported record may not appear
immediately.

## Permissions — `permissions.py`

Role permissions, user permissions and permission query conditions combine here. This is the
file to read when a user can or cannot see a record and the reason isn't obvious from the
doctype settings.

## Custom — `custom/`

Client Script, Server Script, Custom Field, Property Setter and Custom DocPerm. These are the
supported ways to change a standard doctype without editing its app. They export as fixtures.

## Integrations — `integrations/`

OAuth, webhooks, connected apps and the REST auth backends. Token generation for API access
lives with the User doctype.

## Testing — `testing/` and `tests/`

`FrappeTestCase` and the test runner. `test_runner.py` discovers `test_*.py`. Run a single
module with `bench --site <site> run-tests --module <dotted.path>`.

## Commands — `commands/`

The `bench` subcommands: `new-site`, `migrate`, `backup`, `restore`, `run-tests`, `execute`.
Each is a Click command registered through the app's `commands` hook.

## What changed after 16.60

The "What's new in Frappe Framework?" playlist, July to November 2026, shows features newer
than this checkout: attachments gallery, document templates, list layouts, Frappe UI islands,
MCP and Flow AI. Confirm one exists in this tree before building on it.
---
