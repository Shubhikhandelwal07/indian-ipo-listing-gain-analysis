# Model Evaluation & Project Insights

This directory contains model evaluation reports,
comparative performance statistics and analytical
insights generated using SAS Viya Model Studio.

## Performance Summary

| Evaluation Metric | Custom Pipeline | Prebuilt Pipeline |
|---|---:|---:|
| Champion Model | Gradient Boosting | Ensemble |
| Test ASE | 430.3650 | 468.1331 |
| R-Squared | 0.42 | 0.37 |
| Models Evaluated | 3 | 6 |

## Evaluation Reports

| No. | Report | Access |
|---|---|---|
| 01 | Custom Pipeline Model Comparison | [View PDF](./Pipeline-1-Model-Comparison.pdf) |
| 02 | Prebuilt Pipeline Model Comparison | [View PDF](./Pipeline-2-Model-Comparison.pdf) |
| 03 | Overall Pipeline Champion Comparison | [View PDF](./Overall-Pipeline-Comparison.pdf) |
| 04 | Actual vs Predicted Analysis | [View PDF](./Actual-vs-Predicted.pdf) |
| 05 | Project Insights & Variable Importance | [View PDF](./Project-Insights.pdf) |

## Key Findings

- Gradient Boosting achieved the lowest test ASE
  across both modelling pipelines.
- Ensemble emerged as the champion model
  within the prebuilt pipeline.
- Gradient Boosting achieved approximately 8.07%
  lower test ASE than the Ensemble model.
- Variable importance analysis identified total
  subscription as the most influential input
  for the overall champion model.

## Evaluation Metrics

| Metric | Description |
|---|---|
| ASE | Average Squared Error |
| RASE | Root Average Squared Error |
| MAE | Mean Absolute Error |
| R² | Coefficient of Determination |

## Analytical Insights

The reports provide a detailed assessment of predictive
performance through:

- Comparative model evaluation
- Variable importance analysis
- Actual versus predicted values
- Training, validation and testing performance
- Champion model identification

---

**Platform:** SAS Viya Model Studio

[Return to Main Repository](../README.md)
