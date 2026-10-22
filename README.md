# MetroPT-3: State-Conditional Unsupervised Anomaly Detection

**A reproducible research project comparing global and operating-state-conditional anomaly detection methods on industrial air-compressor sensor data.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-Research-blue?style=for-the-badge" alt="Research project" />
  <img src="https://img.shields.io/badge/Domain-Predictive%20Maintenance-0A7EA4?style=for-the-badge" alt="Predictive maintenance" />
  <img src="https://img.shields.io/badge/ML-Unsupervised%20Learning-6C5CE7?style=for-the-badge" alt="Unsupervised learning" />
  <img src="https://img.shields.io/badge/Status-Implementation%20Planned-orange?style=for-the-badge" alt="Implementation planned" />
</p>

## 1. Project Overview

Industrial equipment produces sensor measurements whose patterns depend on operating conditions. A change that is unusual during one operating state may be normal during another. Consequently, a global anomaly detector may flag legitimate operating-state changes instead of equipment-related abnormalities.

This project investigates whether conditioning unsupervised anomaly detection on operating states can provide a more informative analysis of the MetroPT-3 air-compressor dataset.

The study compares three detection strategies:

1. **Global detection:** one detector is fitted without dividing observations by operating state.
2. **Known-state conditional detection:** observations are grouped using documented rules based on `COMP` and `Motor_current`.
3. **Discovered-state conditional detection:** operating states are inferred using clustering fitted exclusively on training data.

Three primary methods are planned: Robust Z-Score based on the median absolute deviation (MAD), Robust Mahalanobis distance based on Minimum Covariance Determinant (MCD), and Isolation Forest.

The work will follow a chronological experimental design, with preprocessing decisions, thresholds, event-level alarm rules, and evaluation criteria documented for reproducibility.

**Current scope:** Initial dataset investigation and research documentation have been prepared. The state-conditional experimental design reflects the client's current preferred direction and remains subject to possible feedback from the academic supervisor. The planned experiments and comparative results are not yet claimed as completed.

## 2. Research Problem and Main Contribution

The main research question is whether explicitly accounting for operating states changes the behaviour and practical usefulness of unsupervised anomaly detection on industrial sensor data.

The methodological focus is the comparison of global detection with two state-aware alternatives: rule-defined operating states and data-driven operating states.

The study will also investigate whether the discovered operating states agree with the rule-defined states. Adjusted Rand Index (ARI) is a candidate measure for this comparison, provided that the state definitions and clustering outputs are aligned appropriately.

The research does not assume that conditional detection will necessarily outperform global detection. Its value will be assessed through controlled experiments and clearly stated limitations.

## 3. Research Questions

- **RQ1:** How do global, known-state conditional, and discovered-state conditional detection differ in the anomalies they identify?
- **RQ2:** How closely do rule-defined and clustering-discovered operating states agree?
- **RQ3:** How do the detection strategies compare in false-alarm behaviour, event detection, runtime, and stability?
- **RQ4:** How do the methods respond to the four documented Air Leak events?
- **RQ5:** How effectively do the methods identify controlled synthetic anomalies at different strengths?
- **RQ6:** Does the difference between global and conditional detection diminish in a control experiment restricted to a single operating state?
- **RQ7:** How sensitive are the results to detection thresholds and operating-state definitions?

## 4. Dataset

The project uses the MetroPT-3 dataset from the UCI Machine Learning Repository.

| Property | Description |
|---|---|
| Dataset | MetroPT-3 |
| Application | Industrial air-compressor monitoring |
| Approximate size | 1.52 million records |
| Columns | 17 |
| Time coverage | February 1, 2020 – September 1, 2020 |
| Timestamp field | `timestamp` |
| Main data types | Continuous sensor measurements and binary indicators |
| Comprehensive observation-level anomaly labels | Not available |

