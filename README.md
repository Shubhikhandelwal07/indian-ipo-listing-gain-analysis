<div align="center">

# Indian IPO Listing Gain Analysis

### Predictive Modelling & Financial Analytics

Exploring the relationship between investor demand,
market expectations and IPO listing performance.

![SAS Viya](https://img.shields.io/badge/SAS_Viya-0066A1?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-5046A5?style=for-the-badge)
![Finance](https://img.shields.io/badge/Financial_Analytics-176B58?style=for-the-badge)
![Research](https://img.shields.io/badge/Academic_Research-374151?style=for-the-badge)

**652 IPO Records · 2010–2026 · 2 Modelling Pipelines**

[Research Paper](./reports/Indian_IPO_Listing_Gain_Analysis.pdf) |
[Dataset](./dataset/) |
[Modelling Pipelines](./pipelines/) |
[Model Results](./model-results/) |
[Key Findings](#key-findings)

</div>

---

## Project Overview

How accurately can machine learning predict the
listing-day performance of an Initial Public Offering?

This research project explores that question through
an analysis of 652 Indian IPOs between 2010 and 2026.

Using SAS Viya Model Studio, I developed and evaluated
two predictive modelling pipelines to examine the
relationship between subscription patterns, market
indicators and IPO listing gains.

## Research Highlights

| Metric | Result |
|---|---|
| IPOs Analysed | 652 |
| Study Period | 2010–2026 |
| Modelling Pipelines | 2 |
| Best Model by Test ASE | Gradient Boosting |
| Lowest Test ASE | 430.3650 |
| R-Squared | 0.42 |
| Improvement over Ensemble (Test ASE) | 8.07% |

---

## Research Objectives

- Analyse historical Indian IPO listing performance.
- Investigate factors associated with listing gains.
- Compare predictive machine learning algorithms.
- Evaluate custom and prebuilt modelling pipelines.
- Assess the limitations of financial prediction.

---

## Dataset Overview

| Attribute | Description |
|---|---|
| Source | Kaggle |
| Observations | 652 |
| Target Variable | Listing Gain |
| Problem Type | Regression |
| Domain | Financial Analytics |
| Platform | SAS Viya Model Studio |
| Source Licence | CC0 – Public Domain |

### Key Variables

- Grey Market Premium (GMP)
- Qualified Institutional Buyers (QIB)
- High-Net-Worth Individuals (HNI)
- Retail Individual Investors (RII)
- Issue Size
- Offer Price
- Subscription Strength

### Dataset Resources

| Resource | Access |
|---|---|
| Processed Dataset | [View CSV](./dataset/indian_ipo_dataset.csv) |
| Data Dictionary | [View Documentation](./dataset/README.md) |
| Original Dataset | [View Kaggle](https://www.kaggle.com/datasets/chetanjadhav2324/indian-ipo-dataset-with-grey-market-premium-gmp) |

---

## Research Methodology

| Stage | Process |
|---|---|
| 01 | Data Collection |
| 02 | Data Preparation |
| 03 | Exploratory Data Analysis |
| 04 | Feature Engineering |
| 05 | Predictive Modelling |
| 06 | Model Evaluation |
| 07 | Comparative Analysis |
| 08 | Research Findings |

---

## Repository Structure

| Directory | Description |
|---|---|
| [Dataset](./dataset/) | Processed dataset and feature documentation |
| [Pipelines](./pipelines/) | SAS modelling workflows and visualisations |
| [Model Results](./model-results/) | Evaluation reports and analytical insights |
| [Reports](./reports/) | Research paper and technical documentation |

---

## Modelling Pipelines

### 01. Custom Pipeline

The custom pipeline follows a structured preprocessing
approach involving imputation, value replacement and
variable selection before model training.

![Custom Pipeline](./pipelines/custom-pipeline.webp.png)

*Figure 1. Custom modelling pipeline developed in SAS Viya Model Studio.*

#### Algorithms Evaluated

- Gradient Boosting
- Neural Network
- Decision Tree

> **Champion Model — Gradient Boosting**
>
> Test ASE: 430.3650 | R²: 0.42

[View Model Comparison Report](./model-results/Pipeline-1-Model-Comparison.pdf)

---

### 02. Prebuilt Pipeline

The prebuilt pipeline evaluates multiple predictive
algorithms and incorporates ensemble learning to
combine individual model predictions.

![Prebuilt Pipeline](./pipelines/prebuilt-pipeline.webp.png)

*Figure 2. Prebuilt modelling pipeline incorporating ensemble learning.*

#### Algorithms Evaluated

- Neural Network
- Linear Regression
- Gradient Boosting
- Forest
- Decision Tree
- Ensemble

> **Champion Model — Ensemble**
>
> Test ASE: 468.1331 | R²: 0.37

[View Model Comparison Report](./model-results/Pipeline-2-Model-Comparison.pdf)

---

## Model Performance

The following table compares the champion models from
both pipelines using test-set evaluation metrics.

| Evaluation Metric | Custom Pipeline | Prebuilt Pipeline |
|---|---:|---:|
| Models Evaluated | 3 | 6 |
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | **430.3650** | 468.1331 |
| R-Squared | **0.42** | 0.37 |

> **Overall Project Champion**
>
> Gradient Boosting achieved approximately 8.07% lower
> test Average Squared Error than the Ensemble model.

---

## Model Evaluation & Insights

The following reports provide access to the original
evaluation outputs generated using SAS Viya Model Studio.

| No. | Evaluation Report | Access |
|---|---|---|
| 01 | Custom Pipeline Model Comparison | [View PDF](./model-results/Pipeline-1-Model-Comparison.pdf) |
| 02 | Prebuilt Pipeline Model Comparison | [View PDF](./model-results/Pipeline-2-Model-Comparison.pdf) |
| 03 | Overall Pipeline Champion Comparison | [View PDF](./model-results/Overall-Pipeline-Comparison.pdf) |
| 04 | Actual vs Predicted Analysis | [View PDF](./model-results/Actual-vs-Predicted.pdf) |
| 05 | Project Insights & Variable Importance | [View PDF](./model-results/Project-Insights.pdf) |

### Evaluation Metrics

| Metric | Description |
|---|---|
| ASE | Average Squared Error |
| RASE | Root Average Squared Error |
| MAE | Mean Absolute Error |
| R² | Coefficient of Determination |

---

## Key Findings

- Gradient Boosting achieved the lowest test ASE
  across both modelling pipelines.

- The Ensemble model demonstrated the strongest
  performance within the prebuilt pipeline.

- Total subscription emerged as the most influential
  input for the overall champion model.

- Gradient Boosting achieved approximately 8.07%
  lower test ASE than the Ensemble model.

- Model performance varied across evaluation metrics,
  demonstrating the importance of multiple measures
  when assessing predictive performance.

- A substantial proportion of variation in IPO listing
  gains remains unexplained by the models.

---

## Technologies & Concepts

| Category | Tools and Techniques |
|---|---|
| Analytics Platform | SAS Viya |
| Development Environment | SAS Model Studio |
| Machine Learning | Regression, Ensemble Learning |
| Algorithms | Gradient Boosting, Neural Networks, Forest |
| Data Preparation | Imputation, Replacement, Variable Selection |
| Evaluation | ASE, RASE, MAE, R-Squared |
| Research Domain | Financial Analytics |

---

## Research Documentation

| Resource | Access |
|---|---|
| Complete Research Paper | [View PDF](./reports/Indian_IPO_Listing_Gain_Analysis.pdf) |
| Dataset Documentation | [View Dataset](./dataset/README.md) |
| Pipeline Documentation | [View Pipelines](./pipelines/README.md) |
| Model Evaluation Reports | [View Results](./model-results/README.md) |
| Custom Pipeline | [View Architecture](./pipelines/custom-pipeline.webp.png) |
| Prebuilt Pipeline | [View Architecture](./pipelines/prebuilt-pipeline.webp.png) |

---

## Limitations

Financial markets are influenced by economic conditions,
investor sentiment and unexpected external events.

The results obtained in this study are specific to
the dataset and evaluation methodology used.
Historical performance cannot guarantee future
IPO outcomes.

---

## Future Scope

- Financial news and sentiment analysis.
- Integration of macroeconomic indicators.
- Evaluation of additional machine learning algorithms.
- Implementation of explainable AI techniques.
- Development of an interactive prediction dashboard.

---

## Acknowledgements

The original dataset was obtained from Kaggle,
published by Chetan Jadhav under the CC0 licence.

[Original Dataset](https://www.kaggle.com/datasets/chetanjadhav2324/indian-ipo-dataset-with-grey-market-premium-gmp)

---

## Author

**Shubhi Khandelwal**

B.Tech in Artificial Intelligence & Data Science  
SVKM's NMIMS, Indore  
Class of 2028

[GitHub Profile](https://github.com/Shubhikhandelwal07)

---

<div align="center">

*An academic research project exploring the application
of machine learning in financial analytics.*

</div>
