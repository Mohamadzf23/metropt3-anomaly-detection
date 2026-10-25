# MetroPT-3 Unsupervised Anomaly Detection Study

<p align="center">
  <img src="https://img.shields.io/badge/Project-Research%20Study-blue?style=for-the-badge" alt="Research study" />
  <img src="https://img.shields.io/badge/Phase%201-Complete-success?style=for-the-badge" alt="Phase 1 complete" />
  <img src="https://img.shields.io/badge/Phase%202-Complete-success?style=for-the-badge" alt="Phase 2 complete" />
  <img src="https://img.shields.io/badge/Phase%203-Protocol%20Established-brightgreen?style=for-the-badge" alt="Phase 3 protocol established" />
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
</p>

## 1. Project Overview

This research project investigates unsupervised anomaly detection for industrial air compressor telemetry using the MetroPT-3 dataset.

The primary objective is to evaluate whether statistical, robust statistical, and machine-learning-based anomaly detection methods can identify unusual operating behavior and provide useful indications of documented Air Leak events.

The study focuses on three primary detection strategies and one supplementary hybrid approach:

- **Global detection:** A detector is fitted using training data without separating operating states.
- **Known-state conditional detection:** Separate detectors are fitted for operating states defined using the compressor control signal (`COMP_mean`).
- **Discovered-state conditional detection:** Operating states are discovered through unsupervised clustering (K-Means / GMM) and then used to condition anomaly detection.
- **Supplementary Hybrid strategy:** Combines state-conditional anomaly scoring with temporal monitoring of operating-state distributions (state-share tracking).

The project emphasizes reproducible experiments, chronological evaluation, training-only threshold calibration, sensitivity analysis, and careful interpretation of results.

**Current status:** Phases 1 and 2 are complete. Phase 3 protocol specifications (temporal split audit, metrics, thresholding rules, and fallback safeguards) are formally established, while primary model execution and final evaluation remain in progress.

## 2. Project Phases and Current Progress

| Phase   | Description                                                                                                                       | Status        |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| Phase 1 | Initial dataset investigation, data-quality analysis, and research design                                                         | **Completed** |
| Phase 2 | Preprocessing, temporal window construction, operating-state analysis, clustering experiments, and preliminary representation        | **Completed** |
| Phase 3 | Split audit, evaluation protocol definition, detector execution, comparative evaluation, and final reporting                     | **Protocol Established / In Progress** |

### Phase 1 — Initial Investigation and Research Design

Completed activities include:

- Initial investigation of the MetroPT-3 dataset (~1.52M records across 17 columns).
- Inspection of data quality, missing values, timestamps, and recording gaps.
- Exploratory analysis of sensor distributions and correlations (identifying extreme redundancy between `TP3` and `Reservoirs`, $r \approx 0.99999$).
- Initial investigation of the documented Air Leak periods.
- Definition of research questions, candidate methods, and evaluation criteria.
- Preparation of the research proposal and Phase 1 delivery report.

### Phase 2 — Data Preparation and State Discovery

Completed activities include:

- Chronological segmentation of the dataset at gaps exceeding 60 seconds.
- Construction and quality inspection of five-minute windows (`is_usable` filter with $\ge 25$ samples).
- Chronological train/test split at `2020-04-18 00:00:00`.
- Selection and standardization of continuous sensor features (`StandardScaler` fitted on training data only).
- Definition of rule-based operating states using `COMP_mean`.
- Exploratory comparison of K-Means ($K=2$ to $6$) and Gaussian Mixture Models (GMM).
- Examination of cluster sizes, stability, temporal behavior, and relationships with rule-defined states.
- Preliminary analysis of state-share monitoring and overlap with Air Leak intervals.

### Phase 3 — Evaluation Protocol, Anomaly Detection & Delivery