**Dataset source:** [MetroPT-3 — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The four documented Air Leak periods will be used as contextual event references. They will not be treated as complete labels for every anomalous observation.

## 5. Initial Data Investigation

The preliminary investigation identified several considerations for the experimental design:

- The median sampling interval is approximately 10 seconds, with substantial gaps between some consecutive observations.
- `TP3` and `Reservoirs` have an extremely strong correlation, approximately 0.99999.
- `TP2` and `H1` have a strong negative overall correlation, although relationships may vary across operating conditions.
- A single global threshold on `DV_pressure` does not adequately characterize all documented Air Leak periods.
- Operating-state transitions and long gaps must be distinguished from unusual sensor behaviour.

These findings motivate explicit temporal segmentation, window-based feature construction, and operating-state-aware comparisons.

## 6. Preprocessing and Feature Engineering

The planned preprocessing workflow is:

1. Validate timestamps and sort observations chronologically.
2. Split the time series into continuous segments at sufficiently long temporal gaps. The gap criterion will be documented before evaluating the detection methods.
3. Construct fixed-duration windows, initially considering five-minute windows.
4. Calculate descriptive features for continuous sensors within each window: mean, standard deviation, minimum, and maximum.
5. Exclude `Reservoirs` from the primary sensor feature set because of its near-duplicate relationship with `TP3`; document this decision and its rationale.
6. Keep timestamps and binary operational indicators separate from the continuous sensor feature matrix.
7. Fit data-dependent preprocessing steps using training data only and apply the fitted transformations to the test period.

The precise handling of incomplete windows, short segments, and windows spanning insufficient observations will be documented during implementation.

## 7. Chronological Train/Test Design

The planned split is chronological:

- **Training:** February 1, 2020, up to but excluding April 18, 2020.
- **Testing:** April 18, 2020, onward.

Model fitting, scaling, clustering selection, and detection-threshold estimation must use training data only. Test observations must not influence model selection or threshold calibration.

The first documented Air Leak begins on April 18, 2020, so it falls in the test period under this design. The remaining documented Air Leak periods also fall within the test period.

## 8. Operating-State Definitions

### 8.1 Known operating states

Rule-defined states will use `COMP` and `Motor_current` to distinguish operating conditions such as:

- Under-load operation
- Unloaded or idle operation
- Transition periods

The rules, current thresholds, transition criteria, and treatment of ambiguous windows will be documented before model evaluation. Thresholds derived from data, if required, will be determined using training data only.

### 8.2 Discovered operating states

Data-driven states will be inferred using K-Means or Gaussian Mixture Models (GMM) fitted on the training data's continuous sensor features.

The number of clusters will be selected using an appropriate criterion, such as Silhouette score for K-Means or Bayesian Information Criterion (BIC) for GMM, subject to computational feasibility.

The selected clustering model will then be applied to test data without refitting on the test period.

### 8.3 Comparing known and discovered states

Agreement between the rule-defined and discovered state assignments will be assessed using ARI or another justified measure where appropriate. The analysis will document the feature representation and any handling required to make the state assignments comparable.

## 9. Primary Anomaly Detection Methods

| Method | Role | Main considerations |
|---|---|---|
| Robust Z-Score (MAD) | Robust univariate sensor-level deviation scores, combined into a documented window-level score | Robust location and scale estimation; handling zero or near-zero MAD |
| Robust Mahalanobis (MCD) | Multivariate deviation scoring using robust location and covariance estimates | Feature scaling, covariance stability, and computational feasibility |
| Isolation Forest | Multivariate anomaly scoring using randomized isolation trees | Training configuration, random seed, and computational cost |

Each method will be evaluated in three configurations:

| Configuration | Description |
|---|---|
| Global | Fit and score without partitioning by operating state |
| Known-state conditional | Fit and score separately within rule-defined operating states |
| Discovered-state conditional | Fit and score separately within clustering-discovered states |

This creates nine primary method/configuration combinations.

LOF may be considered as an additional method if time and computational resources permit. It is not part of the required primary comparison.

## 10. Thresholds and Event-Level Alarms

Detection thresholds will be estimated exclusively from training scores. A percentile such as the 99th percentile is a candidate starting point, not a result or a final fixed decision.

For conditional models, thresholds will be estimated separately for each operating state when sufficient training observations are available. A documented fallback strategy will be required for states with insufficient data.

A single predefined rule will convert anomalous windows into event-level alarms across all methods. The rule will specify how consecutive flagged windows are merged, how gaps between alerts are handled, and how event boundaries are defined.

Threshold sensitivity will be investigated using multiple predeclared threshold settings. The same event-merging and evaluation rules will be applied consistently across methods.

## 11. Evaluation Protocol

### 11.1 False-alarm behaviour

Evaluate alarm rates during test periods treated as normal according to a documented protocol. Because comprehensive ground-truth labels are unavailable, such periods must not automatically be assumed to be entirely fault-free.

### 11.2 Four documented Air Leak events

Report the detection outcome for each of the four documented events separately.

For each event, record whether it was detected and calculate lead time only where a valid early detection occurs. The permitted early-warning horizon and event-detection criteria will be specified before examining final model results.

Documented event periods are contextual references rather than complete observation-level ground truth.

### 11.3 Synthetic anomalies

Create controlled synthetic anomalies of at least two types:

- **Leak-like anomaly:** an accelerated pressure drop during an unloaded operating condition.
- **Sensor drift:** a gradual artificial change in a sensor signal.

Evaluate multiple anomaly strengths and repeated trials using fixed random seeds. Report event-level Precision, Recall, and F1 for synthetic events, using the known injected anomaly intervals as the evaluation reference.

Synthetic-anomaly results and real Air Leak results will be reported separately. Performance on artificial data will not be presented as proof of real-world fault-detection accuracy.

### 11.4 Single-state control experiment

Repeat the global-versus-conditional comparison using windows belonging to one operating state only. This control experiment will investigate whether differences between the approaches are reduced when operating-state heterogeneity is removed.

### 11.5 Additional analyses

- Runtime and computational feasibility
- Agreement between methods
- Stability across repeated runs and reasonable parameter settings
- Threshold sensitivity
- Effects of operating-state assignment and preprocessing choices

## 12. Limitations

- Comprehensive observation-level anomaly labels are unavailable.
- The four documented Air Leak periods do not necessarily specify exact fault boundaries or every anomalous observation.
- Long gaps and incomplete windows may affect temporal feature construction.
- Operating-state definitions and clustering results may influence conditional detector behaviour.
- Some methods may be computationally expensive for the full dataset.
- Conditional models may be unstable when an operating state contains too few training windows.
- Synthetic anomalies represent controlled scenarios and may not capture every real equipment fault.

The study will distinguish empirical findings from assumptions and methodological choices. No algorithm is presumed superior before evaluation.

## 13. Repository Structure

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
| `README.md` | Project overview and research workflow |
| `requirements.txt` | Python dependencies |
| `docs/research-proposal.md` | Research design, methods, evaluation, and limitations |
| `docs/phase-1-delivery-report.md` | Initial investigation and current project status |
| `data/raw/` | Location for the original dataset; do not commit raw data without authorization |
| `data/processed/` | Location for derived data, if generated |
| `notebooks/metropt3_anomaly_detection.ipynb` | Documented dataset investigation and analysis notebook |

Empty directories may not appear in Git unless they contain tracked files.

## 14. Technology Stack

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

Actual dependency versions will be taken from `requirements.txt` and recorded for reproducibility.

## 15. Project Status

| Activity | Status |
|---|---|
| Initial dataset investigation | Documented |
| Initial temporal and sensor analysis | Documented |
| State-conditional research direction | Selected as the client's current preferred approach; subject to possible supervisor feedback |
| Final preprocessing implementation | Planned |
| Operating-state construction and comparison | Planned |
| Primary anomaly detector implementation | Planned |
| Threshold and event-level alarm experiments | Planned |
| Real and synthetic anomaly evaluation | Planned |
| Comparative results and technical report | Planned |

The status table distinguishes initial exploratory work from experiments that have not yet been completed.

## 16. Expected Deliverables

- Documented and reproducible preprocessing and feature-engineering workflow
- Rule-defined and clustering-discovered operating-state assignments
- Comparison of global, known-state conditional, and discovered-state conditional detection
- Threshold calibration and consistent event-level alarm logic
- Evaluation of documented Air Leak events and synthetic anomalies
- Comparative tables, visualizations, runtime measurements, and sensitivity analyses
- Technical report describing results, assumptions, limitations, and recommendations

## 17. References

1. MetroPT-3 Dataset. UCI Machine Learning Repository.  
   https://archive.ics.uci.edu/dataset/791/metropt+3+dataset

2. The MetroPT dataset for predictive maintenance. *Scientific Data*.  
   https://doi.org/10.1038/s41597-022-01877-3

## 18. Research Scope and Interpretation

This repository documents a research study of state-conditional unsupervised anomaly detection in industrial sensor data. The central comparison is between global detection and detection conditioned on rule-defined or discovered operating states.

All conclusions will be based on reproducible experiments and the available evidence. The current methodological direction reflects the client's decision to proceed while awaiting possible feedback from the academic supervisor. No particular algorithm is assumed to be superior, and model-generated alarms will not automatically be interpreted as confirmed equipment failures.
