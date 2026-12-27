---

## Modelling Pipelines

### 01. Custom Pipeline

The custom pipeline follows a structured preprocessing
approach involving imputation, value replacement and
variable selection before model training.

![Custom Pipeline](./pipelines/custom-pipeline.webp.png)

*Figure 1. Custom modelling pipeline in SAS Viya Model Studio.*

**Algorithms Evaluated**

- Gradient Boosting
- Neural Network
- Decision Tree

**Champion Model:** Gradient Boosting

---

### 02. Prebuilt Pipeline

The prebuilt pipeline evaluates multiple predictive
algorithms and incorporates ensemble learning.

![Prebuilt Pipeline](./pipelines/prebuilt-pipeline.webp.png)

*Figure 2. Prebuilt modelling pipeline in SAS Viya Model Studio.*

**Algorithms Evaluated**

- Neural Network
- Linear Regression
- Gradient Boosting
- Forest
- Decision Tree
- Ensemble

**Champion Model:** Ensemble

---

## Model Performance

| Evaluation Metric | Custom Pipeline | Prebuilt Pipeline |
|---|---:|---:|
| Models Evaluated | 3 | 6 |
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | **430.4** | 468.1 |
| R-Squared | **0.42** | 0.37 |

> **Best-performing model by test ASE**
>
> Gradient Boosting achieved approximately 8.05% lower
> test ASE than the prebuilt Ensemble model.

---

## Key Findings

- Gradient Boosting achieved the lowest test ASE.
- Ensemble performed best within the prebuilt pipeline.
- Model performance varied across evaluation metrics.
- Financial market uncertainty remains a significant
  limitation in predicting IPO listing gains.

---

## Technologies & Concepts

| Category | Tools and Techniques |
|---|---|
| Analytics Platform | SAS Viya |
| Development | SAS Model Studio |
| Machine Learning | Regression, Ensemble Learning |
| Data Preparation | Imputation, Variable Selection |
| Evaluation | ASE, RASE, MAE, R-Squared |
| Domain | Financial Analytics |

---

## Research Documentation

| Resource | Access |
|---|---|
| Research Paper | [View PDF](./reports/Indian_IPO_Listing_Gain_Analysis.pdf.pdf) |
| Pipeline Documentation | [View Documentation](./pipelines/README.md) |
| Custom Pipeline | [View Architecture](./pipelines/custom-pipeline.webp.png) |
| Prebuilt Pipeline | [View Architecture](./pipelines/prebuilt-pipeline.webp.png) |

---

## Limitations

The results are specific to the dataset and evaluation
methodology used. Historical performance cannot guarantee
future IPO outcomes.

## Future Scope

- Financial sentiment analysis
- Macroeconomic indicator integration
- Explainable AI techniques
- Interactive prediction dashboard
- Additional regression models

---

## Author

**Shubhi Khandelwal**

B.Tech in Artificial Intelligence & Data Science  
SVKM's NMIMS, Indore  
Class of 2028

[Connect on GitHub](https://github.com/Shubhikhandelwal07)

---

<div align="center">

*An academic research project exploring machine learning
applications in financial analytics.*

</div>
