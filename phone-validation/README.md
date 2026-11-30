Phone Validation & Fraud-Pattern Detection
> A form-intake workflow that normalizes, validates and fraud-checks phone numbers *before* an API lookup — routing bad numbers to a Telegram alert with the exact reason.
Platform: n8n · Stack: JavaScript (regex-heavy), AbstractAPI, Telegram, error-output routing
---
Problem
Lead and booking forms fill up with mistyped or fake phone numbers. Calling them wastes staff time and burns paid API/verification credits.
What it does
Normalizes the input — strips spaces, dashes and brackets; handles `00…`, `0…` and `+380…` formats; applies a default country code.
Validates format — E.164 (`+` and 8–15 digits) and, for Ukrainian numbers, a real mobile operator code.
Detects fakes with ~15 patterns: all-same digits, ascending/descending sequences, repeating blocks, palindromes, phone-keypad patterns, well-known fake numbers, and even the official UK/US TV-and-film reserved ranges.
Routes the result — a valid, real-looking number continues to the AbstractAPI phone-intelligence lookup; an invalid or fake one is sent to Telegram with the specific reason (e.g. "digits are a mirror pattern").
Why it's interesting
A genuinely thorough fraud heuristic layer, not just a format check.
Clean two-branch error design (valid → API, invalid → alert).
Proper E.164 / operator-code handling.
Setup note
The AbstractAPI key has been replaced with `YOUR_ABSTRACTAPI_KEY`. Add your own key via an n8n credential or environment variable — never commit it.

### Screenshots
![Workflow in n8n](workflow.png)
![Rejected-number alert in Telegram](telegram.png)
