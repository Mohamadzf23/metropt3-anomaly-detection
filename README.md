# MetroPT-3 Unsupervised Anomaly Detection

## Project Overview

This project investigates statistical and machine learning-based methods for unsupervised anomaly detection using the MetroPT-3 dataset.

The main goal is to compare selected detection methods, examine their sensitivity to parameter and threshold choices, and evaluate their practical suitability for predictive maintenance.

## Research Objectives

- Understand the dataset structure, sensor variables, and data quality.
- Explore statistical anomaly detection methods.
- Compare selected unsupervised machine learning algorithms.
- Investigate threshold sensitivity and detection stability.
- Define an evaluation protocol that accounts for limitations in anomaly labels.
- Document experimental results, limitations, and reproducibility.

## Methods Under Consideration

### Statistical Methods
- IQR (Interquartile Range)
- Z-Score
- Modified Z-Score using MAD (Median Absolute Deviation)

### Machine Learning Methods
- Isolation Forest
- Local Outlier Factor (LOF)

The final selection of methods will depend on the dataset assessment and the research design.

## Repository Structure

```text
metropt3-anomaly-detection/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── notebooks/
├── results/
│   ├── figures/
│   └── tables/
├── src/
├── .gitignore
└── README.md
```

## Evaluation and Limitations

The evaluation strategy will depend on the availability and reliability of failure labels and timestamps. Results will distinguish between measurable detection performance, sensitivity analysis, and operational considerations.

No anomaly detection method will be considered reliable solely because it identifies unusual observations. Findings and limitations will be documented transparently.

## Reproducibility

Experiments will be documented using Python notebooks, source code, configuration details, and exported results where appropriate.

Raw datasets and generated outputs are excluded from version control by default and will be reviewed before any decision to track them.

## Project Status

**Current stage:** Research design and dataset assessment.

Model implementation and comparative experiments will follow after the dataset and evaluation protocol have been reviewed.