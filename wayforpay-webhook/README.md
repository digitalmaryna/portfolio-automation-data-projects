WayForPay Payment Webhook (HMAC-verified)
> A secure payment-callback webhook that verifies WayForPay notifications with HMAC-MD5, logs each transaction to Google Sheets, and returns the signed acknowledgement WayForPay requires.
Platform: n8n · Stack: JavaScript (hand-rolled HMAC-MD5), Google Sheets, webhooks
---
Problem
Payment callbacks must be cryptographically verified — otherwise anyone can spoof a "payment approved" event. They must also be acknowledged with a correctly signed response, or WayForPay keeps re-sending the webhook for days.
What it does
Receives the payment webhook.
Verifies the signature — recomputes HMAC-MD5 over WayForPay's exact field order and compares it to the signature sent, trying the amount in several valid formats. Also repairs n8n's form-encoded-JSON quirk so the payload parses reliably.
Logs approved + verified transactions to Google Sheets (status, amount, card/bank metadata, etc.).
Replies correctly — builds and returns the signed `accept` response (`orderReference;status;time`) so WayForPay stops retrying.
Why it's interesting
Security-first: real signature verification, not blind trust of the payload.
A self-contained HMAC-MD5 implementation in JavaScript (works even where the `crypto` module is restricted).
Handles a real-world webhook-encoding edge case.
Setup note
The merchant secret has been replaced with `YOUR_WAYFORPAY_SECRET_KEY`. Add your own secret via an n8n credential or environment variable — never commit a payment secret to a repo.

### Screenshots
![Workflow in n8n](workflow.png)
![Transactions logged in Google Sheets](sheet.png)
