# Customer Segmentation Intelligence

An end-to-end internship customer analytics project that uses unsupervised machine learning to segment customers based on demographics, purchase behaviour, discount preferences, and channel usage.

**Data source:** Reproducible simulated retail customer records, not real company or personal data. Each row represents one fictitious customer, with rolling 12-month purchase summaries. The simulation intentionally contains different behavioural patterns so segmentation is demonstrable.

## Project objectives

- Clean and validate customer datasets.
- Apply K-Means clustering using scikit-learn.
- Compare models across candidate cluster counts.
- Understand purchasing patterns, demographics and preferences.
- Visualise and interpret customer segments and propose relevant marketing strategies.

## Quick access

- [Complete project ZIP](Customer-Segmentation-Intelligence.zip) — scripts, notebook, data, model, visuals and documentation. Extract the ZIP before running the code.
- [Raw dataset](customers_raw.csv) · [Cleaned dataset](customers_cleaned.csv) · [Segmented dataset](customers_segmented.csv)
- [Interactive dashboard (download and open in browser)](Customer_Segmentation_Dashboard.html)
- [Model evaluation](model_evaluation.csv) · [Segment profiles](segment_profiles.csv) · [Cleaning audit](data_quality.json) · [Trained model](kmeans_customer_model.joblib)
- [Data dictionary](data_dictionary.md) · [Analysis notebook](Customer_Segmentation_Analysis.ipynb)

## Dataset overview

| Metric | Result |
|---|---:|
| Raw records | 6,075 |
| Clean customer records | 6,000 |
| Raw columns | 14 |
| Cleaned columns | 16 |
| Duplicates removed | 60 |
| Invalid records rejected | 15 |
| Missing values imputed | 160 |
| Remaining missing cells | 0 |
| Model features | 7 |
| Optimal clusters (tested k=2–7) | 4 |
| Sampled silhouette score | 0.6066 |
| Combined annual spend | ₹36.01 crore |
| Total annual orders | 94,262 |

## Approach

### 1. Data preparation

The raw CSV includes customer demographics and purchase-summary attributes: age, region, annual income, tenure, recency, purchase frequency, annual monetary value, discount rate, online share, satisfaction, and category/channel preference.

Whitespace and text case were standardised; 60 duplicate customer IDs were removed. Fifteen invalid records (out-of-range ages, negative purchase counts or negative spend) were rejected. Missing ages (48) and annual incomes (72) were median-imputed, while 40 missing preferred categories were assigned Unknown. Average order value and age band were derived.

### 2. Feature engineering and clustering

The seven model inputs are age, log-transformed annual income, log-transformed recency, annual order count, log-transformed annual spend, average discount rate and online order share. StandardScaler removes the difference in measurement scales. Gender, region, preferred category and channel are used for profiling, not as K-Means inputs.

K-Means was fitted with 20 initializations and random state 42 for each k from 2 to 7. The cluster count was selected by highest silhouette score on a reproducible sample of 2,000 customers. Inertia, Calinski-Harabasz and Davies-Bouldin scores are also reported. PCA provides a two-dimensional visual projection after fitting; the clustering itself uses all seven standardized features.

### 3. Model evaluation

| Candidate k | Sampled silhouette (higher is better) |
|---|---:|
| 2 | 0.432 |
| 3 | 0.592 |
| 4 | **0.607** |
| 5 | 0.575 |
| 6 | 0.472 |
| 7 | 0.339 |

The chosen model has 4 clusters. Its silhouette score is an internal separation/cohesion metric, not a percentage accuracy or supervised-test result. The data is simulated and intentionally structured, so this score does not establish real-world generalisation.

### 4. Customer segments

| Segment | Customers | Mean annual spend | Mean recency | Revenue contribution |
|---|---:|---:|---:|---:|
| Premium Champions | 1,351 | ₹186,564 | 12 days | 70.0% |
| Loyal Regulars | 1,795 | ₹45,911 | 24 days | 22.9% |
| Value Seekers | 1,665 | ₹11,032 | 39 days | 5.1% |
| At-Risk Customers | 1,189 | ₹6,099 | 170 days | 2.0% |

Cluster names are assigned from the fitted profiles, not from labels in the input. The At-Risk group is a descriptive group with high recency; this is not a validated churn prediction.

