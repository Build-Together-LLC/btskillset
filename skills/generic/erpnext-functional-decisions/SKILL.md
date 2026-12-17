---
name: erpnext-functional-decisions
description: >
  Judge and decide ERPNext functional design questions the way the "Let's Learn ERPNext!"
  series (Hussain + Dharmesh, guest lectures by Umair Sayed, Dipen Gala, Rohit Waghchaure,
  Smit Vora) teaches them: company setup, chart of accounts, buying, selling, pricing, stock,
  serial/batch, manufacturing, subcontracting, GST/India Compliance and fixed assets.
  Trigger on "how should we set up X in ERPNext", "which doctype/flow for this", "buying vs
  selling vs stock decision", "BOM / work order / subcontract", "valuation / warehouse /
  batch", "GST e-invoice", "fixed asset", or any ERPNext process-design choice. For HR and
  payroll use frappe-hr-decisions; for Vue/FrappeUI/Builder use frappe-frontend-decisions.
---

# ERPNext Functional Decisions

Decide ERPNext process design from the rules taught in the "Let's Learn ERPNext!" series
(22 episodes, ~34 h). State the decision, the doctype path, and the one thing that breaks if
the wrong option is chosen. Never invent a flow the series doesn't cover; say so instead.

Source: https://www.youtube.com/playlist?list=PLQGFK8RiEPSKjsII3xNjZ6DD_UZu0d-rb
Captions were auto-generated; 5 episodes had no caption available (marked below).

## How to answer

1. Name the standard doctype chain first. Customisation is the last resort, not the first.
2. Give the exact sequence of documents and which one creates stock/accounting entries.
3. Flag the setting that silently changes behaviour (valuation method, perpetual inventory,
   maintain stock, update stock, backflush).
4. Where India GST is involved, route through the India Compliance app, not core ERPNext.

## Setup (Ep 1, 4, 5)

- Company master drives everything downstream: default currency, chart of accounts template,
  perpetual inventory on/off, default warehouses.
- Import order matters: Users, then Employees, then masters. A link field import fails if the
  target record doesn't exist yet.
- Roles before data: set User Permissions and role profiles before users start transacting,
  because stock and accounts entries can't be re-permissioned after the fact.

## Accounting (Ep 3 Umair Sayed, Ep 12 Dipen Gala)

- Every entry is debit = credit. A document that "doesn't balance" means a missing account
  mapping (item default, tax template, or mode of payment), not a bug.
- Chart of Accounts: keep it shallow. Group accounts roll up; post only to ledger accounts.
  Don't create one ledger per party — parties are subledgers of Debtors/Creditors.
- Sales Invoice posts Dr Debtors, Cr Income + Tax. Purchase Invoice posts Dr Expense + Tax,
  Cr Creditors. Payment Entry clears the party ledger.
- Advance payments sit on the party account and are allocated later on the invoice.
- Use Journal Entry only for what has no document: depreciation, provisions, year-end
  adjustments, inter-company. Never for a sale or purchase.
- Period closing: Profit and Loss transfers to the closing account via Period Closing Voucher.
  A submitted PCV locks the period — stock reposts before that date will fail until it's
  cancelled.
- Multi-currency: exchange rate is captured per transaction; gain/loss hits the exchange
  account at payment time, not at invoice time.

## Buying (Ep 8, 9)

Material Request → Request for Quotation → Supplier Quotation → Purchase Order →
Purchase Receipt (stock in) → Purchase Invoice (creditor) → Payment Entry.

- Material Request is internal demand, not a commitment. The PO is the commitment.
- Purchase Receipt creates the stock ledger entry; the invoice creates the accounting entry.
  Splitting them is correct when goods and the bill arrive separately.
- Landed cost (freight, duty) is apportioned onto item valuation with a Landed Cost Voucher
  against the Purchase Receipt — never by editing the item rate after receipt.

## Selling (Ep 10, 11, 14)

Quotation → Sales Order → (Pick List) → Delivery Note (stock out) → Sales Invoice →
Payment Entry.

- A Product Bundle sells one item that explodes into components at delivery. It is not a BOM
  and does not create a Work Order.
- Stock reservation holds qty against a Sales Order so later orders can't take it. Reserve
  only when supply is tight; reservations block other pick lists.
- Drop shipping: PO raised against the SO ships from supplier to customer; no stock entry.

## Pricing (Ep 7)

- Item Price rows are per price list, per UOM, with validity dates. A missing validity date
  makes the price apply forever.
- Pricing Rules layer discounts/margins on top by priority and conditions (qty, customer
  group, item group). When two rules match, priority wins — check it before adding another.

## Stock (Ep 14, Ep 8 Rohit Waghchaure)

- Valuation method is per item: FIFO or Moving Average, chosen on the Item and effectively
  fixed once stock exists. It decides stock value, not just reporting.
- Every stock document writes a Stock Ledger Entry with qty, valuation rate and
  qty-after-transaction. Reports read the ledger, not the Bin.
- Warehouse is part of the stock identity: same item in two warehouses is two balances.
- Stock Reconciliation sets an absolute qty/value at a date — use it for opening balances and
  physical counts only, never to "fix" a wrong document. Fix the document.
- Serial and Batch: a serial is one unique unit; a batch is a lot with its own qty and expiry.
  Serial & Batch Bundle (v15+) records exactly which serials/batches moved in a single
  document line. Once an item is serialised, every movement must name the serial.
- Traceability questions ("which serials went into this finished serial") need the bundle
  links; there is no single stock report that answers it directly.

## Manufacturing (Ep 18–20)

BOM → Production Plan → Work Order → Stock Entry (material transfer, then manufacture).

- BOM holds qty per unit of finished good, operations, and the workstation each operation runs
  on. Cost comes from raw material valuation plus operation time x workstation hour rate.
- Work Order states: material must be transferred to WIP before manufacture. The manufacture
  Stock Entry consumes components and produces the finished item in one entry.
- Make to stock: plan from forecasts/reorder, produce to warehouse. Make to order: Work Order
  tied to the Sales Order, produced qty reserved for it. Engineer to order: BOM/design varies
  per order rather than a fixed BOM.
- Job Card tracks per-operation time and completion; skip it only when there are no operations.
- Subcontracting: send raw material to the supplier (stock moves to the supplier warehouse),
  receive the finished item back. The supplier never owns your stock.

## GST / India Compliance (Ep 15 Smit Vora)

- Use the India Compliance app. GSTIN, HSN/SAC on items, and tax templates per transaction
  type are the master data it depends on.
- CGST+SGST for intra-state, IGST for inter-state — determined by place of supply vs company
  GSTIN, so the address and GSTIN must be right before the first invoice.
- e-Way bill and e-Invoice are generated from the submitted invoice through the app; they fail
  when HSN, tax rate or party GSTIN is missing. Fix the master, don't bypass.

## Fixed Assets (Ep 22 Dipen Gala)

- An asset is a purchase routed to an Asset Category, not to an expense account. The category
  sets the depreciation method, frequency and the depreciation account.
- Buying an asset: Purchase Receipt/Invoice with the asset item creates the Asset record.
  Depreciation posts automatically on schedule via Journal Entry.
- Disposal/sale uses the asset's disposal flow so accumulated depreciation and gain/loss are
  booked. Manual journals here will double-count.

## Episodes without captions (don't claim their detail)

Ep 2 (masters deep dive), Ep 8 (serial & batch — covered above only at feature level),
Ep 13 (product bundle, stock reservation), Ep 17 (manufacturing 1), Ep 21 (manufacturing 5).
For these, say the recommendation is general ERPNext practice, not something the series stated.
---
