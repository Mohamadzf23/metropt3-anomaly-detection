# MetroPT-3: State-Conditional Unsupervised Anomaly Detection

**A reproducible research project comparing global and operating-state-conditional anomaly detection on industrial air-compressor sensor data.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-Research-blue?style=for-the-badge" alt="Research project" />
  <img src="https://img.shields.io/badge/Domain-Predictive%20Maintenance-0A7EA4?style=for-the-badge" alt="Predictive maintenance" />
  <img src="https://img.shields.io/badge/ML-Unsupervised%20Learning-6C5CE7?style=for-the-badge" alt="Unsupervised learning" />
  <img src="https://img.shields.io/badge/Status-Protocol%20Defined-orange?style=for-the-badge" alt="Protocol defined" />
</p>

## 1. Project Overview

Industrial sensor patterns depend on operating conditions. A measurement that is unusual during one operating state may be normal during another. A global anomaly detector can therefore flag legitimate operating changes instead of equipment-related abnormalities.

This project investigates whether conditioning unsupervised anomaly detection on operating states changes detection behaviour and reduces false alarms on the MetroPT-3 air-compressor dataset.

Three detection strategies will be compared:

1. **Global detection:** one detector fitted using all eligible training windows.
2. **Known-state conditional detection:** separate detectors for rule-defined operating states.
3. **Discovered-state conditional detection:** separate detectors for operating states discovered by clustering on training data.

The primary anomaly-detection methods are MAD-based Robust Z-Score, Robust Mahalanobis distance using Minimum Covariance Determinant (MCD), and Isolation Forest.

The project follows a chronological evaluation design. Preprocessing, state discovery, threshold estimation, alert grouping, and event-level evaluation rules are documented before the main anomaly-detection experiments.

**Current status:** Initial dataset investigation, five-minute window construction, chronological splitting, feature standardization, operating-state analysis, preliminary clustering comparisons, and evaluation-protocol documentation have been completed. The primary anomaly detectors and their comparative evaluation remain to be implemented.

## 2. Research Problem and Questions

The central research question is:

**Does conditioning unsupervised anomaly detection on operating states change its false-alarm behaviour and its ability to identify unusual sensor behaviour?**

The study addresses the following questions:

- **RQ1:** How do global, known-state conditional, and discovered-state conditional detection differ in the anomalies they identify?
- **RQ2:** How closely do rule-defined and clustering-discovered operating states agree?
- **RQ3:** How do the strategies compare in false-alarm behaviour, event detection, runtime, and stability?
- **RQ4:** How do the methods behave during the four documented Air Leak intervals?
- **RQ5:** How effectively do the methods identify controlled synthetic anomalies of different strengths?
- **RQ6:** Does the difference between global and conditional detection change when the analysis is restricted to a single operating state?
- **RQ7:** How sensitive are the findings to thresholds and operating-state definitions?

The study does not assume that conditional detection will outperform global detection. Conclusions will be based on the experiments and the limitations of the available event annotations.

## 3. Dataset

The project uses the MetroPT-3 dataset from the UCI Machine Learning Repository.

| Property | Description |
|---|---|
| Dataset | MetroPT-3 |
| Application | Industrial air-compressor monitoring |
| Approximate size | 1.52 million raw records |
| Columns | 17 |
| Time coverage | February 1, 2020 – September 1, 2020 |
| Timestamp field | `timestamp` |
| Data types | Continuous sensor measurements and operational indicators |
| Complete observation-level anomaly labels | Not available |

