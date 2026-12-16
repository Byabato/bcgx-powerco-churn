**Subject:** PowerCo Churn - Data Requirements & Approach

Hi Estelle,

To test the hypothesis that PowerCo's churn is driven by price sensitivity, we need to model customer churn probability and isolate the effect of price on churn rates.

**Data needed from PowerCo:**
- Customer data: industry, SME size, location, historical electricity/gas consumption, date joined, contract type and end date
- Churn data: churn flag and churn date
- Historical pricing data: prices charged per customer for electricity and gas at granular time intervals
- Service/contract context (if available): exit fees, complaint history, renewal reminders, broker/PCW usage

**Work plan (5-step process):**
1. Define price sensitivity (e.g., unit rate change vs. benchmark, or absolute £ savings from switching)
2. Prepare data and engineer features (price change %, contract months remaining, tenure, consumption trend)
3. Test hypothesis via binary classification (Logistic Regression / Random Forest)
4. Select best model on accuracy metrics + explainability (feature importance)
5. Extrapolate the extent to which price sensitivity influences churn; flag secondary drivers

Best regards,
Kelvin Byabato