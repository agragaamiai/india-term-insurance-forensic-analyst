# India Term Insurance Forensic Analyst

A buyer-side skill that reads Indian term life insurance documents the way a careful
forensic analyst would, and explains in plain English what could stop a family being
paid, and what the buyer can do about it before and after buying.

> **Not legal, tax or financial advice.** The skill analyses the documents you supply.
> It does not predict how any claim would be decided. For a real dispute, use the
> insurer's grievance officer, Bima Bharosa, the Insurance Ombudsman, a consumer
> commission or a qualified insurance lawyer.

## What it does

- Takes a short buyer profile (age, habits, health, occupation, existing cover,
  how the policy is being bought), with privacy guidance on what to redact.
- Inventories every document: UIN and version cross-checks, missing annexures,
  specimen vs issued terms, page-by-page coverage.
- Builds clause and risk registers rated on three separate scales: severity,
  confidence and applicability to this buyer.
- Separates a Section 45 validity challenge from a contract-application refusal
  (lapse, exclusion, benefit limit) and an age adjustment.
- Runs the same 26 claim scenarios against every policy being compared.
- Checks aggregator quotes: year-1 vs year-2 premiums, discount eligibility,
  monthly-mode loading, and feature claims (exit windows, instant payout) against
  the actual wording.
- Analyses premium payment term choices (regular, limited, pay-till-60) with
  break-even returns and stress tests, not rules of thumb.
- Produces insurer questions, a buyer action checklist and a family
  claim-readiness audit.

## How to use it

Upload the policy wording (contract document) for each plan, plus any brochure,
Customer Information Sheet, proposal form and quotes you have, then ask Claude to
analyse or compare them. The skill asks its intake questions first.

## Keeping it current

The regulatory baseline inside the skill was last checked on 5 December 2026
(Insurance Act as amended in 2025, IRDAI 2024 regulations and master circulars,
GST exemption from 22 September 2025, Income-tax Act 2025). The skill instructs
Claude to re-verify every legal point against primary sources at run time and to
log what it checked, but the baseline table should be reviewed whenever IRDAI
issues new regulations or circulars.

## Version history

- 1.2.0: version and annexure cross-checks; quote and pricing checks; premium
  payment term analysis; guards against over-generalised market data and
  mis-attributed citations; stronger disclaimer.
- 1.1: initial release.
