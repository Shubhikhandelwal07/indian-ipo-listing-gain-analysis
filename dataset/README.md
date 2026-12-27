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
