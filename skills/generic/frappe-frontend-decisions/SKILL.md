---
name: frappe-frontend-decisions
description: >
  Judge frontend decisions for Frappe projects: when to use Vue + Tailwind + FrappeUI versus
  Frappe Builder versus server-rendered desk pages, and how the FrappeUI stack is structured
  (Vite, Vue Router, composables, components). Also covers when a separate product fits:
  Frappe Insights for reporting, Frappe CRM, and payments via RazorpayX. Trigger on "Vue /
  FrappeUI / Tailwind setup", "should this be a custom app or Builder", "desk page vs SPA",
  "Frappe Insights vs report builder", "Builder page", "RazorpayX payouts". For ERPNext
  process design use erpnext-functional-decisions; for HR use frappe-hr-decisions.
---

# Frappe Frontend Decisions

Decide the frontend approach first, then the internals. Sources are the "VueJS, TailwindCSS &
FrappeUI Training" (5 days) and the Frappeverse demo series. Captions are auto-generated;
Days 1–2 and three demos had no caption (marked below).

Sources:
- https://www.youtube.com/playlist?list=PLQGFK8RiEPSII8N7iwhjqrPTQXq1T42Jl
- https://www.youtube.com/playlist?list=PLQGFK8RiEPSLz-pLByQbCJrmjbYrAAEng

## Pick the tool

| Need | Use | Why |
|---|---|---|
| Marketing or content site, layout-driven, maintained by non-developers | Frappe Builder | Visual builder, pages stored as data, copyable between sites |
| App UI with logic, state, routing, role-based screens | Vue + FrappeUI + Tailwind, in a Frappe app | Real code, components, composables, Vue Router |
| Internal data entry that standard forms cover | Desk (server form) | Nothing to build or maintain |
| Ad-hoc analysis over existing doctypes | Frappe Insights | Queries and dashboards without a custom report |
| Outgoing vendor payouts from ERPNext | RazorpayX via the payments app | Payout status tracked against the payment |

Never build a Vue SPA for something Builder or a desk form already does.

## FrappeUI app stack (Days 3–5)

- Vite dev server inside the app's frontend folder; `yarn dev` serves it and the desk loads
  the built assets. When a component renders blank, check the dev server log and the browser
  console before anything else — a file not imported or not loaded fails silently on screen.
- FrappeUI ships the component set (Button, Dialog, Form, ListView and so on) styled with
  Tailwind. Use them before writing your own; they already handle focus, keyboard and theming.
- Break the screen into components early. A page file that fetches, formats and renders will
  not survive the second screen.
- Vue Router for multiple pages: route per view (list, detail, cart, checkout), route params
  for the record name, and navigation guards where a screen needs an authenticated user.
- Composables hold shared state and data fetching (cart contents, session, resource calls),
  so components stay render-only. A `createResource`/`createListResource` call belongs in a
  composable, not copied per component.
- Talk to Frappe through its REST API (`/api/resource`, `/api/method`) using the site session;
  don't add a second backend.

## Builder (Frappeverse, Suraj Shetty)

- A page is blocks you can copy between sites: copy the page body from one site and paste it
  as a new page on another. No export tooling needed for a single page.
- Use it for brochure sites and landing pages. The moment a page needs application state
  (cart, logged-in user data, multi-step logic), move that part to a FrappeUI app.

## Insights (Frappeverse, Saqib Ansari)

- Insights v2 runs queries against the site's own doctypes and builds dashboards from them.
  Choose it over a custom Script Report when the question is analytical and the data already
  lives in standard doctypes.
- Keep a Script Report only when the output must be embedded inside a doctype form or enforce
  row-level rules the query builder can't express.

## Payments (Frappeverse, Resilient Tech)

- RazorpayX handles outgoing payouts (vendor payments), not customer collections. It sits on
  top of ERPNext Payment Entries, so the accounting entry still comes from ERPNext; the
  integration adds the transfer and its status.

## CRM (no caption)

Frappe CRM had a release demo in this series, but no caption was available. Don't assert its
feature set from this skill; check the CRM repo or docs.

## No captions for

Vue/FrappeUI Days 1 and 2 (DOM manipulation, Vue basics, API calls, Tailwind basics), the
Frappe CRM demo, and Builder Part 1. Days 3–5 assume that material, so treat basic Vue and
Tailwind syntax as unverified against this series.
---
