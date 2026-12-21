# Data dictionary

| Column | Definition |
|---|---|
| Customer_ID | Unique, fictitious customer identifier |
| Age | Age in years (18–75) |
| Gender | Simulated self-described category |
| Region | Broad Indian region |
| Annual_Income_INR | Simulated annual income in INR |
| Tenure_Months | Months since becoming a customer |
| Recency_Days | Days since most recent purchase; lower is more recent |
| Orders_12M | Number of purchases in preceding 12 months |
| Spend_12M_INR | Annual net retail spend in INR |
| Avg_Discount_Rate | Fraction between 0 and 1 |
| Online_Order_Share | Fraction of orders placed online |
| Satisfaction_Score | Simulated rating, one to five |
| Preferred_Category | Stated/preferred product category; Unknown if missing |
| Preferred_Channel | Online, Store or Omnichannel |
| Avg_Order_Value_INR | Annual spend divided by annual order count |
| Age_Band | Derived demographic age range |
| Cluster | Unsupervised K-Means numeric identifier |
| Segment | Descriptive name assigned after cluster profiling |
| PCA_1 | First standardized-feature principal component |
| PCA_2 | Second standardized-feature principal component |

The first 14 fields are raw. Average order value and age band are derived during cleaning, then cluster, segment and PCA fields are added during modeling. No customer names, contacts or real identities are included.