Completed in Phase 3.1:
- Rigorous temporal split audit: verified 50,131 total usable windows (18,575 train, 31,556 test, 0 boundary crossings).
- Finalized six continuous mean features matrix (`TP2_mean`, `TP3_mean`, `H1_mean`, `DV_pressure_mean`, `Oil_temperature_mean`, `Motor_current_mean`).
- Full specification of window-level False Alarm Rate (FAR) excluding leak-associated windows.
- Definition of event-level metrics (Recall, Precision, Detection Delay, Lead Time).
- Construction rules for alert episodes (10-minute max gap) and 60-minute lead-time horizon.
- Threshold calibration protocol (primary 99.5th percentile) and conditional fallback safeguard ($\ge 200$ training windows).

Remaining execution work:
- Fitting and scoring MAD Robust Z-Score, Robust Mahalanobis (MCD), and Isolation Forest.
- Real Air Leak event evaluation and controlled synthetic anomaly injections.
- Threshold and grouping sensitivity analysis.
- Final comparison tables, visualizations, runtime benchmarks, and delivery reporting.

## 3. Dataset

The project uses the MetroPT-3 dataset, which contains multivariate time-series measurements from an industrial air production system associated with metro trains.

**Dataset source:** [UCI Machine Learning Repository — MetroPT-3](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The dataset contains approximately 1.52 million raw observations and 17 columns, covering the period from February 1, 2020, to September 1, 2020.

### Relevant sensor variables

| Feature           | Description                                                             |
| ----------------- | ----------------------------------------------------------------------- |
| `TP2`             | Pressure measurement at one point in the compressed-air system          |
| `TP3`             | Pressure measurement at another point in the system                     |
| `H1`              | Pressure-related measurement                                            |
| `DV_pressure`     | Pressure-related measurement associated with the discharge-valve system |
| `Reservoirs`      | Reservoir pressure measurement (excluded from primary feature set due to collinearity with `TP3`) |
| `Oil_temperature` | Oil temperature                                                         |
| `Motor_current`   | Electrical current drawn by the motor                                   |
| `COMP`            | Compressor operating signal                                             |
| `DV_eletric`      | Electrical-valve status signal                                          |
| `Towers`          | Operating signal associated with the towers                             |
| `LPS`             | Low-pressure switch signal                                              |
| `Pressure_switch` | Pressure-switch signal                                                  |
| `Oil_level`       | Oil-level status signal                                                 |
| `Caudal_impulses` | Flow-related pulse signal                                               |

## 4. Temporal Segmentation and Window Construction

The raw telemetry is processed into five-minute windows to create a consistent representation for operating-state analysis and anomaly detection.

Window construction includes:

- Sorting observations chronologically.
- Segmenting on recording discontinuities where gaps exceed 60 seconds.
- Calculating summary statistics for each window.
- Filtering windows with fewer than 25 raw observations (`is_usable == True`).

The final audited analysis dataset contains **50,131 usable five-minute windows**.

| Partition | Number of windows | Time Range |
| --------- | ----------------: | :--------- |
| Training  |            18,575 | `2020-02-01 00:00:00` → `2020-04-17 23:58:50` |
| Test      |            31,556 | `2020-04-18 00:03:50` → `2020-09-01 03:57:24` |
| Boundary-crossing |         0 | None (audited and verified) |
| **Total** |        **50,131** | — |

The chronological split boundary is `2020-04-18 00:00:00`. All model fitting, scalers, and thresholds are determined strictly on training data.

## 5. Feature Engineering and Preprocessing

The primary continuous feature set contains six window-level sensor means:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is excluded due to near-duplicate collinearity with `TP3` ($r \approx 0.99999$). State indicators, cluster labels, and contextual failure annotations are strictly excluded from detector feature matrices.

### Standardization

Continuous features are standardized using `StandardScaler`. The scaler is fitted **strictly on the training partition** and applied to the test partition, preventing data leakage.

## 6. Operating-State Analysis

A key research question is whether conditioning anomaly detection on operating states can reduce false alarms caused by normal operational changes.

### 6.1. Rule-defined operating states

Known operating states are derived from `COMP_mean` (mean compressor control signal within a window):

| State      | Rule                   | Train Windows (Share) | Test Windows (Share) | Operational Meaning |
| ---------- | ---------------------- | --------------------: | -------------------: | :------------------ |
| Off        | `COMP_mean == 0`       | 691 (3.72%)           | 2,266 (7.18%)        | Unloaded / Inactive |
| On         | `COMP_mean == 1`       | 12,950 (69.72%)       | 17,885 (56.68%)      | Loaded / Active     |
| Transition | `0 < COMP_mean < 1`    | 4,934 (26.56%)        | 11,405 (36.14%)      | State Transition    |

The shift in state proportions between train and test is documented as an operational pattern shift and will be considered during test evaluation.

### 6.2. Unsupervised operating-state discovery

- **K-Means:** Evaluated across $K=2$ to $6$. $K=2$ achieved the highest Silhouette score (`0.6885`) and serves as the primary geometric baseline, though heavily imbalanced (96.01% vs 3.99%). $K=4$ (`Silhouette = 0.4770`) is retained for sensitivity analysis.
- **Gaussian Mixture Model (GMM):** Evaluated via BIC (decreasing across $K=1$ to $12$, with a strong marginal drop at $K=4$, $\text{BIC} \approx -123,476$). Seed stability confirmed high consistency (ARI $\ge 0.93$ for $K \in [4, 6]$).
- **Agreement:** Descriptive ARI between rule-defined states and K-Means ($K=2$) is `0.1802`. Cluster IDs are treated as arbitrary numerical partitions rather than physical fault labels.

## 7. Anomaly Detection Methods

The primary detector comparison is designed around three methods:

1. **MAD-based Robust Z-Score:** Evaluates univariate feature-level deviations using medians and Median Absolute Deviation (MAD), combined into a robust window-level anomaly score.
2. **Robust Mahalanobis Distance (MCD):** Evaluates multivariate deviations accounting for sensor correlation structures using Minimum Covariance Determinant estimators.
3. **Isolation Forest:** An unsupervised tree ensemble isolating anomalies through randomized recursive partitioning.
4. *(Optional Extension)* **Local Outlier Factor (LOF):** Evaluated if computational resources permit.

## 8. Detection Strategies

Each primary detector is evaluated under three core configurations:

| Strategy                     | Description                                                         |
| ---------------------------- | ------------------------------------------------------------------- |
| Global                       | One detector fitted using the complete training reference set       |
| Known-state conditional      | Separate detectors fitted for rule-defined operating states         |
| Discovered-state conditional | Separate detectors fitted using states discovered by clustering     |

### Conditional fitting safeguards

- State assignments and Air Leak labels are strictly separate from detector fitting.
- Thresholds are calibrated using training scores only.
- **Minimum Support Rule:** A minimum of **200 training windows** is required for a state-specific detector. States with fewer than 200 windows fall back to the global detector of the same method.

## 9. Threshold Calibration and Sensitivity Analysis

Thresholds are estimated strictly from training anomaly scores ($strictly > threshold$):

| Setting                            | Primary value | Sensitivity values | Purpose / Impact |
| ---------------------------------- | ------------- | ------------------ | :--------------- |
| Score threshold percentile         | **99.5th**    | 99th and 99.9th    | Tail calibration |
| Alert grouping gap                 | **10 minutes**| 5 and 15 minutes   | Episode boundary |
| Early-warning horizon              | **60 minutes**| 30 and 120 minutes | Lead-time window |
| Minimum training windows per state | **200**       | Fixed safeguard    | Fallback trigger |

Thresholds are never fitted or adjusted using test data or the four documented Air Leak intervals.

## 10. Evaluation Protocol

The evaluation separates documented real events, synthetic anomalies, and behavior outside documented intervals.

### 10.1. Documented Air Leak periods

Four recorded Air Leak intervals serve as contextual event references:

| Event      | Start            | End              | Overlapping Test Windows |
| ---------- | ---------------- | ---------------- | -----------------------: |
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59 |                      286 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 |                       79 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 |                      571 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 |                       55 |
| **Total**  | —                | —                |                  **991** |

### 10.2. Evaluation metrics

- **Window-Level False Alarm Rate (FAR):** Flagged windows divided by normal-reference test windows (excluding the 991 leak-overlapping windows).
- **Event Recall:** Proportion of documented Air Leak events successfully identified.
- **Event Precision:** Proportion of alert episodes matching documented events.
- **Detection Delay & Lead Time:** Elapsed time from event start to detection, and valid pre-event warnings within the 60-minute horizon.
- **Runtime & Stability:** Fit vs. inference time and seed consistency.

### 10.3. Alert episode grouping

Consecutive anomalous windows within the same segment are merged into alert episodes if their start times are separated by $\le 10$ minutes.

### 10.4. Synthetic anomaly experiments

Evaluated separately from real events using injected anomalies:
- **Leak-like anomaly:** Accelerated pressure drop during unloaded states.
- **Sensor drift:** Gradual artificial degradation of sensor readings.

Evaluated across multiple injection strengths and fixed seeds; reported via Precision, Recall, and F1.

### 10.5. Single-state control experiment

Evaluates whether global vs. conditional performance differences disappear when testing within a single homogeneous operating state.

## 11. Research Questions

1. Does operating-state conditional anomaly detection reduce false alarms compared with global detection?
2. How do rule-defined operating states compare with states discovered by unsupervised clustering?
3. How do MAD-based Robust Z-Score, Robust Mahalanobis distance, and Isolation Forest compare in event-level detection?
4. How sensitive are the results to threshold percentiles, alert grouping, and early-warning horizons?
5. Do conclusions remain consistent across real Air Leak events and synthetic anomalies?
6. What are the computational costs and practical constraints of state-conditional industrial deployment?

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
│   ├── phase-1-delivery-report.md
│   ├── phase-2-delivery-report.md
│   └── phase-3-delivery-report.md
│
├── notebooks/
│   └── metropt3_anomaly_detection.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt

## 13. Tools and Technologies

- **Python 3.10+** — Primary programming environment.
- **Pandas & NumPy** — Vectorized data manipulation and window aggregations.
- **Matplotlib & Seaborn** — Exploratory analysis and publication-grade visualization.
- **Scikit-learn** — Preprocessing, robust covariance estimation (MCD), clustering (K-Means, GMM), and Isolation Forest.
- **Jupyter Notebook** — Reproducible research workflow.
- **Git & GitHub** — Version control and project documentation.

## 14. Project Deliverables

### Completed deliverables

- Exploratory data analysis, sensor correlation audit, and research design.
- Gap-based segmentation and 5-minute temporal windowing (50,131 usable windows).
- Chronological train/test split at `2020-04-18 00:00:00` without boundary leaks.
- Scaled feature matrices fitted strictly on training data.
- Rule-defined and clustering-discovered state assignments.
- Formally specified evaluation protocol (§3.1.5).

### Remaining deliverables (Phase 3 Execution)

- Execution of the 9 primary model/strategy combinations.
- Real Air Leak detection benchmarking and synthetic anomaly tests.
- Threshold, alert-grouping, and lead-time sensitivity analyses.
- Comparative metric tables, visualizations, and runtime audits.
- Final technical report and synthesis of research findings.

## 15. References

1. UCI Machine Learning Repository. *MetroPT-3 Dataset.*  
   [https://archive.ics.uci.edu/dataset/791/metropt+3+dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

2. The MetroPT dataset for predictive maintenance. *Scientific Data*.  
   [https://doi.org/10.1038/s41597-022-01877-3](https://doi.org/10.1038/s41597-022-01877-3)

3. Scikit-learn documentation.  
   [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)

---

**Project milestone:** Phase 1 and Phase 2 are complete. Phase 3 evaluation protocol is fully defined and active; detector execution and comparative benchmarking are currently in progress.
