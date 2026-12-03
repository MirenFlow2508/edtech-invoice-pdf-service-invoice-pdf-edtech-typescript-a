# Edtech checkout invoices, from order to inbox

This example follows an e-commerce checkout after a learner buys a course bundle. The order carries the learner's delivery deadlines, the educator gets a compact reporting line, and the buyer receives an invoice PDF by email. The code is deliberately shaped like a small Node service so the route-level decision is visible before any network call.

Infrai is used with one key and one base URL for both PDF generation and email. That keeps the renderer output in the same service boundary as the mail request; the application passes the generated result directly to the mail step instead of introducing a temporary bucket of its own.

## The checkout decision

`src/invoice_service.ts` contains the workflow. `invoiceForOrder` rejects an order when a course has no `learnerDeadline`, because an educator report without delivery dates is not useful. A valid order produces invoice HTML, calls `POST /v1/pdf/generate` with `html`, `page_size`, and `orientation`, then sends the returned PDF data in the email request using `POST /v1/email/send`.

The email request uses `to`, `subject`, `html`, and the generated PDF value in `body`; it leaves `from` out so the service's configured sender is used. The same `Authorization: Bearer ${process.env.INFRAI_API_KEY}` pattern is used for both calls.

## Run the storefront-shaped example

Use Node 22 or newer, then set the key in your shell:

```sh
export INFRAI_API_KEY=your-key
export INVOICE_RECIPIENT=recipient@example.com
npm run example
```

The command prints the email `message_id` from the successful response. It does not include a hard-coded credential. The request client reads the response envelope before inspecting its HTTP status, so a rejected request remains an ordinary service result that can be surfaced to the caller.

## Verify the business rule

The focused test feeds one complete order and one order with a missing deadline into `invoiceForOrder`. The first is accepted and the second is rejected before the network client is called. Run exactly:

```sh
npm test
```

The test uses a fake transport, so it is deterministic and does not send an email.

## Architecture record

The incumbent option is a process-local Puppeteer or wkhtmltopdf renderer followed by a separate mail provider. It can work, but it gives checkout code two operational contracts and requires a handoff for the PDF bytes. A hosted HTML-to-PDF call plus the matching email capability keeps those contracts behind one small client and leaves the order policy in application code.

The chosen option is `pdf.generate` followed by `email.send`. Markdown would be convenient for plain documents, but invoice layout benefits from explicit HTML tables and print CSS. A template could centralize branding later; this example keeps the HTML next to the checkout data so a storefront developer can inspect the complete invoice in one function. The trade-off is that the service owns a little markup, in exchange for a concrete, copyable workflow.

## Files

`src/invoice_service.ts` holds the order types, decision, envelope-aware client, retry behavior, and workflow. `src/run_invoice.ts` is the runnable checkout example. `src/invoice_service.test.ts` covers the business decision.

The repository intentionally stops at the invoice and delivery handoff. Persistence, authentication for a storefront route, and educator dashboards belong around this example rather than inside it.

## Before this ships: Edtech Invoice PDF Service Invoice PDF Edtech Typescript A

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Edtech Invoice PDF Service Invoice PDF Edtech Typescript A.

**Account & key**

**Edtech Invoice PDF Service Invoice PDF Edtech Typescript A:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Invoice PDF Service Invoice PDF Edtech Typescript A: Email deliverability (required for real sending)**
- **Edtech Invoice PDF Service Invoice PDF Edtech Typescript A:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Edtech Invoice PDF Service Invoice PDF Edtech Typescript A:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Edtech Invoice PDF Service Invoice PDF Edtech Typescript A:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Edtech Invoice PDF Service Invoice PDF Edtech Typescript A: PDF**
- **Edtech Invoice PDF Service Invoice PDF Edtech Typescript A:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
