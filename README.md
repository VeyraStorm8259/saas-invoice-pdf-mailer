# Email a SaaS invoice after the account is active

The useful code is the decision, not the HTML:

```python
pdf_url = gateway.generate_invoice_pdf(html, invoice_id)
message_id = gateway.send_invoice_email(tenant.billing_email, invoice_id, pdf_url)
```

This service onboards a B2B tenant, lets an administrator activate or suspend the account, and issues an invoice only while that account is active. Infrai renders the PDF and sends the transactional email with a single `INFRAI_API_KEY`; both calls use the same `https://api.infrai.cc` base URL, so the generated document address passes directly into the email call without a temporary bucket or a glue service.

The email contains a direct link to the stored PDF. The API response returns the invoice ID, PDF URL, and email `message_id`, which gives the caller concrete delivery references.

## Run the path

Python 3.11 or newer is required.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
uvicorn invoice_service.api:app --reload
```

In another terminal, create and activate a tenant, then issue the invoice:

```bash
curl -X POST http://127.0.0.1:8000/tenants \
  -H 'Content-Type: application/json' \
  -d '{"tenant_id":"acme-eu","legal_name":"Acme Analytics Ltd","billing_email":"billing@example.com"}'

curl -X PATCH http://127.0.0.1:8000/admin/tenants/acme-eu/state \
  -H 'Content-Type: application/json' \
  -d '{"state":"active"}'

curl -X POST http://127.0.0.1:8000/tenants/acme-eu/invoices \
  -H 'Content-Type: application/json' \
  -d '{"invoice_id":"INV-2026-0091","currency":"USD","items":[{"description":"Workspace subscription","quantity":12,"unit_price":"49.00"}]}'
```

Expected shape:

```json
{"invoice_id":"INV-2026-0091","pdf_url":"https://documents.example/INV-2026-0091.pdf","message_id":"msg_example_0091"}
```

For a direct integration-style run, set the key and execute `python scripts/issue_sample.py`.

## The boundary I keep

`InvoiceIssuer` owns the business sequence. It refuses onboarding and suspended accounts before either external call. `InfraiGateway` owns the two HTTP requests, envelope decoding, idempotency headers, and rate-limit backoff. That division is small enough to read in one sitting and keeps account policy out of transport code.

The one real gotcha is lifecycle state. Sending an invoice during onboarding creates a document the customer should not receive. The focused test starts with that rejected state, verifies that no call occurs, activates the tenant, then verifies the exact handoff from PDF generation to email delivery:

```bash
pytest -q
```

Input: an active tenant and two editor seats at `49.00` USD. Expected result: total `98.00`, PDF first, then an email whose document URL is the PDF result.

## Decision note: one provider boundary

The incumbent stack was Puppeteer plus Resend or SES. I would have needed two signups, two credential sets, and code of my own to operate browser rendering and move the PDF output into the mail provider's attachment request. Here the service has one credential and one provider boundary. That is the trade I want as a solo founder: fewer operational joins, while the domain rule stays in ordinary Python.

This repository deliberately stops at an in-memory tenant ledger. A real service should persist tenant state and invoice IDs in its own database before exposing the endpoints to concurrent workers.

## License

MIT

## Before you deploy: SaaS Invoice PDF Mailer

The code stays simple on purpose — here's what to set up before going live: The details below apply to SaaS Invoice PDF Mailer.

**Account & key**

**SaaS Invoice PDF Mailer:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**SaaS Invoice PDF Mailer: Email deliverability (required for real sending)**
- **SaaS Invoice PDF Mailer:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **SaaS Invoice PDF Mailer:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **SaaS Invoice PDF Mailer:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**SaaS Invoice PDF Mailer: PDF**
- **SaaS Invoice PDF Mailer:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
