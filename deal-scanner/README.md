Used-Laptop Deal Scanner & Profit Analyzer
> A scheduled n8n pipeline that scans classified listings, builds a price model for each laptop model, uses an LLM to calibrate resale parameters, and pushes only *profitable, low-risk* resale deals to Telegram.
Platform: n8n · Stack: Apify (web scraping), OpenAI (structured output), JavaScript, Telegram, scheduled daily
---
Problem
Resellers scan dozens of marketplace listings every day to spot underpriced laptops. It's slow, inconsistent, and it's easy to lose money on a scam listing (spare parts, iCloud-locked, hidden defects) or on a "too good to be true" price.
What it does
Builds a price model. Reads a database of recent listings and computes, per model, the median, 25th and 75th percentiles, and price spread.
Lets AI calibrate — safely. An LLM proposes resale parameters (resale price, quick-sale discount, minimum margin, "too-cheap" threshold). Every value is clamped to a safe range, so a wrong AI answer can never break the economics. Falls back to defaults if the AI is unavailable.
Scrapes fresh listings (via Apify), filters to the right model with a word-boundary matcher, drops stop-words (spare parts, iCloud-locked, cases, "for repair"…), and converts USD→UAH.
Scores each lot: profit, margin and ROI. Suspiciously cheap listings are skipped; only lots above the profit and margin thresholds survive.
Delivers the shortlist — sorts by profit and sends the top deals to Telegram. Includes a demo-data fallback so the flow is testable without the scraper.
Why it's interesting
AI with guardrails — the model advises, but hard limits protect the result.
Statistical pricing (percentiles, spread) rather than naive averages.
Scam/defect filters baked in.
Graceful degradation (demo fallback, error outputs).
Result
Turns ~1 hour/day of manual listing-scanning into an automated daily shortlist of vetted, profitable deals.
### Screenshots
![Price-base workflow](workflow-1-price-base.png)
![Scanner workflow](workflow-2-scanner.png)
![Top deals in Telegram](telegram.png)
