<div align="center">

# Predictive Modelling Pipelines

### Indian IPO Listing Gain Analysis

SAS Viya Model Studio | Machine Learning | Predictive Analytics

</div>

---

## Overview

This directory presents two predictive modelling pipelines
developed using SAS Viya Model Studio to investigate
Indian IPO listing gains and evaluate the performance
of different machine learning algorithms.

---

## 01. Custom Pipeline

The custom pipeline follows a structured data preprocessing
workflow before training and evaluating three predictive models.

### Pipeline Architecture

![Custom Pipeline](./custom-pipeline.webp.png)

*Figure 1. Custom predictive modelling pipeline developed
using SAS Viya Model Studio.*

### Data Preparation

- Data Exploration
- Missing Value Imputation
- Value Replacement
- Variable Selection

### Machine Learning Models

| Model | Purpose |
|---|---|
| Gradient Boosting | Capturing complex nonlinear relationships |
| Neural Network | Learning patterns across multiple variables |
| Decision Tree | Interpretable rule-based prediction |

### Champion Model

| Evaluation Metric | Result |
|---|---:|
| Best Performing Model | Gradient Boosting |
| Test ASE | 430.4 |
| R-Squared | 0.42 |

---

## 02. Prebuilt Pipeline

The second pipeline evaluates multiple modelling
approaches and incorporates ensemble learning to
combine predictions from individual models.

### Pipeline Architecture

![Prebuilt Pipeline](./prebuilt-pipeline.webp.png)

*Figure 2. Prebuilt predictive modelling pipeline
incorporating multiple algorithms and ensemble learning.*

### Machine Learning Models

| Model | Category |
|---|---|
| Neural Network | Deep Learning Architecture |
| Linear Regression | Statistical Modelling |
| Gradient Boosting | Boosting |
| Forest | Tree-based Ensemble |
| Decision Tree | Tree-based Learning |
| Ensemble | Combined Predictions |

### Champion Model

| Evaluation Metric | Result |
|---|---:|
| Best Performing Model | Ensemble |
| Test ASE | 468.1 |
| R-Squared | 0.37 |

---

## 03. Comparative Performance

| Evaluation Metric | Custom Pipeline | Prebuilt Pipeline |
|---|---:|---:|
| Models Evaluated | 3 | 6 |
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | **430.4** | 468.1 |
| R-Squared | **0.42** | 0.37 |

## Key Findings

- Gradient Boosting achieved the lowest test Average Squared Error.
- The Ensemble model performed best within the prebuilt pipeline.
- Both pipelines demonstrated the potential of machine learning
  for analysing IPO listing performance.
- Further investigation is required to isolate the impact
  of preprocessing on predictive performance.

---

## Tools and Technologies

`SAS Viya` `Model Studio` `Machine Learning` `Regression`
`Ensemble Learning` `Predictive Analytics`

---

**Author:** Shubhi Khandelwal

B.Tech in Artificial Intelligence & Data Science  
SVKM's NMIMS, Indore | Class of 2028
