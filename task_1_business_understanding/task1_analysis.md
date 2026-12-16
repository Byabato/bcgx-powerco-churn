# Task 1-2: Business Understanding & Problem Framing

## Client & Hypothesis
- **Client:** PowerCo (major gas/electricity utility, SME customers)
- **Problem:** Rising churn as customers switch to competing providers
- **Hypothesis to test:** Price sensitivity is the primary driver of churn

## Deliverable Email
See `task1_email.md`

## Evidence Appendix (External Research)
- **Ofgem 2024 choice experiment:** 58% switch for £50/yr; deals below £100 savings disproportionately less appealing; service ratings below 3.5 stars reduce attractiveness; exit fees steepest drop between £0–£50
- **Ofgem SME qualitative:** Price main switching reason, but "little differentiation between suppliers besides price"; contract-end and broker use are triggers; long-tenure customers often misunderstand rollover rules
- **Telecom Plus 2026:** Single-service churn rising; multi-service churn improving (1.7x longer tenure)

## Feature Engineering Implications (for Task 4)
`savings_gbp`, `price_increase_pct`, `service_rating`, `exit_fee_gbp`, `contract_months_remaining`, `tenure_years`, `multi_service_flag`