## Dashboards

### Segment overview

![Customer segmentation dashboard](01_Customer_Segmentation_Dashboard.png)

### Customer behaviour and preferences

![Customer behaviour dashboard](02_Customer_Behaviour_Dashboard.png)

A standalone interactive dashboard is also provided: **Customer_Segmentation_Dashboard.html**. Download it and open it in Chrome or Edge. All 6,000 segmented records are embedded; it does not need a server or external CSV. Filters for segment, region, age band and preferred category change the visible data, and filtered customers can be exported. The HTML's calculations and filter logic have been tested offline; a full browser rendering check is still recommended. On GitHub, download the HTML rather than expecting it to render in the source viewer.

## Key insights and recommendations

- **Premium Champions:** 22.5% of customers generate 70.0% of combined annual spend; average annual orders are 30.1. Electronics is the most common preferred category. Prioritize service quality, value-added benefits and opt-in VIP loyalty offers.
- **Loyal Regulars:** Largest customer group (29.9%); average annual orders are 17.0. Home & Living is the most common preferred category. Test loyalty milestones and complementary product recommendations.
- **Value Seekers:** 27.8% of customers with an average 30% discount rate and 78% online order share. Fashion is their most common preferred category. Test relevant value-oriented promotions with margin guardrails.
- **At-Risk Customers:** Approximately 19.8% of customers have the highest average recency (170 days) and lowest mean satisfaction (2.8/5). Their common preferred channel is Store. Test consent-based reactivation and service recovery; evaluate incremental results through controlled experiments.

Age and income are used descriptively in the segmentation demonstration, not for consequential decisions about credit, eligibility, price or access. Prefer validated behavioural signals for real marketing decisions and assess fairness, privacy and segment stability before deploying any model.

## Files inside the complete ZIP

| File/folder | Contents |
|---|---|
| data/customers_raw.csv | Original simulated data |
| data/customers_cleaned.csv | Cleaned customer attributes |
| data/customers_segmented.csv | Cluster labels, descriptive names and PCA coordinates |
| data/rejected_customers.csv | Invalid records rejected during cleaning |
| src/ | Dataset generator, cleaning, clustering and dashboard scripts |
| models/kmeans_customer_model.joblib | Trained scaler, K-Means, PCA and label mapping |
| outputs/segment_profiles.csv | Profile metrics by cluster |
| outputs/model_evaluation.csv | Comparison of candidate cluster counts |
| outputs/model_metrics.json | Selected model and KPI metrics |
| outputs/data_quality.json | Cleaning audit |
| outputs/*.png | Two data-backed dashboard pages |
| Customer_Segmentation_Analysis.ipynb | Reproducible analysis notebook |
| Customer_Segmentation_Dashboard.html | Offline interactive dashboard with embedded data |
| data_dictionary.md | Field meanings and feature definitions |
| requirements.txt | Python dependencies |

## Run the project

Download and extract the complete ZIP archive, then open a terminal in its project folder.

    python -m pip install -r requirements.txt
    python src/generate_data.py
    python src/clean_data.py
    python src/cluster_customers.py
    python src/render_dashboard.py
    python src/create_interactive_dashboard.py
    python src/verify_project.py

Alternatively, open Customer_Segmentation_Analysis.ipynb in Jupyter or VS Code and run the cells from the project root. Already-generated outputs are supplied, so there is no requirement to rerun the scripts just to view the dashboard. The scripts were executed to produce the model, outputs and charts; the notebook was assembled from the same code and is available to run.

## Tools used

Python · pandas · NumPy · scikit-learn · Matplotlib · PCA · K-Means · joblib · HTML/CSS/JavaScript (offline dashboard).

## Internship submission

This public repository contains the project ZIP plus the raw, cleaned and segmented datasets, dashboard files, notebook, profiles, evaluation and trained model. Download the ZIP to access the original folder structure and reproducible scripts. Review and test the project before submitting the repository URL.

## Conclusion

This project demonstrates a complete customer analytics pipeline: data creation, cleaning, transformation, unsupervised clustering, model selection, visual communication and descriptive customer insights. Further validation on real, representative customer data and controlled testing would be required before use in a production environment.