**Dataset source:** [MetroPT-3 — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

Four documented Air Leak periods provide event-level context. They are not complete labels for every observation, and data outside these periods cannot automatically be considered fault-free.

## 4. Initial Data Investigation

The initial investigation identified several considerations for modelling:

- The dataset contains substantial temporal gaps that must be handled before window aggregation.
- `TP3` and `Reservoirs` are extremely highly correlated, with a reported correlation of approximately 0.99999.
- `TP2` and `H1` show a strong negative overall correlation, although relationships may vary across operating conditions.
- A single global threshold on `DV_pressure` does not adequately characterize all documented Air Leak periods.
- Sensor transitions and changes in operating state must be distinguished from potential equipment abnormalities.

An exploratory threshold of `DV_pressure >= 5` identified 351 observations, grouped into 350 candidate events under a 60-second gap rule. These candidates are exploratory pressure events, not confirmed anomalies.

These findings motivate temporal segmentation, window-based features, state-aware comparisons, and cautious interpretation of event matches.

## 5. Preprocessing and Feature Engineering

The implemented workflow includes:

1. Sorting observations chronologically and identifying long temporal gaps.
2. Separating the time series into continuous segments so that windows do not span substantial data gaps.
3. Constructing five-minute windows within segments.
4. Calculating window-level sensor statistics and checking observation coverage.
5. Excluding `Reservoirs` from the primary continuous feature set because of its near-duplicate relationship with `TP3`.
6. Separating timestamps and operational metadata from the continuous model-input features.
7. Fitting `StandardScaler` on training data only and applying the fitted transformation to the test data.

The six continuous features currently used for operating-state discovery are:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

The current modelling matrices contain 18,575 training windows and 31,556 test windows. The split and feature matrices are checked for row alignment, missing values, and temporal leakage.

## 6. Chronological Train/Test Design

The split date is **April 18, 2020**.

- **Training:** eligible windows before April 18, 2020.
- **Testing:** eligible windows from April 18, 2020, onward.

Training data are used to fit preprocessing transformations, discover operating states, fit anomaly detectors, and estimate thresholds. Test data are reserved for evaluation.

The four documented Air Leak periods fall within the test period. Their labels will not be used to select clustering configurations, fit detectors, or calibrate thresholds.

## 7. Operating-State Analysis

### 7.1 Known states

The current rule-based operating-state definition uses `COMP_mean`, representing the fraction of observations in a five-minute window for which the compressor indicator is active:

- `Off`: `COMP_mean == 0`
- `On`: `COMP_mean == 1`
- `Transition`: `0 < COMP_mean < 1`
- `Unknown`: any value not covered by the rules above

The training distribution is:

| State | Training windows | Share |
|---|---:|---:|
| Off | 691 | 3.72% |
| Transition | 4,934 | 26.56% |
| On | 12,950 | 69.72% |

The test distribution differs from the training distribution. This shift will be considered when interpreting conditional-detector results.

### 7.2 Discovered states

K-Means and Gaussian Mixture Models (GMM) have been investigated using the standardized continuous training features.

Preliminary analyses have compared candidate cluster counts, cluster sizes, agreement with rule-defined states, and stability across random seeds. These analyses are descriptive and do not establish anomaly-detection performance.

The current primary discovered-state candidate is **GMM with four components**, chosen as a practical comparison configuration rather than a proven optimum. Other cluster configurations may be retained for sensitivity analysis.

All clustering models used for test-state assignment will be fitted on training data only. The test set will not be used to refit the state-discovery models.

### 7.3 State agreement

Agreement between rule-defined and clustering-discovered states is assessed using the Adjusted Rand Index (ARI) and cluster-composition tables. ARI is used to describe clustering agreement, not as a direct measure of anomaly-detection accuracy.

## 8. Primary Anomaly Detection Methods

| Method | Purpose | Main considerations |
|---|---|---|
| MAD-based Robust Z-Score | Robust deviations in individual sensor features, aggregated into a window-level score | Zero or near-zero MAD and feature-score aggregation |
| Robust Mahalanobis (MCD) | Multivariate deviation scoring | Covariance stability, feature scaling, and computational cost |
| Isolation Forest | Multivariate anomaly scoring using randomized isolation trees | Random seed, training configuration, and runtime |

Each method will be evaluated using the same three strategies:

| Strategy | Description |
|---|---|
| Global | One detector fitted without dividing windows by operating state |
| Known-state conditional | Separate detectors fitted within rule-defined states |
| Discovered-state conditional | Separate detectors fitted within discovered clusters |

This defines nine primary method/strategy combinations. LOF may be considered as an additional method if time and computational resources permit, but it is not part of the required primary comparison.

## 9. Threshold and Lead-Time Protocol

Threshold and event-evaluation rules are defined before the main anomaly-detection experiments.

### 9.1 Training-based thresholds

Thresholds will be estimated from training anomaly scores only. The four Air Leak intervals and final test results will not be used to tune thresholds.

The planned percentile settings are:

- **99th percentile:** sensitivity setting.
- **99.5th percentile:** primary threshold.
- **99.9th percentile:** sensitivity setting.

Scores will be oriented so that larger values consistently indicate stronger evidence of anomalous behaviour. Global thresholds will be estimated from all training windows; conditional thresholds will be estimated separately for each state when enough training observations are available.

These percentile cutoffs do not guarantee a specific false-alarm rate on unseen data.

### 9.2 Score-to-alert rule

A window will be flagged when its anomaly score is **strictly greater than** its applicable training-derived threshold. Scores equal to or below the threshold will not trigger an alert.

For feature-wise methods, the aggregation rule that produces a window-level score will be documented before evaluation.

### 9.3 Alert episodes

Consecutive anomalous windows will be grouped into the same alert episode when they belong to the same segment and the gap between their start timestamps is no greater than **10 minutes**. A segment change or a larger gap starts a new episode.

Sensitivity analysis will also examine five-minute and fifteen-minute episode-gap settings.

### 9.4 Permitted lead-time horizon

The primary early-warning horizon is **60 minutes** before the recorded event start. Sensitivity analysis will use **30-minute** and **120-minute** horizons.

Lead time will be measured from the start of a qualifying alert episode to the recorded event start. The same horizon settings will be used across detection strategies.

### 9.5 Minimum training samples per state

A minimum of **200 training windows** is required to fit a state-specific detector and estimate its threshold. If a state has fewer than 200 training windows, that state will use the global detector of the same method.

Numerical or model-specific fitting failures will be recorded explicitly. Thresholds, sample counts, and any fallback decisions will be retained for each detector and state.

## 10. Evaluation Protocol

### 10.1 False-alarm behaviour

Test windows overlapping any documented Air Leak interval will be excluded from the normal-reference set for the primary false-alarm calculation. The false alarm rate will be reported as the proportion of remaining reference windows flagged as anomalous.

Because unrecorded anomalies may exist outside the four documented intervals, this measure will be interpreted as a recorded-event-based estimate, not a definitive error rate on fully verified normal data.

### 10.2 Real Air Leak events

The four recorded Air Leak intervals will be evaluated separately. Results will distinguish event detection from window-level alert counts and will report detection delay and lead time where their definitions are satisfied.

An alert episode must overlap a recorded event interval to match that event. The reporting procedure will account for missed events and alerts outside annotated intervals without automatically treating every unannotated alert as a confirmed false anomaly.

### 10.3 Synthetic anomalies

Controlled synthetic anomalies will be evaluated separately from the real Air Leak intervals. Planned scenarios include:

- Leak-like pressure drops during an unloaded operating condition.
- Gradual sensor drift.

Multiple strengths and repeated trials with fixed random seeds will be used. Precision, Recall, and F1 for injected events will be calculated using the known synthetic anomaly intervals.

Performance on synthetic data will not be presented as proof of real-world fault-detection accuracy.

### 10.4 Single-state control experiment

A control experiment will restrict the comparison to windows from a single operating state. This will help investigate whether global-versus-conditional differences change when operating-state heterogeneity is reduced.

### 10.5 Additional analyses

- Runtime for fitting and inference.
- Agreement between methods.
- Stability across repeated runs and reasonable parameter settings.
- Threshold sensitivity.
- Sensitivity to operating-state assignment and preprocessing choices.

The report will distinguish window-level metrics from event-level metrics and document the event-matching and episode-grouping rules.

## 11. Limitations

- Complete observation-level anomaly labels are unavailable.
- The four documented Air Leak periods do not provide exact ground truth for every sensor observation.
- Temporal gaps and incomplete windows may affect feature construction.
- Operating-state definitions and clustering results may influence conditional detector behaviour.
- Conditional models may be less reliable for states with limited training data.
- Some methods may be computationally expensive on the full dataset.
- Synthetic anomalies represent controlled scenarios and may not reproduce all real equipment failures.

The study distinguishes empirical findings from assumptions and methodological choices. No method is presumed superior before evaluation.

## 12. Repository Structure

```text
metropt3-anomaly-detection/
├── README.md
├── .gitignore
├── requirements.txt
├── docs/
│   ├── research-proposal.md
│   └── phase-1-delivery-report.md
├── data/
│   ├── raw/
│   └── processed/
└── notebooks/
    └── metropt3_anomaly_detection.ipynb
```

| Path | Purpose |
|---|---|
| `README.md` | Project overview, methods, protocol, and status |
| `requirements.txt` | Python dependencies |
| `docs/research-proposal.md` | Research questions, methodology, and evaluation design |
| `docs/phase-1-delivery-report.md` | Initial investigation and Phase 1 findings |
| `data/raw/` | Original dataset location; raw data should not be committed without authorization |
| `data/processed/` | Location for derived data, if generated |
| `notebooks/metropt3_anomaly_detection.ipynb` | Documented dataset investigation, preprocessing, and state analysis |

Empty directories may not appear in Git unless they contain tracked files. The notebook filename shown here should be adjusted if the tracked filename differs.

## 13. Technology Stack

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

Dependency versions should be taken from `requirements.txt` and recorded for reproducibility.

## 14. Project Status

| Activity | Status |
|---|---|
| Initial dataset investigation | Completed |
| Temporal segmentation and five-minute windows | Completed |
| Chronological train/test split | Completed |
| Training-only feature standardization | Completed |
| Preliminary operating-state analysis | Completed |
| Preliminary K-Means and GMM comparisons | Completed |
| Evaluation and threshold protocol | Documented |
| Primary anomaly-detector implementation | Pending |
| Global and conditional detector comparison | Pending |
| Real Air Leak evaluation | Pending |
| Synthetic anomaly experiments | Pending |
| Final comparative report | Pending |

This status table distinguishes completed preprocessing and exploratory analyses from anomaly-detection experiments that have not yet been completed.

## 15. Expected Deliverables

- Reproducible preprocessing and feature-engineering workflow.
- Rule-defined and clustering-discovered operating-state assignments.
- Comparison of global, known-state conditional, and discovered-state conditional detection.
- Training-based threshold calibration and consistent alert-generation logic.
- Separate evaluation of recorded Air Leak events and synthetic anomalies.
- Comparative tables, visualizations, runtime measurements, and sensitivity analyses.
- Technical report documenting results, assumptions, limitations, and recommendations.

## 16. References

1. MetroPT-3 Dataset. UCI Machine Learning Repository.  
   https://archive.ics.uci.edu/dataset/791/metropt+3+dataset

2. The MetroPT dataset for predictive maintenance. *Scientific Data*.  
   https://doi.org/10.1038/s41597-022-01877-3

## 17. Research Scope and Interpretation

This repository documents a study of state-conditional unsupervised anomaly detection in industrial sensor data. Its central comparison is between global detection and detection conditioned on rule-defined or discovered operating states.

All conclusions will be based on reproducible experiments and the available evidence. Model-generated alerts will not automatically be interpreted as confirmed equipment failures, and the study will report uncertainty and limitations explicitly.