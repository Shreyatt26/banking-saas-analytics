| Metric | Dataset | Definition | Grain and filters | Watch out for |
| --- | --- | --- | --- | --- |
| Attrition rate | Bank churn | Customers with Exited = 1 / all customers | One row per customer; no filters | A snapshot, not an annual rate; do not call it "annual attrition" |
| Balance-weighted attrition | Bank churn | Sum of balance of exited customers / sum of balance of all customers | Per customer | Many customers have zero balance; compare with the headcount rate |
| Products per customer | Bank churn | Average of NumOfProducts | Per customer | Customers with 3–4 products are few, so check segment sizes |
| Active-member rate | Bank churn | Customers with IsActiveMember = 1 / all customers | Per customer | Definition of "active" is not documented in the data |
| Payment-difficulty rate | Home Credit | Applications with TARGET = 1 / all applications | One row per loan application | Not a bank default rate: it is Home Credit's flag for payment difficulty |
| Risk lift | Home Credit | Segment payment-difficulty rate / overall rate | Per segment | Needs a minimum segment size (for example 500 applications) |
| Credit-to-income ratio | Home Credit | AMT_CREDIT / AMT_INCOME_TOTAL, banded (for example <2, 2–4, 4–6, 6+) | Per application | Drop zero or null income before dividing |
| Risk concentration | Home Credit | Share of all TARGET = 1 cases coming from the top 3 segments of a dimension | Per dimension | Large segments dominate; read it with lift |
| Churn rate | IBM Telco | Customers with Churn = Yes / all customers | One row per customer | A snapshot of who left in the last period, not a lifetime rate |
| Monthly revenue at risk | IBM Telco | Sum of MonthlyCharges for churned customers | Per customer | Name it "monthly revenue lost to churn", not MRR churn |
| Revenue churn rate | IBM Telco | Churned MonthlyCharges / total MonthlyCharges | Per customer | Differs from the customer churn rate when high-paying customers leave more or less often |
| Churn by tenure band | IBM Telco | Churn rate within tenure bands (0–6, 7–12, 13–24, 25–48, 49+ months) | Per customer | An approximation of a retention curve, not true survival analysis |