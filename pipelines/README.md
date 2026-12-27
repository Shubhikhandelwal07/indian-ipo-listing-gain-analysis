# Predictive Modelling Pipelines

This directory documents the two predictive modelling
pipelines developed using SAS Viya Model Studio for
Indian IPO listing gain prediction.

## Pipeline 1 — Custom Pipeline

The first pipeline follows a structured preprocessing
workflow before training predictive models.

### Data Preparation

- Missing Value Imputation
- Data Exploration
- Value Replacement
- Variable Selection

### Models Implemented

- Gradient Boosting
- Neural Network
- Decision Tree

### Best Performing Model

| Metric | Result |
|---|---:|
| Model | Gradient Boosting |
| Test ASE | 430.4 |
| R-Squared | 0.42 |

## Pipeline 2 — Prebuilt Pipeline

The second pipeline evaluates multiple predictive
algorithms and incorporates ensemble learning.

### Models Implemented

- Neural Network
- Linear Regression
- Gradient Boosting
- Forest
- Decision Tree
- Ensemble

### Champion Model

| Metric | Result |
|---|---:|
| Model | Ensemble |
| Test ASE | 468.1 |
| R-Squared | 0.37 |

## Comparative Analysis

| Pipeline | Champion Model | Test ASE |
|---|---|---:|
| Pipeline 1 | Gradient Boosting | 430.4 |
| Pipeline 2 | Ensemble | 468.1 |

Gradient Boosting from Pipeline 1 achieved the lowest
test Average Squared Error across both pipelines.

## Development Platform

SAS Viya Model Studio
