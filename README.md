<div align="center">

<img src="assets/01_product_logo.png" width="120" alt="HomeLoan AI Analytics logo">

# HomeLoan AI Analytics v1.0

**From Synthetic Data to Actionable Insights**

Python · SQL · SQLite · Machine Learning · Banking Analytics

[Overview](#overview) · [Dashboard](#dashboard) · [Architecture](#architecture) · [Results](#model-performance) · [Validation](#engineering-and-validation)

</div>

![Product cover](assets/02_marketplace_cover.png)

## Overview

An end-to-end educational banking analytics application demonstrating financial calculations, synthetic loan portfolio analysis, logistic regression, database engineering and automated reporting. This repository presents the project as a portfolio case study rather than distributing the executable product.

## Business objective

Explore relationships between synthetic loan approval outcomes and credit history, employment, affordability and application trends. Demonstrate reproducible analytics and communicate findings through SQL summaries and an HTML report.

| Portfolio KPI | Synthetic result |
|---|---:|
| Retail applications | 10,000 |
| Home loan applications | 2,782 |
| Approved / rejected | 1,652 / 1,130 |
| Approval rate | 59.38% |
| Total requested amount | INR 437.08 crore |
| Average requested amount | INR 15.71 lakh |
| Average CIBIL score | 666.82 |

## Dashboard

![Actual HTML dashboard](screenshots/07_html_dashboard.png)

[Standalone HTML report](docs/index.html) — download and open locally in a browser. GitHub Pages hosting is not yet configured. The report is a static synthetic analytics snapshot, not a live prediction service.

## Application demonstration

### Main application

![Main application](screenshots/01_main_application.png)

### Banking calculation engine

![Banking calculation engine](screenshots/02_banking_engine.png)

### Synthetic model demonstration

![Model demonstration](screenshots/03_ml_prediction.png)

### Portfolio analytics

![Portfolio analytics](screenshots/05_portfolio_analytics.png)

## Architecture

```mermaid
flowchart TD
 A[Synthetic dataset] --> B[Data preparation and feature engineering]
 B --> C[Logistic regression]
 B --> D[SQLite database]
 C --> E[Model evaluation]
 D --> F[SQL portfolio analytics]
 E --> G[HTML report]
 F --> G
 H[Banking calculation engine] --> I[Educational application]
 G --> I
```

| Layer | Technologies |
|---|---|
| Data processing | Python, Pandas, NumPy |
| Database | SQL, SQLite |
| Machine learning | Scikit-learn, logistic regression |
| Visualization | Matplotlib, SVG |
| Reporting | HTML, CSS |
| Model representation | Joblib, JSON |
| Testing and version control | unittest, Git, GitHub |

## Model performance

Evaluation on 560 synthetic test observations.

| Metric | Result |
|---|---:|
| Accuracy | 82.86% |
| Precision | 81.97% |
| Recall | 90.09% |
| F1 score | 85.84% |
| ROC-AUC | 0.8846 |
| TN / FP / FN / TP | 173 / 64 / 32 / 291 |

![Confusion matrix](screenshots/08_confusion_matrix.png)

![ROC curve](screenshots/09_roc_curve.png)

## Synthetic business insights

| Segment | Synthetic approval rate |
|---|---:|
| CIBIL 300–549 | 16.17% |
| CIBIL 550–649 | 47.27% |
| CIBIL 650–699 | 64.03% |
| CIBIL 700–749 | 72.16% |
| CIBIL 750+ | 82.35% |
| No previous defaults | 72.68% |
| Three previous defaults | 2.99% |

These descriptive associations are not causal findings or real-world lending policies.

## Engineering and validation

Two locally tested editions were developed. The experimental compatibility edition reconstructs SQLite from CSV and SQL, reproduces model inference from JSON and generates SVG charts using the Python Standard Library.

| Feature | Original | Compatibility |
|---|---|---|
| Package size | 1.918 MiB | 1.044 MiB |
| Files | 54 | 22 |
| Interactive menu and banking engine | Included | Not included |
| Model | Joblib | JSON |
| Database | Prebuilt | Reconstructed |
| Charts | PNG | SVG |
| Third-party runtime packages | Required | None |

The compatibility edition is approximately 45.6% smaller, with a reduced feature set.

| Recorded local validation | Result |
|---|---|
| Original regression tests | 40/40 PASS |
| SQLite compatibility | 52/52 PASS |
| JSON model parity | 23/23 PASS |
| ML edge cases | 95/95 PASS |
| SVG integrity | 71/71 PASS |
| Isolated chart runtime | 52/52 PASS |
| Packaged runtime and repeat execution | PASS |

![Automated testing](screenshots/10_automated_testing.png)

Testing was performed on Windows with Python 3.13.14. The compatibility runtime requires SQLite support, filesystem write access and hard-link support. The packaged smoke test used a pre-created reports directory. Cross-platform execution and marketplace compatibility are unverified. Local tests are not independent certification.

## Further documentation

- [Technical architecture](documentation/ARCHITECTURE.md)
- [Testing summary](documentation/TESTING.md)
- [Business insights](results/BUSINESS_INSIGHTS.md)
- [Model metrics CSV](results/model_metrics.csv)

## Dataset attribution and limitations

Indian Retail Loan Approval Dataset by Rahul Purohit — [original Kaggle dataset](https://www.kaggle.com/datasets/rahulp1102/synthetic-indian-retail-loan-approval-dataset). License recorded in the project: CC BY 4.0 ([license terms](https://creativecommons.org/licenses/by/4.0/)). This showcase presents derived analytical results and modified representations of synthetic data.

All results are educational and synthetic. Model metrics do not establish real-world performance. Not intended for real lending, underwriting, credit eligibility or automated financial decisions. Proprietary source code, trained models, databases and release ZIPs are not included in this showcase.

## Professional Portfolio Resources

- [Project Case Study PDF](documentation/HomeLoan_AI_Analytics_Case_Study.pdf)
- [Project Presentation PDF](documentation/HomeLoan_AI_Analytics_Carousel.pdf)
- [HTML Dashboard Demo](docs/index.html)

