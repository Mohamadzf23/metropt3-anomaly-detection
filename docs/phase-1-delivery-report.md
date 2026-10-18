# Phase 1 Delivery Report
## MetroPT-3 Unsupervised Anomaly Detection

### 1. Project Overview

The objective of this project is to investigate and compare unsupervised anomaly detection methods using the MetroPT-3 air compressor dataset. The study aims to establish a reproducible experimental framework for identifying unusual operating patterns while accounting for temporal structure, sensor relationships, and data limitations.

### 2. Work Completed

The initial research and data-understanding phase included:

- Inspection of the dataset structure, data types, and basic data quality.
- Examination of timestamps, sampling intervals, and long temporal gaps.
- Identification of continuous sensor measurements and binary operational indicators.
- Investigation of sensor distributions and relationships, including strong correlations between selected variables.
- Preliminary investigation of documented air-leak periods and operating-state transitions.
- Documentation of initial findings and methodological considerations in the analysis notebook.

### 3. Preliminary Findings

The initial investigation identified several factors that should influence the design of the subsequent experiments:

- The dataset contains approximately 1.52 million records and 17 columns.
- No missing values or exact duplicate rows were identified in the inspected data.
- The median sampling interval is approximately 10 seconds, although substantial temporal gaps occur.
- TP3 and Reservoirs exhibit an extremely strong correlation, making potential feature redundancy worth investigating.
- A single threshold on DV_pressure does not adequately characterize all documented air-leak periods.
- Operating-state transitions and unusual sensor readings must be distinguished carefully from confirmed faults.

These findings are preliminary observations, not final anomaly detection results.

### 4. Research Design

The research proposal defines the following candidate methods for subsequent evaluation:

- Isolation Forest
- Local Outlier Factor (LOF)
- One-Class SVM

The proposed evaluation considers detection agreement, stability, runtime, computational feasibility, qualitative interpretability, and overlap with documented air-leak periods.

Because comprehensive ground-truth anomaly labels are unavailable, event-window overlap and agreement between models will not be treated as definitive proof of detection accuracy.

### 5. Deliverables

The Phase 1 materials are organized as follows:

- `README.md` — project overview and repository documentation.
- `docs/research-proposal.md` — research objectives, questions, candidate methods, evaluation criteria, and limitations.
- `notebooks/metropt3_anomaly_detection.ipynb` — initial dataset investigation and documented exploratory findings.
- `docs/phase-1-delivery-report.md` — summary of completed work and proposed next steps.

### 6. Work Not Yet Completed

The following activities belong to the subsequent implementation phase:

- Finalization of preprocessing and feature-engineering decisions.
- Implementation and execution of the selected anomaly detection methods.
- Parameter selection and controlled model comparisons.
- Analysis of detection agreement, stability, and computational runtime.
- Preparation of final comparative tables, visualizations, and result interpretations.

No model superiority or final detection accuracy is claimed at this stage.

### 7. Proposed Next Phase

Subject to client review and agreement on scope, the next phase will focus on implementing the selected methods, conducting reproducible experiments, comparing their outputs, and preparing a results report.

Any additional work beyond the agreed scope should be discussed and approved before implementation.

### 8. Status

**Phase 1:** Initial research design and exploratory data investigation documented; pending client review and acceptance of the deliverables.

**Phase 2:** Proposed implementation and comparative evaluation; not yet completed.
