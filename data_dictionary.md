# Data Dictionary — Credit Card Customer Churn

Grain: one row = one customer (`customer_id`).

## Raw columns (from source dataset)

| Column | Type | Description |
|---|---|---|
| customer_id | text | Unique customer identifier (primary key) |
| age | integer | Customer age in years |
| gender | text | Customer gender |
| marital_status | text | Marital status |
| education_level | text | Highest education level |
| employment_status | text | Employment status |
| income | decimal | Annual income |
| city | text | Customer's city |
| card_type | text | Type of credit card held |
| credit_limit | decimal | Credit limit on the card |
| credit_score | integer | Credit score (FICO-style, 300-850) |
| account_age_months | integer | How long the account has been open, in months |
| annual_fee | decimal | Annual card fee charged |
| interest_rate | decimal | Interest rate applied to the card |
| avg_transaction_amount | decimal | Average transaction amount |
| app_logins_monthly | integer | Number of mobile/app logins per month |
| cash_withdrawals | integer | Count of cash withdrawal transactions |
| international_transactions | integer | Count of international transactions |
| late_payment_amount | decimal | Total amount paid late |
| payment_delay_count | integer | Number of delayed payments |
| utilization_ratio | decimal | Credit utilization ratio (balance / limit), 0-1 |
| customer_service_calls | integer | Number of customer service calls made |
| complaints_count | integer | Number of complaints filed |
| support_satisfaction | decimal | Customer satisfaction score with support |
| engagement_score | decimal | Overall engagement score |
| financial_stress_score | decimal | Indicator of financial stress |
| customer_value_score | decimal | Overall value score assigned to the customer |
| has_loan | boolean | Whether the customer holds a loan |
| has_savings_account | boolean | Whether the customer holds a savings account |
| offers_received | integer | Number of promotional offers received |
| offers_redeemed | integer | Number of promotional offers redeemed |
| churn_probability | decimal | Pre-computed churn probability score (0-1) |
| churn_risk_score | decimal | Pre-computed churn risk score (0-100) |
| churned | integer (0/1) | Target outcome — 1 = churned, 0 = retained |

*(Note: confirm this list against your actual CSV headers — some source columns may differ slightly by name; update this table to match exactly before publishing.)*

## Engineered columns (added during cleaning/feature engineering)

| Column | Type | Description | Derived from |
|---|---|---|---|
| churn_status | text | Readable label: "Retained" / "Churned" | `churned` |
| tenure_band | category | Account age grouped into bands (0-1 yr, 1-2 yrs, 2-4 yrs, 4-8 yrs, 8+ yrs) | `account_age_months` |
| age_band | category | Age grouped into bands (18-31, 32-45, 46-59, 60-72, 73-85) | `age` |
| income_band | category | Income grouped into bands (<40K, 40-70K, 70-110K, 110K+) | `income` |
| utilization_tier | category | Utilization risk tier: Low (<30%), Moderate (30-70%), High (>70%) | `utilization_ratio` |
| risk_tier | category | Churn risk tier: Low, Medium, High | `churn_risk_score` |
| offer_redemption_rate | decimal | Share of received offers redeemed (offers_redeemed / offers_received) | `offers_redeemed`, `offers_received` |

## Known data quality notes

- No nulls, no duplicate rows, no duplicate `customer_id` values found in the source data.
- No business-rule violations found: `offers_redeemed` never exceeds `offers_received`; `utilization_ratio` never exceeds 1; age and credit_score fall within plausible bounds.
- `churn_probability` and `churn_risk_score` correlate strongly (~0.55) with actual `churned` outcome — useful for descriptive/dashboard purposes, but should be treated as **leakage** (not safe as model features) if this dataset is ever used for predictive modeling, since they appear derived from the same outcome being predicted.
