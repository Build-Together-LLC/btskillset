---
name: frappe-integrations
description: >
  Decide how to integrate or host Frappe and ERPNext: payments (Razorpay, RazorpayX, Stripe,
  Paystack), messaging (Telegram, WhatsApp, email), banking, and hosting (Frappe Cloud,
  Docker, self-hosting). Trigger on "Razorpay", "Stripe", "payment gateway", "webhook from
  X", "Telegram or WhatsApp notification", "Frappe Cloud vs self host", "Docker deploy",
  "bank integration", or any third-party connection. For building the app itself use
  frappe-framework-development.
---

# Frappe Integrations

How to connect Frappe to external services and where to run it, from the Build with Hussain
integration and hosting videos, checked against the apps in this bench (payments,
india_banking, india_banking_connector, aubanking, frappe_whatsapp).

## Payments

- ERPNext owns the accounting entry. The gateway only moves money and reports status back.
  Never let a gateway callback create the ledger entry directly; update a Payment Entry or
  Payment Request that ERPNext already created.
- Razorpay and Stripe are card collections: customer pays, you reconcile against a Sales
  Invoice. RazorpayX is the opposite, an outgoing vendor payout, and belongs against a
  Payment Entry of type Pay.
- Verify the webhook signature before changing any document. Store the event id so a retried
  callback doesn't record the payment twice.
- Refunds go back through the same gateway and must produce a credit note or a reversed
  Payment Entry, not a manual journal.

## Messaging

- Telegram notifications can be done with a Webhook doctype posting to the Bot API, no app
  code needed, for simple alerts.
- WhatsApp in this bench is the frappe_whatsapp app. Use its notification doctype rather than
  calling the API yourself, so opt-in and template rules stay in one place.
- Email goes through Email Account. Workflows and notifications send nothing until a default
  outgoing account exists.

## Banking

- india_banking and india_banking_connector handle bank statement import and reconciliation
  against Payment Entries. aubanking (repo github.com/amansfrappe/aubanking, branch main) is
  the custom layer on top. Bank credentials live in the connector settings, never in code.

## Hosting

| Situation | Choice |
|---|---|
| Client site, no ops staff | Frappe Cloud. Custom apps deploy from a GitHub branch and a push redeploys. |
| Own servers, several sites | frappe_docker. One bench container set, sites mounted in. |
| CI and Kubernetes | The Docker images from frappe_docker, built in CI and deployed to the cluster. |

- A custom domain on Frappe Cloud is a site setting plus DNS. Nothing in the app changes.
- `bench scheduler` and the workers must run wherever you host, or scheduler_events and
  queued jobs silently never execute. On Frappe Cloud this is handled for you.

## Rules that apply to every integration

- Credentials go in a settings doctype or site config, not in the repository.
- Every inbound call gets authenticated and logged to its own doctype, so a failure can be
  replayed instead of rediscovered.
- Retry with a scheduler job pulling from that log, not inside the request.
---
