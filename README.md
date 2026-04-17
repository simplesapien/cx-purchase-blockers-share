# NiaHealth — Purchase-Blocker Report

Auto-generated report of **why prospects did not purchase** during recent
Intercom conversations, produced by `purchase_blockers.py` in
[`intercom-summary`](https://github.com/simplesapien/intercom-summary).

- Last 30 days of inbound Intercom conversations assigned to the CX admin
- Each conversation is classified by Claude Haiku: `likely_purchased`
  (yes / no / unclear) plus a single **blocker category** when the prospect
  did not buy in-thread
- All output is PII-scrubbed (emails, phones, addresses, postal codes, names
  replaced with `[NAME]` / `[PHI]` by the LLM)

## View

- Rendered report: <https://simplesapien.github.io/cx-purchase-blockers-share/>
- Plain text: [`purchase_blockers.txt`](./purchase_blockers.txt)

## Blocker categories

| ID | What it means |
|---|---|
| `price_cost` | Cost too high, asking for a discount, comparing pricing |
| `insurance_coverage` | Waiting to confirm HSA / benefits coverage before buying |
| `location_availability` | Not available in their province / city / local clinic |
| `scope_of_testing` | Missing biomarkers, specific tests not offered |
| `plan_confusion` | Doesn't understand which plan fits, wants guidance |
| `comparison_shopping` | Comparing to Viome, Function, GP, etc. |
| `timing_life_event` | Pregnancy, postpartum, travel, treatment schedule |
| `technical_issue` | Broken access code, waitlist loop, sign-up glitches |
| `eligibility_fit` | Age, condition, specialty-fit concerns |
| `needs_more_info` | General info-gathering, not enough context |
| `no_response` | Customer went silent after agent reply |
| `other` | Doesn't fit the above |
