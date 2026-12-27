# Indian IPO Dataset

## Dataset Overview

This dataset contains information on 652 Indian Initial
Public Offerings (IPOs) between 2010 and 2026.

It forms the foundation of the predictive modelling
and financial analysis conducted using SAS Viya.

## Dataset Characteristics

| Attribute | Details |
|---|---|
| Total Records | 652 |
| Time Period | 2010–2026 |
| File Format | CSV |
| Domain | Financial Analytics |
| Target Variable | Listing Gain |
| Problem Type | Regression |

## Data Dictionary

| Feature | Description |
|---|---|
| Date | IPO listing date |
| IPO_Name | Company name |
| Issue_Size(crores) | Total issue size |
| GMP | Grey Market Premium |
| QIB | Institutional investor subscription |
| HNI | High-net-worth investor subscription |
| RII | Retail investor subscription |
| Total | Overall subscription |
| Offer Price | IPO issue price |
| List Price | Market listing price |
| Listing Gain | Percentage listing gain |
| CMP(BSE) | Current market price on BSE |
| CMP(NSE) | Current market price on NSE |
| Current Gains | Subsequent market performance |

## Engineered Features

- IPO Year
- IPO Month
- IPO Quarter
- Log-transformed Issue Size
- Subscription Strength
- QIB Ratio
- HNI Ratio
- RII Ratio
- HNI to QIB Ratio
- Issue Size Category
- Offer Price Category

## Predictive Modelling Considerations

Listing price, current market prices and subsequent
gains should be excluded from pre-listing prediction
inputs to avoid target leakage.

## Intended Use

The dataset supports academic research, exploratory
data analysis and machine learning experimentation.

---

## Dataset Source and Acknowledgement

The original dataset was obtained from Kaggle and
subsequently prepared for predictive modelling and
statistical analysis using SAS Viya Model Studio.

| Attribute | Details |
|---|---|
| Dataset | Indian IPO Dataset with Grey Market Premium |
| Original Author | Chetan Jadhav 2324 |
| Platform | Kaggle |
| Source Licence | CC0 – Public Domain |
| Project Dataset | 652 IPO Records |

[View Original Dataset on Kaggle](https://www.kaggle.com/datasets/chetanjadhav2324/indian-ipo-dataset-with-grey-market-premium-gmp)

[View Source Licence](https://creativecommons.org/publicdomain/zero/1.0/)

## Data Preparation

The project dataset includes additional engineered
features to support predictive modelling, including
subscription ratios, temporal attributes, logarithmic
transformations and categorical classifications.

## Acknowledgement

I acknowledge Chetan Jadhav for making the original
dataset publicly available through Kaggle, enabling
this academic research and analysis.
