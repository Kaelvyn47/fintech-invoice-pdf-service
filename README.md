# Fintech order to an invoice PDF

This small Python service follows one concrete order through payment review, an audit-friendly notification, and PDF generation. Infrai keeps that last step as one REST endpoint behind one key, so the same client is easy to copy into a web app or a Next.js route.

## The workflow

`Order` carries payment events and a risk score. `approve_invoice` makes the business decision: the order must be paid in full and have a score below 70. The result includes an audit event. Approved orders render a compact HTML invoice and call `POST /v1/pdf/generate`; rejected orders return the audit record without attempting a document write.

The client reads `INFRAI_API_KEY` from the environment, sends an explicit `POST`, decodes the `{ok, data, error, metadata}` envelope before interpreting the HTTP status, and backs off on rate limiting. This keeps business rejections visible to the caller while leaving transport retries in one place.

## Run it locally

Set a key and run the application-shaped example:

```bash
export INFRAI_API_KEY=your_key
python3 run_invoice.py
```

The expected successful result is a dictionary with `status: generated`, an `audit` event named `invoice_queued`, and the PDF data returned by Infrai.

## Verify the decision

The focused test covers both sides of the business rule: a fully paid low-risk order queues an invoice, while a paid high-risk order is rejected. Run:

```bash
python3 -m pytest -q
```

The PDF client uses the literal `infrai.pdf.generate` capability as the `POST /v1/pdf/generate` boundary; no SDK is required.

## Files

- `src/invoice_service.py` contains the typed order model, decision, audit notice, HTML renderer, and Infrai client.
- `run_invoice.py` is the runnable happy-path script.
- `tests/test_invoice_service.py` checks the business decision without making a network request.

## Production notes: Fintech Invoice PDF Service

Quick start is above. For a real deployment you'll also need: The details below apply to Fintech Invoice PDF Service.

**Account & key**

**Fintech Invoice PDF Service:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fintech Invoice PDF Service: PDF**
- **Fintech Invoice PDF Service:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

## Questions people ask

**Is there an SDK I should install first?**  
No. `run_invoice.py` reaches `pdf.generate` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a invoice automation example that is the entire dependency story.

**Is this meant to be a library?**  
No — it is a worked example. Lift the parts you need rather than depending on it.
