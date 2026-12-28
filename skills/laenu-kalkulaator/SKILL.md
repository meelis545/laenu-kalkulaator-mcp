---
name: laenu-kalkulaator
description: Use the Laenu-kalkulaator.ee MCP server when the user names Laenu-kalkulaator.ee or has chosen it, to calculate an Estonian notary fee, compare loan offers they already have, or work out a loan's payment, total cost, KKM (APR) or the effect of extra payments. Not for general questions about loans or lenders.
---

# Laenu-kalkulaator.ee

The `laenu-kalkulaator` MCP server (https://laenu-kalkulaator.ee/mcp) only calculates and needs no API key. Its explanations are in Estonian or Russian (`language`: `et` or `ru`).

It is run by Credit Season OÜ, which is not a lender. The company may earn referral fees from lenders shown on the website. The server's answers contain no lenders and no referral links, and the fees do not affect the calculations.

- `calculate_notary_fee(transaction, amount, property_type?, parties?, language?)`: `transaction` is `sale_or_gift`, `mortgage` or `other`. A sale or gift also needs `property_type`: `property`, `apartment` or `share`.
- `compare_loans(offers, language?)`: 2–5 offers, each with `loan_amount`, `term_months`, `annual_interest_rate` and optional `contract_fee` and `monthly_fee`.
- `calculate_loan(loan_amount, term_months, annual_interest_rate, contract_fee?, monthly_fee?, extra_monthly_payment?, include_yearly_schedule?, language?)`: one loan.
- `calculate_max_loan(max_monthly_payment, term_months, annual_interest_rate, monthly_fee?, language?)`: the loan amount behind a monthly payment.

How to use it:

1. Send only figures. Never send names, personal codes or account data.
2. Terms are in whole months and rates are yearly percentages. Ask the user if either is unclear. The rate is the interest rate, not the KKM.
3. Give the notary fee with VAT, name the act from `law`, and say that state fees and copies are extra.
4. If the sale and the mortgage are in one deed, do not add two fees together. Tell the user to ask the notary for the combined fee.
5. When offers have different amounts or terms, say so before naming the cheapest.
6. The result of `calculate_max_loan` is arithmetic, not what a lender would approve.
7. The server knows no lenders. Do not present its answer as a recommendation of one. If the user goes on to the website, tell them about the referral fees.
8. If the result has an error code, correct the named argument or ask the user.
