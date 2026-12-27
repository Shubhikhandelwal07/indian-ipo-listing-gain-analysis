<div align="center">

# Indian IPO Listing Gain Analysis

### Predictive Modelling & Financial Analytics

Analysing Indian IPO listing performance through
machine learning and statistical modelling.

![SAS Viya](https://img.shields.io/badge/SAS_Viya-0066A1?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-5046A5?style=for-the-badge)
![Finance](https://img.shields.io/badge/Financial_Analytics-176B58?style=for-the-badge)
![Research](https://img.shields.io/badge/Academic_Research-374151?style=for-the-badge)

**652 IPO Records · 2010–2026 · 2 Modelling Pipelines**

[Research Paper](./reports/Indian_IPO_Listing_Gain_Analysis.pdf.pdf) |
[Modelling Pipelines](./pipelines/) |
[Model Performance](#model-performance) |
[Key Findings](#key-findings)

</div>

---

## Project Overview

The Indian IPO market presents an interesting opportunity
to study how investor demand, market expectations and
issue characteristics influence listing-day performance.

This project investigates whether historical IPO data can
be used to estimate listing gains through machine learning.

Using SAS Viya Model Studio, I developed and evaluated
two modelling pipelines to compare predictive algorithms,
data preprocessing techniques and ensemble learning
approaches across 652 Indian IPO records.

---

## Research Objectives

- Investigate factors associated with IPO listing gains.
- Analyse historical IPO market behaviour.
- Develop predictive models using SAS Viya.
- Compare custom and prebuilt modelling pipelines.
- Evaluate model performance using regression metrics.
- Examine the limitations of financial prediction.

---

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | Indian IPO Dataset |
| Total Observations | 652 |
| Study Period | 2010–2026 |
| Target Variable | Listing Gain |
| Problem Type | Regression |
| Domain | Financial Analytics |
| Development Platform | SAS Viya Model Studio |

### Variables in the Dataset

| Variable | Description |
|---|---|
| Issue Size | Total IPO issue size in crores |
| GMP | Grey Market Premium |
| QIB | Qualified Institutional Buyers subscription |
| HNI | High-Net-Worth Individual subscription |
| RII | Retail Individual Investor subscription |
| Offer Price | IPO issue price |
| List Price | Price at market listing |
| Listing Gain | Percentage change from offer price |

### Listing Gain Calculation

$$
Listing\\ Gain\\ (\\%) = \\frac{Listing\\ Price - Offer\\ Price}{Offer\\ Price} \\times 100
$$

---

## Research Methodology

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Preparation]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Custom Pipeline]
    D --> F[Prebuilt Pipeline]
    E --> G[Model Evaluation]
    F --> G
    G --> H[Comparative Analysis]
    H --> I[Research Findings]
