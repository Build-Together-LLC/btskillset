---
name: erpnext-modules
description: >
  Module-by-module guide to ERPNext covering both the business decision and the code, for
  accounts, buying, selling, stock, manufacturing, subcontracting, assets, projects, CRM,
  support and quality. Trigger on "which ERPNext module", "where in code is X", "how does
  the <module> flow work", "what doctype handles Y", or any ERPNext module design or
  development question. For HR use hrms-modules; for the framework use frappe-modules.
---

# ERPNext Modules

ERPNext 16.60.0 in this bench. Every flow below was confirmed against
`apps/erpnext/erpnext/<module>/doctype`. Doctype counts are from that tree. Video sources are
the "Let's Learn ERPNext!" playlist, https://www.youtube.com/playlist?list=PLQGFK8RiEPSKjsII3xNjZ6DD_UZu0d-rb.

## Accounts — 193 doctypes

Path: `erpnext/accounts`. The largest module; most business logic lives in
`general_ledger.py`, `accounts_controller.py` and `party.py` rather than in the doctypes.

Flow: Sales Invoice posts Dr Debtors, Cr Income + Tax. Purchase Invoice posts Dr Expense +
Tax, Cr Creditors. Payment Entry clears the party. Journal Entry is only for what has no
document.

- Party accounts are subledgers of Debtors and Creditors. Never one ledger per customer.
- `accounts_controller.py` builds the GL entries for every invoice, so a wrong account almost
  always traces to an item default, a tax template or a mode of payment, not to the invoice.
- Advance payments land in `advance_payment_ledger_entry` and are allocated on the invoice.
- Bank reconciliation runs through `bank_reconciliation_tool` against imported statements
  (`bank_statement_import`).
- Period close: `period_closing_voucher` transfers P&L and locks the period. `accounting_period`
  and the company's `accounts_frozen_till_date` block backdated entries.
- `accounting_dimension` adds a custom axis (cost center, project) to every GL entry.
- Budget control sits in `budget` and checks against the GL at submit time.

## Buying — 22 doctypes

Path: `erpnext/buying`. Material Request → Request for Quotation → Supplier Quotation →
Purchase Order → Purchase Receipt → Purchase Invoice.

- The Purchase Receipt is a stock document and lives under `stock`, not here. This module owns
  only up to the Purchase Order plus `supplier` and `supplier_scorecard`.
- `supplier_scorecard` scores vendors from receipt and quality data. Set the standing
  thresholds before relying on the score.
- `buying_settings` holds the defaults: supplier naming, over-receipt allowance.

## Selling — 22 doctypes

Path: `erpnext/selling`. Quotation → Sales Order → Delivery Note → Sales Invoice.

- Delivery Note and Sales Invoice live in `stock` and `accounts`. This module owns the order
  side: `quotation`, `sales_order`, `customer`, `product_bundle`, `sales_team`.
- `product_bundle` explodes into components at delivery. It is not a BOM and creates no Work
  Order.
- `selling_settings` controls over-delivery, item naming and the default price list.
- Pricing rules live in `accounts` (`pricing_rule`), not here, even though they apply to sales.

## Stock — 80 doctypes

Path: `erpnext/stock`. The ledger is `stock_ledger_entry`; reports read it, never `bin`.

- `bin` is a cached balance per item per warehouse. If it disagrees with the ledger, the ledger
  wins and the bin is rebuilt.
- Valuation is per item, FIFO or Moving Average, set on `item`. `stock_ledger.py` applies it.
- `serial_and_batch_bundle` (v15+) records the exact serials and batches on one line. Once an
  item has serials, every movement must name them.
- `stock_reconciliation` sets an absolute qty and value at a date. Opening stock and physical
  counts only.
- `landed_cost_voucher` spreads freight and duty back onto receipt valuation.
- `delivery_note`, `purchase_receipt`, `stock_entry` and `pick_list` all post through
  `stock_ledger.py`.
- Reposting runs through `repost_item_valuation`. It is blocked while a Period Closing Voucher
  is submitted for that date.

## Manufacturing — 52 doctypes

Path: `erpnext/manufacturing`. BOM → Production Plan → Work Order → Job Card → Stock Entry.

- `bom` holds qty per unit, `bom_operation` and the workstation. Cost is material valuation plus
  operation time times the workstation hour rate.
- `work_order` tracks transferred and produced qty. Material must move to WIP before the
  manufacture entry posts.
- `job_card` records time per operation. Skip it only when the BOM has no operations.
- `bom_creator` builds a multi-level BOM from a single screen. `bom_update_tool` pushes a BOM
  change into open Work Orders.
- `manufacturing_settings` holds the default WIP and finished-goods warehouses.

## Subcontracting — 15 doctypes

Path: `erpnext/subcontracting`. A separate module from manufacturing.

- `subcontracting_order` sends raw material to a supplier warehouse. Stock moves; ownership
  stays yours.
- `subcontracting_receipt` brings the finished item back and consumes the supplied material.
- `subcontracting_bom` defines what the supplier needs per finished unit.
- There is a mirror set for inward subcontracting, where you are the subcontractor:
  `subcontracting_inward_order` and its receipt.

## Assets — 28 doctypes

Path: `erpnext/assets`. An asset is a purchase routed to an asset category, not an expense.

- `asset_category` sets the depreciation method, frequency and accounts.
- Buying the asset item creates the `asset` record. `asset_depreciation_schedule` posts the
  periodic journals.
- `asset_movement` tracks location. `asset_maintenance` and `asset_repair` track upkeep.
- `asset_value_adjustment` corrects gross value. `asset_capitalization` merges components into
  one asset.
- Disposal uses the asset's own flow so accumulated depreciation and gain or loss are booked.

## Projects — 17 doctypes

Path: `erpnext/projects`. Project → Task → Timesheet.

- `task` supports dependencies through `task_depends_on`. `project_template` seeds a standard
  task tree.
- `timesheet` bills time. It also drives timesheet-based salary slips in HRMS.
- `activity_type` and `activity_cost` set the billable rate per activity.

## CRM — 31 doctypes

Path: `erpnext/crm`. Lead → Opportunity → Quotation → Customer.

- `lead` and `opportunity` carry the pipeline. `opportunity_lost_reason` records why a deal died.
- `contract` and `contract_template` track post-sale obligations.
- `campaign` and `email_campaign` handle outreach. `appointment` is the booked-meeting doctype.
- This is ERPNext's built-in CRM, not the separate Frappe CRM app.

## Support — 13 doctypes

Path: `erpnext/support`. Issue → resolution, measured against a Service Level Agreement.

- `service_level_agreement` defines response and resolution times per priority, with
  `support_hours` and holiday pauses via `pause_sla_on_status`.
- `issue` holds the ticket. `warranty_claim` links a serial to a support case.
- SLA status is computed, so changing the agreement does not rewrite closed issues.

## Quality — 18 doctypes

Path: `erpnext/quality_management`. Quality Procedure → Quality Goal → Quality Review.

- `quality_procedure` documents the process. `quality_goal` sets a measurable target.
- `non_conformance` raises a defect. `quality_action` records the corrective action.
- `quality_feedback` captures customer feedback against a template.

## Where shared logic lives

- `erpnext/controllers` holds `accounts_controller.py`, `buying_controller.py`,
  `selling_controller.py` and `stock_controller.py`. Document flows call into these, so check
  here before patching a single doctype.
- `erpnext/setup` holds Company, Item Group, Territory, UOM and the other masters everything
  else depends on.
---
