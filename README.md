# MetroPT-3 Unsupervised Anomaly Detection Study

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Project-Research%20Study-blue?style=for-the-badge](https://img.shields.io/badge/Project-Research%20Study-blue?style=for-the-badge)" alt="Research study" />
&#x20; \<img src="[https://img.shields.io/badge/Phase%201-Complete-success?style=for-the-badge](https://img.shields.io/badge/Phase%201-Complete-success?style=for-the-badge)" alt="Phase 1 complete" />
&#x20; \<img src="[https://img.shields.io/badge/Phase%202-Complete-success?style=for-the-badge](https://img.shields.io/badge/Phase%202-Complete-success?style=for-the-badge)" alt="Phase 2 complete" />
&#x20; \<img src="[https://img.shields.io/badge/Phase%203-Pending-orange?style=for-the-badge](https://img.shields.io/badge/Phase%203-Pending-orange?style=for-the-badge)" alt="Phase 3 pending" />
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python" />
&#x20; \<img src="[https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?style=for-the-badge\&logo=scikitlearn\&logoColor=white)" alt="Scikit-learn" />
\</p>

## 1. Project Overview

This research project investigates unsupervised anomaly detection for industrial air compressor telemetry using the MetroPT-3 dataset.

The primary objective is to evaluate whether statistical, robust statistical, and machine-learning-based anomaly detection methods can identify unusual operating behavior and provide useful indications of documented Air Leak events.

The study focuses on three detection strategies:

- **Global detection:** A detector is fitted using training data without separating operating states.
- **Known-state conditional detection:** Separate detectors are fitted for operating states defined using the compressor control signal.
- **Discovered-state conditional detection:** Operating states are discovered through unsupervised clustering and then used to condition anomaly detection.

The project emphasizes reproducible experiments, chronological evaluation, training-only threshold calibration, sensitivity analysis, and careful interpretation of results.

**Current status:** Phases 1 and 2 are complete. Phase 3, covering the main anomaly detection experiments, comparative evaluation, and final reporting, remains to be completed.

## 2. Project Phases and Current Progress

| Phase   | Description                                                                                                                       | Status        |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| Phase 1 | Initial dataset investigation, data-quality analysis, and research design                                                         | **Completed** |
| Phase 2 | Preprocessing, temporal window construction, operating-state analysis, clustering experiments, and evaluation-protocol definition | **Completed** |
| Phase 3 | Primary anomaly detection experiments, comparative evaluation, sensitivity analysis, and final reporting                          | **Pending**   |

### Phase 1 — Initial Investigation and Research Design

Completed activities include:

- Initial investigation of the MetroPT-3 dataset.
- Inspection of data quality, missing values, timestamps, and recording gaps.
- Exploratory analysis of sensor distributions and relationships.
- Initial investigation of the documented Air Leak periods.
- Definition of research questions, candidate methods, and evaluation criteria.
- Preparation of the research proposal and Phase 1 delivery report.

### Phase 2 — Data Preparation and Experimental Design

Completed activities include:

- Chronological segmentation of the dataset.
- Construction and quality inspection of five-minute windows.
- Creation of training and test partitions.
- Selection and standardization of continuous sensor features.
- Definition of rule-based operating states using the compressor control signal.
- Exploratory comparison of K-Means and Gaussian Mixture Models (GMM).
- Examination of cluster sizes, stability, temporal behavior, and relationships with rule-defined states.
- Definition of the primary anomaly detection methods and evaluation protocol.
- Specification of threshold calibration, alert grouping, and early-warning evaluation.

### Phase 3 — Anomaly Detection and Final Evaluation

The remaining work includes:

- Implementation of the primary anomaly detectors.
- Comparison of global, known-state conditional, and discovered-state conditional detection.
- Evaluation against the four documented Air Leak periods.
- Separate experiments involving synthetic anomalies.
- Sensitivity analysis for thresholds, alert grouping, and early-warning horizons.
- Runtime and model-stability analysis.
- Preparation of final comparison tables, figures, interpretation, and conclusions.

## 3. Dataset

The project uses the MetroPT-3 dataset, which contains multivariate time-series measurements from an industrial air production system associated with metro trains.

**Dataset source:** [UCI Machine Learning Repository — MetroPT-3](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The dataset contains approximately 1.52 million raw observations and 17 columns, covering the period from February 1, 2020, to September 1, 2020.

The recorded variables describe pressure, temperature, electrical current, and operating conditions of components in the air production system.

### Relevant sensor variables

| Feature           | Description                                                             |
| ----------------- | ----------------------------------------------------------------------- |
| `TP2`             | Pressure measurement at one point in the compressed-air system          |
| `TP3`             | Pressure measurement at another point in the system                     |
| `H1`              | Pressure-related measurement                                            |
| `DV_pressure`     | Pressure-related measurement associated with the discharge-valve system |
| `Reservoirs`      | Reservoir pressure measurement                                          |
| `Oil_temperature` | Oil temperature                                                         |
| `Motor_current`   | Electrical current drawn by the motor                                   |
| `COMP`            | Compressor operating signal                                             |
| `DV_eletric`      | Electrical-valve status signal                                          |
| `Towers`          | Operating signal associated with the towers                             |
| `LPS`             | Low-pressure switch signal                                              |
| `Pressure_switch` | Pressure-switch signal                                                  |
| `Oil_level`       | Oil-level status signal                                                 |
| `Caudal_impulses` | Flow-related pulse signal                                               |

The precise interpretation and encoding of individual signals should be checked against the dataset documentation when interpreting model results.

## 4. Temporal Segmentation and Window Construction

The raw telemetry is processed into five-minute windows to create a consistent representation for operating-state analysis and anomaly detection.

Window construction includes:

- Sorting observations chronologically.
- Respecting recording segments and discontinuities.
- Calculating summary features for each window.
- Inspecting the number of observations and recording gaps within windows.
- Excluding windows that do not satisfy the defined quality requirements.

The resulting analysis dataset contains **50,131 usable five-minute windows**.

| Partition | Number of windows |
| --------- | ----------------: |
| Training  |            18,575 |
| Test      |            31,556 |
| Total     |            50,131 |

The chronological split boundary is `2020-04-18 00:00:00`.

The training partition contains observations before the split, while the test partition contains later observations. The split is designed to evaluate performance on future data rather than randomly mixed samples.

## 5. Feature Engineering and Preprocessing

The primary continuous feature set contains six window-level sensor means:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is not included in the primary feature set because its measurements are highly similar to `TP3`; including both could introduce redundant information.

### Standardization

Continuous features are standardized using `StandardScaler`.

The scaler is fitted **only on the training partition** and then applied to the test partition. This prevents test data from influencing preprocessing parameters.

The same feature ordering and fitted transformation are maintained when fitting models and producing predictions.

## 6. Operating-State Analysis

A key research question is whether conditioning anomaly detection on operating state can reduce false alarms caused by normal operational changes.

Two types of operating-state representation are investigated.

### 6.1. Rule-defined operating states

Known operating states are derived from `COMP_mean`, the mean compressor control signal within a window.

| State              | Rule                                                                       |
| ------------------ | -------------------------------------------------------------------------- |
| Off                | `COMP_mean == 0`                                                           |
| On                 | `COMP_mean == 1`                                                           |
| Transition         | `0 < COMP_mean < 1`                                                        |
| Unknown / fallback | State unavailable or insufficient training data for a conditional detector |

These states provide a transparent reference for conditional anomaly detection.

### 6.2. Unsupervised operating-state discovery

Two clustering approaches were explored:

- **K-Means:** partitions observations into clusters based on distances to cluster centers.
- **Gaussian Mixture Model (GMM):** represents observations as a mixture of Gaussian distributions and assigns them to components.

Candidate cluster counts were investigated using cluster sizes, silhouette scores where applicable, stability across random seeds, information criteria for GMM, and comparisons with rule-defined states.

The exploratory results indicate that:

- A small silhouette-optimal K-Means solution can be dominated by a very large cluster.
- GMM model selection cannot be determined from BIC alone without considering stability and interpretability.
- The four-component GMM is retained as a primary candidate for discovered-state conditional detection because it showed stable assignments in the investigated initializations.

This is a methodological choice for the subsequent experiments, not evidence that four components are the uniquely correct representation of the system's operating states.

## 7. Anomaly Detection Methods

The primary detector comparison is designed around three methods.

### 7.1. MAD-based Robust Z-Score

The Median Absolute Deviation (MAD) provides a robust measure of dispersion around the median.

The detector measures how far a feature or observation deviates from the expected distribution using robust location and scale estimates. It is intended to reduce sensitivity to extreme observations when estimating the reference distribution.

### 7.2. Robust Mahalanobis Distance

Robust Mahalanobis distance evaluates multivariate deviation while accounting for relationships between features.

The Minimum Covariance Determinant (MCD) estimator is considered for robust estimation of location and covariance. This approach can detect unusual combinations of sensor values that may not be identified by examining each variable independently.

### 7.3. Isolation Forest

Isolation Forest is an unsupervised machine-learning method that isolates observations using randomized partitioning.

Observations that are easier to isolate receive more anomalous scores. Its results will be compared with the statistical and robust statistical methods.

### 7.4. Optional extension

Local Outlier Factor (LOF) may be included as an additional comparison if computational resources and the finalized experimental scope permit.

The primary conclusions will be based on the agreed primary methods rather than depending on this optional extension.

## 8. Detection Strategies

Each primary detector will be evaluated under three strategies.

| Strategy                     | Description                                                         |
| ---------------------------- | ------------------------------------------------------------------- |
| Global                       | One detector fitted using the complete training reference set       |
| Known-state conditional      | Separate detectors fitted for the rule-defined operating states     |
| Discovered-state conditional | Separate detectors fitted using the states discovered by clustering |

This produces nine primary detector–strategy combinations across the three primary anomaly detection methods.

### Conditional fitting safeguards

- State definitions and cluster assignments are established without using Air Leak labels to fit the anomaly detectors.
- Detector thresholds are calibrated using training scores only.
- A minimum of 200 training windows is required for a state-specific detector.
- If a state has fewer than 200 usable training windows, the corresponding detector falls back to the global detector for the same method.
- Model-fitting failures and fallback cases should be recorded explicitly.

The objective is to determine whether state conditioning improves anomaly detection rather than assuming in advance that it will.

## 9. Threshold Calibration and Sensitivity Analysis

Thresholds are estimated from training anomaly scores.

The primary threshold is the **99.5th percentile** of the relevant training score distribution.

Sensitivity analyses will also examine the 99th and 99.9th percentiles.

| Setting                            | Primary value | Sensitivity values |
| ---------------------------------- | ------------- | ------------------ |
| Score threshold percentile         | 99.5th        | 99th and 99.9th    |
| Alert grouping gap                 | 10 minutes    | 5 and 15 minutes   |
| Early-warning horizon              | 60 minutes    | 30 and 120 minutes |
| Minimum training windows per state | 200           | Fixed safeguard    |

An observation is flagged when its anomaly score exceeds the applicable threshold.

The threshold is not calibrated using the four documented Air Leak intervals or the test outcomes. This helps prevent event information from leaking into model calibration.

Sensitivity analysis will show whether conclusions are robust to reasonable changes in these settings.

## 10. Evaluation Protocol

The chronological test partition is used for the primary evaluation.

The evaluation distinguishes between documented real events, synthetic anomalies, and behavior outside the documented event intervals.

### 10.1. Documented Air Leak periods

Four recorded Air Leak intervals are used as event references:

| Event      | Start            | End              |
| ---------- | ---------------- | ---------------- |
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 |

Windows are associated with event intervals according to their temporal overlap with the documented periods.

Because only four recorded events are available, results must be interpreted cautiously. Performance on these events does not establish general performance across every possible industrial failure.

### 10.2. Evaluation metrics

The planned evaluation includes:

- Event-level recall.
- Event-level precision where the event-matching definition supports it.
- False-alarm rate outside documented Air Leak intervals.
- Detection delay and early-warning lead time.
- Number and duration of alert episodes.
- Runtime and model stability.
- Sensitivity to threshold and alert-grouping choices.

False-alarm estimates outside documented Air Leak intervals are treated as estimates against an imperfect reference: undocumented anomalies may also occur outside the recorded periods.

### 10.3. Alert episode grouping

Nearby anomalous windows within the same recording segment are grouped into alert episodes when the gap between their start times does not exceed the selected grouping threshold.

The primary gap is 10 minutes, with 5-minute and 15-minute alternatives used for sensitivity analysis.

Grouping is performed within recording segments to avoid connecting unrelated periods across discontinuities.

### 10.4. Early-warning evaluation

The primary early-warning horizon is 60 minutes, with 30-minute and 120-minute alternatives.

The evaluation will distinguish detection during a documented event from an alert that occurs before the event begins. These outcomes should not be treated as equivalent.

### 10.5. Synthetic anomaly experiments

Synthetic anomalies are evaluated separately from the documented real Air Leak events.

Planned examples include:

- Leak-like pressure reductions during an unloaded operating condition.
- Gradual sensor drift.

The generation rules, affected variables, magnitudes, and time intervals must be documented. Synthetic results will not be combined with real-event results as though they were equivalent evidence.

### 10.6. Single-state control experiment

A control experiment will evaluate detector behavior within a restricted operating state. This will help distinguish improvements due to state conditioning from improvements caused by other differences in the evaluation setup.

## 11. Research Questions

The project is designed to investigate the following questions:

1. Does operating-state conditional anomaly detection reduce false alarms compared with global detection?
2. How do rule-defined operating states compare with states discovered by unsupervised clustering?
3. How do MAD-based Robust Z-Score, Robust Mahalanobis distance, and Isolation Forest compare in event-level detection?
4. How sensitive are the results to threshold percentiles, alert grouping, and early-warning horizons?
5. Do the conclusions remain consistent across documented real events and separately evaluated synthetic anomalies?
6. What are the computational costs and practical limitations of the candidate approaches?

These questions will be answered through the experiments and evaluation completed in Phase 3.

## 12. Repository Structure

```text
metropt3-anomaly-detection-study/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   ├── research-proposal.md
│   └── phase-1-delivery-report.md
│   └── phase-2-delivery-report.md
│   └── phase-3-delivery-report.md
│
├── notebooks/
│   └── metropt3_anomaly_detection.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

The tree represents the intended organization of the repository. Data files may be excluded from version control where licensing, file size, or repository-management considerations require it.

## 13. Tools and Technologies

- **Python** — primary programming language.
- **Pandas and NumPy** — data manipulation and numerical computation.
- **Matplotlib and Seaborn** — exploratory analysis and visualization.
- **Scikit-learn** — preprocessing, clustering, robust estimation, and anomaly detection.
- **Jupyter Notebook** — exploratory analysis and experimental workflow.
- **Git and GitHub** — version control and research documentation.

## 14. Project Deliverables

### Completed deliverables

- Initial dataset and data-quality investigation.
- Research proposal and methodology design.
- Temporal window construction and quality inspection.
- Chronological training/test split.
- Feature preprocessing and standardization.
- Rule-defined operating-state analysis.
- Exploratory K-Means and GMM comparisons.
- Preliminary experimental protocol for anomaly detection.

### Remaining deliverables — Phase 3

- Implemented primary anomaly detection models.
- Global and conditional detector comparisons.
- Evaluation on the four documented Air Leak periods.
- Separate synthetic anomaly experiments.
- Threshold and alert-grouping sensitivity analysis.
- Comparative tables and visualizations.
- Runtime, stability, and limitations analysis.
- Final research report with conclusions and recommendations.

## 15. References

1. UCI Machine Learning Repository. *MetroPT-3 Dataset.*
   [https://archive.ics.uci.edu/dataset/791/metropt+3+dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

2. MetroPT-3 dataset publication.
   [https://doi.org/10.1038/s41597-022-01877-3](https://doi.org/10.1038/s41597-022-01877-3)

3. Scikit-learn documentation.
   [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)

---

**Project milestone:** Phase 1 and Phase 2 are complete. Phase 3 remains the final stage, focusing on anomaly detection implementation, evaluation, interpretation, and final delivery.
