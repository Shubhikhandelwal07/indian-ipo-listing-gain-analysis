<div align="center">

# Indian IPO Listing Gain Analysis

### Predictive Modelling and Financial Analytics

![SAS Viya](https://img.shields.io/badge/SAS_Viya-0066A1?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-5046A5?style=for-the-badge)
![Financial Analytics](https://img.shields.io/badge/Financial_Analytics-176B58?style=for-the-badge)

**652 Indian IPOs · 2010–2026 · 2 Modelling Pipelines**

[Research Paper](./reports/Indian_IPO_Listing_Gain_Analysis.pdf) &nbsp;·&nbsp;
[Dataset](./dataset/) &nbsp;·&nbsp;
[Modelling Pipelines](./pipelines/) &nbsp;·&nbsp;
[Model Results](./model-results/)

</div>

---

## Project Overview

How accurately can machine learning estimate the listing-day
performance of an Initial Public Offering?

I explored this question by analysing 652 Indian IPOs between
2010 and 2026, examining the relationship between investor
demand, issue characteristics and listing gains.

Using SAS Viya Model Studio, I developed and evaluated two
regression pipelines to compare preprocessing techniques,
individual predictive algorithms and ensemble learning.

The research also examines the limitations of predicting
financial outcomes using historical market data.

## Key Results

| Evaluation Metric | Custom Pipeline | Prebuilt Pipeline |
|---|---:|---:|
| Models Evaluated | 3 | 6 |
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | **430.3650** | 468.1331 |
| R² | **0.42** | 0.37 |

Gradient Boosting achieved **8.07% lower test Average Squared
Error (ASE)** than the Ensemble model.

However, an R² of 0.42 indicates that a considerable proportion
of the variation in listing gains remained unexplained.

## Model Performance

| Pipeline Comparison | Actual vs Predicted |
|:---:|:---:|
| [![Pipeline Comparison](./Overall-Pipeline-Comparison.png)](./Overall-Pipeline-Comparison.png) | [![Actual vs Predicted](./Actual-vs-Predicted.png)](./Actual-vs-Predicted.png) |
| Comparison of pipeline champion models | Observed and predicted listing gains across quantiles |

*Original evaluation outputs generated using SAS Viya Model Studio.
Click either visualisation to view it in full resolution.*

[View Comparison Report](./model-results/Overall-Pipeline-Comparison.pdf) ·
[View Prediction Analysis](./model-results/Actual-vs-Predicted.pdf)

---

## Dataset

The dataset contains historical Indian IPO records covering
issue characteristics, investor subscription levels and
listing-day performance.

| Attribute | Description |
|---|---|
| Data Source | Kaggle |
| Observations | 652 |
| Study Period | 2010–2026 |
| Target Variable | Listing Gain (%) |
| Problem Type | Regression |
| Source Licence | CC0 – Public Domain |

### Key Variables

| Variable | Description |
|---|---|
| Grey Market Premium | Pre-listing market expectations |
| QIB Subscription | Qualified Institutional Buyers |
| HNI Subscription | High-Net-Worth Individuals |
| RII Subscription | Retail Individual Investors |
| Issue Size | Total value of the IPO |
| Offer Price | Price at which shares were issued |
| Total Subscription | Overall investor demand |

### Target Calculation

```math
\text{Listing Gain (\%)} =
\frac{\text{Listing Price} - \text{Offer Price}}
{\text{Offer Price}} \times 100
```

[Processed Dataset](./dataset/indian_ipo_dataset.csv) ·
[Data Dictionary](./dataset/README.md) ·
[Original Kaggle Dataset](https://www.kaggle.com/datasets/chetanjadhav2324/indian-ipo-dataset-with-grey-market-premium-gmp)

---

## Research Methodology

The analysis followed a structured workflow covering data
preparation, exploratory analysis, feature engineering,
model development and comparative evaluation.

Two modelling pipelines were evaluated to examine how different
preprocessing and modelling strategies affected predictive
performance.

### 01. Custom Pipeline

The custom pipeline incorporated missing value imputation,
value replacement and variable selection before model training.

[![Custom Modelling Pipeline](./pipelines/custom-pipeline.webp.png)](./pipelines/custom-pipeline.webp.png)

*Figure 1. Custom modelling workflow in SAS Viya Model Studio.*

**Algorithms evaluated**

- Gradient Boosting
- Neural Network
- Decision Tree

**Champion model** — Gradient Boosting

[View Model Comparison](./model-results/Pipeline-1-Model-Comparison.pdf)

### 02. Prebuilt Pipeline

The prebuilt pipeline evaluated a broader selection of regression
algorithms and incorporated ensemble learning to combine
individual model predictions.

[![Prebuilt Modelling Pipeline](./pipelines/prebuilt-pipeline.webp.png)](./pipelines/prebuilt-pipeline.webp.png)

*Figure 2. Prebuilt modelling workflow incorporating ensemble learning.*

**Algorithms evaluated**

- Linear Regression
- Neural Network
- Gradient Boosting
- Forest
- Decision Tree
- Ensemble

**Champion model** — Ensemble

[View Model Comparison](./model-results/Pipeline-2-Model-Comparison.pdf)

---

## Research Findings

### Investor demand and listing performance

Total subscription emerged as the most influential input
for the overall champion model, highlighting the relevance
of investor demand within this dataset.

### Model selection

Despite evaluating a larger number of algorithms, the prebuilt
pipeline produced a higher test ASE than the champion model
from the custom pipeline.

### Predictive limitations

The difference between observed and predicted listing gains
illustrates the uncertainty associated with IPO performance.

One of my main takeaways from this research was the importance
of examining prediction errors alongside overall model rankings.
A comparatively better model can still leave substantial
variation unexplained.

---

## Model Evaluation Reports

The following reports contain the original evaluation outputs
from SAS Viya Model Studio.

| Report | Access |
|---|---|
| Custom Pipeline Model Comparison | [View PDF](./model-results/Pipeline-1-Model-Comparison.pdf) |
| Prebuilt Pipeline Model Comparison | [View PDF](./model-results/Pipeline-2-Model-Comparison.pdf) |
| Overall Pipeline Comparison | [View PDF](./model-results/Overall-Pipeline-Comparison.pdf) |
| Actual vs Predicted Analysis | [View PDF](./model-results/Actual-vs-Predicted.pdf) |
| Project Insights and Variable Importance | [View PDF](./model-results/Project-Insights.pdf) |

## Technologies and Methods

| Area | Tools and Techniques |
|---|---|
| Analytics Platform | SAS Viya Model Studio |
| Machine Learning | Regression, Ensemble Learning |
| Data Preparation | Imputation, Replacement, Variable Selection |
| Model Evaluation | ASE, RASE, MAE, R² |
| Research Domain | Financial Analytics |

## Limitations and Further Research

The findings are specific to the historical dataset and
evaluation methodology used in this study.

Further research could examine market sentiment, macroeconomic
indicators, time-based validation and model interpretability
to assess whether predictive performance remains consistent
across different market conditions.

This project is intended for academic research and does not
provide investment recommendations.

## Research Resources

[Full Research Paper](./reports/Indian_IPO_Listing_Gain_Analysis.pdf) ·
[Dataset Documentation](./dataset/README.md) ·
[Pipeline Documentation](./pipelines/README.md) ·
[Evaluation Reports](./model-results/README.md)

The original dataset was published by
[Chetan Jadhav on Kaggle](https://www.kaggle.com/datasets/chetanjadhav2324/indian-ipo-dataset-with-grey-market-premium-gmp).

---

**Shubhi Khandelwal**  
B.Tech Artificial Intelligence & Data Science  
SVKM’s NMIMS, Indore · Class of 2028

[LinkedIn](https://www.linkedin.com/in/shubhi-khandelwal-a6811636a/) ·
[GitHub](https://github.com/Shubhikhandelwal07)
