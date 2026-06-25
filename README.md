# M5 Intermittent Demand Forecasting

This project compares classical intermittent-demand forecasting methods, machine learning, and deep learning on sparse item-store demand series from the Walmart M5 Forecasting dataset.

## Project Thesis

For genuinely intermittent M5 SKU-store series, classical intermittent-demand methods such as Croston and TSB can be competitive with, or outperform, more complex ML/deep-learning approaches depending on the demand pattern.

## Dataset

- Source: Walmart M5 Forecasting - Accuracy dataset
- Granularity: Daily item-store level demand
- Forecast horizon: 28 days
- Classification: SBC thresholds using ADI and CV²

## V1 Scope

### Included

- Intermittent/lumpy demand identification using SBC thresholds
- Daily-level classification on the training window only
- Minimum event-count and volume filtering
- Naive baseline
- Croston
- TSB
- LightGBM
- DeepAR
- MASE and RMSSE evaluation
- Streamlit demo

### Not Included in V1

- Weekly/monthly aggregation
- Hierarchical reconciliation
- Rolling-origin evaluation
- Rolling-window classification
- TFT/PatchTST/large time-series foundation models
- Full MLOps pipeline

## Repository Structure

```text
.
├── app/
├── config/
├── data/
├── models/
├── notebooks/
├── reports/
├── src/
├── README.md
├── requirements.txt
└── .gitignore
