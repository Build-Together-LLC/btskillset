---
name: frappe-framework-development
description: >
  Decide how to build something on Frappe Framework: DocType design, hooks, REST, webhooks,
  permissions, fixtures, patches, caching, realtime, client scripts, portal pages, tests and
  virtual doctypes. Trigger on "how do I build X in Frappe", "which hook", "custom app
  structure", "webhook vs doc_event", "permission rule", "patch or fixture", "virtual
  doctype", "client script vs server script", or any framework implementation choice. For
  ERPNext business processes use erpnext-functional-decisions; for payments and hosting use
  frappe-integrations.
---

# Frappe Framework Development

Rules for building on Frappe, drawn from the Build with Hussain framework playlists (Frappe
Framework Tutorials, All About DocType Form, Frappe Bites, the Event, Merchandise, Hazelnode
and Batwara build-alongs) and the two Frappe School framework courses. Checked against Frappe
16.60.2 in this bench. Video ids point at https://www.youtube.com/watch?v=<id>.

## App layout

- `bench new-app <name>` then `bench --site <site> install-app <name>`. Code lives in
  `apps/<name>/<name>/`.
- `hooks.py` is the only integration point: `doc_events`, `fixtures`, `scheduler_events`,
  `override_doctype_class`, `app_include_js`, `permission_query_conditions`. Don't monkeypatch.
- `bench start` runs the Procfile: web, socketio, watch, schedule, worker. A job queued with
  `frappe.enqueue` does nothing until the worker process is running.

## DocType design

- Field types seen used and confirmed in `frappe/core/doctype`: Data, Link, Select, Table,
  Check, Currency, Date, Attach, HTML, Button, Code, Autocomplete, and the layout fields
  Section Break, Column Break, Tab Break.
- `Fetch From` copies a value off a linked document when the link is set. It runs once, on
  change of the link, so it does not stay in sync afterwards.
- `depends_on` and `mandatory_depends_on` take an expression evaluated client side, e.g.
  `eval:doc.status=='Approved'`.
- Child tables: enable "Allow Bulk Edit" only for grids users edit in volume. Set the
  default of an owner field to `user` so it fills with the session user.
- Submittable doctypes (is_submittable) get docstatus 0/1/2 and amend. Use them only when you
  need a frozen record. Naming rules like `AR-{MM}-{YYYY}-{###}` go in the naming series, and
  the field must be Autoname set to "naming_series".
- A Single doctype stores one record. Use it for settings.
- List view indicators come from `get_indicator` in the doctype JS, returning
  `[label, color, filter]`.

## Server vs client logic

- Server Script for logic an admin should be able to change without a deploy; a Python method
  in the app for anything tested or reused.
- `doc_events` hooks fire for every document of that type, including inside patches and
  imports. Guard with `frappe.flags.in_import` / `in_patch` when the hook should not run then.
- Client Script or doctype JS for form behaviour. `frm.set_query` filters a Link field.
- `frappe.ui.keys.add_shortcut` registers a keyboard shortcut.

## REST and webhooks

- `/api/resource/<DocType>` and `/api/method/<dotted.path>` are the two surfaces. Token auth
  uses `Authorization: token <key>:<secret>`.
- A method called over HTTP must be `@frappe.whitelist()`. It is a public endpoint otherwise.
- Webhook doctype posts a document event to an external URL. For anything that must not lose
  events, write a Webhook Log doctype and retry from a scheduler job instead of trusting the
  one-shot delivery. Verify inbound signatures before acting on them.
- `ignore_csrf` in site config is a local-development switch only. Never on a deployed site.

## Permissions

Three layers, in order: Role Permission (can this role read this doctype), User Permission
(which records), Permission Query (a WHERE clause added to lists). A query condition that
doesn't match the user permission rules will hide records the user should see.

## Data migration

- Fixtures export named records to JSON that deploys with the app. Use them for Custom Field,
  Property Setter, Workflow, Role. Re-export after any change or the file goes stale.
- Patches in `patches.txt` change existing data once. Use a patch when a fixture can't express
  it, such as renaming a field that already holds data.
- Data Import for bulk records. Enable "Include in Import Template" on fields users must fill.

## Performance and realtime

- `frappe.cache` (Redis) for derived values; `get_cached_doc` for a document read many times
  in one request. Set a TTL on anything that can change.
- `frappe.get_all(..., as_iterator=True)` streams large lists instead of loading them.
- `frappe.publish_realtime` pushes to the browser over socketio. It only arrives if the
  socketio process is up.

## Virtual doctypes

A virtual doctype has no table; its controller implements `get_list` and `get_count` against an
external API. Use it to surface a third-party service (the Hetzner build-along does this) rather
than syncing into real tables. You lose reports, links and permissions on individual rows.

## Portal and frontend pages

- www/ pages with Jinja for simple portal pages, HTMX for partial updates without a SPA.
- A full app UI belongs in a frappe-ui + Vue app under the app's `frontend` folder, built by
  the `watch` process. See `frappe-frontend-decisions`.

## Tests

- `frappe.tests.utils.FrappeTestCase` with `IntegrationTestCase` for tests that touch the
  database. Run with `bench --site <site> run-tests --app <app>`.
- Assert on the document state, not on printed output.

## Version notes

The "What's new in Frappe Framework?" playlist (July to November 2026) covers attachments
gallery, the print format builder, document templates, list layouts, disabling apps, Frappe UI
islands, MCP and Flow AI. These postdate the 16.60.x checkout in this bench, so confirm a
feature exists in `frappe/__init__.py` and the doctype list before relying on it.
---
