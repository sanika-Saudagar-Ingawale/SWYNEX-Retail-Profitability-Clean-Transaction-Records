# Swynex NE - Retail Profitability – Task 1: Clean Transaction Records

## Scope and source
- Project is a simulated/fictitious retail practice case.
- Sole transaction input: `retail-sales-raw.csv` supplied with the task (525 rows, 8 fields).
- Data dictionary supplied as `data-dictionary.xlsx`; its field definitions were used.
- No external, real-client, personal, or production data was used.

## Reproducible workflow
1. Read the raw CSV without modifying it.
2. Remove exact duplicate rows across all eight source fields, keeping the first occurrence.
3. Parse `date` strictly as `YYYY-MM-DD`; invalid dates are quarantined.
4. Trim `category` whitespace and standardize category capitalization.
5. Quarantine missing `unit_price`; do not guess or impute prices.
6. Apply documented checks: `unit_price` must be non-negative; `quantity` must be positive; `unit_cost` must be present and non-negative; `returned` must be 0 or 1.
7. Keep valid rows in `retail-sales-clean.csv`. Keep removed duplicates and quarantined rows in separate audit files.
8. Add `line_revenue`: `quantity × unit_price` for non-returned records; set it to 0 for returned records.

## Assumptions and decisions
- The learning guide instructs exact duplicate removal, keeping the first copy. Rows sharing an order ID are not removed merely because IDs or amounts match; only identical full records are removed.
- `order_id` is an identifier and is preserved as text.
- The date format is treated as strict ISO `YYYY-MM-DD`, based on the dictionary example.
- Missing prices are not imputed because no approved source for replacement prices was supplied.
- A returned transaction remains in the clean dataset for traceability, but its `line_revenue` is zero. This is a reporting convention for this task, not a refund/accounting model.
- Category cleanup changes only surrounding whitespace and letter case.
- Negative price, non-positive quantity, missing/negative cost, and invalid return flag are additional defensive validation constraints. They do not remove any rows from this supplied dataset unless present.
- `line_revenue` is added as a derived field; no profit field is calculated because the guide specifically requests quantity × unit_price and does not define treatment of returns, discounts, tax, shipping, or other costs.

## Results
- Original rows: 525
- Exact duplicate rows removed (first copy retained): 25
- Unique rows after deduplication: 500
- Unique rows quarantined for one or more validation issues: 17
- Accepted clean rows: 483
- Reconciliation: 500 = 483 accepted + 17 quarantined.
- Quarantine reasons: {'invalid_date': 10, 'missing_unit_price': 8, 'negative_unit_price': 0, 'quantity_not_positive': 0, 'missing_or_negative_unit_cost': 0, 'returned_not_0_or_1': 0}

## Validation
See `validation-evidence.csv` and `validation-template-completed.csv` for the three required cases:
- Normal supplied input
- Empty input
- Synthetic negative-price constraint violation

The synthetic validation record is used only in the test and is not included in the clean output.

## Files
- `retail-sales-clean.csv` – accepted cleaned transactions.
- `quality-log.csv` – counts and decisions.
- `quarantined-records.csv` – unique records excluded from clean output with reasons.
- `exact-duplicates-removed.csv` – exact duplicate copies removed; first occurrence retained.
- `validation-evidence.csv` – expected/observed test evidence.
- `validation-template-completed.csv` – supplied template completed.
- `clean_transactions.py` – reproducible cleaning and validation script.

## Limitations
- This is a simulated dataset, not evidence of real retail performance.
- No missing values were inferred or imputed.
- Quarantined rows require source-owner review before any recovery.
- Revenue is not the same as profit. A profitability measure would need agreed return/refund, discount, tax, freight, and cost rules.
