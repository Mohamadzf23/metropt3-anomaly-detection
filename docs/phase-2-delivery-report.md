# Phase 2 Delivery Report — Preprocessing, Feature Engineering, and Operating-State Analysis

**Project:** MetroPT-3 Unsupervised Anomaly Detection  
**Evidence basis:** the saved outputs and source cells in `metropt3_anomaly_detection(20261028-231014).ipynb`  
**Status:** preprocessing and state-discovery results documented; two notebook consistency items remain open and are explicitly recorded below.

---

## 1. Objective and scope

Phase 2 converts the raw, irregularly sampled MetroPT-3 time series into five-minute window-level observations suitable for unsupervised anomaly detection. It documents temporal segmentation, window quality, feature construction, the chronological train/test split, and both rule-based and clustering-derived operating-state representations.

This phase does not establish that any cluster is a verified physical compressor state, nor does it make anomaly-detection performance claims. Those are assessed separately in Phase 3.

## 2. Temporal segmentation

The raw dataset contains **1,516,948 rows**. Timestamps are unique and sorted. A gap greater than **60 seconds** is treated as a temporal discontinuity and starts a new segment.

| Diagnostic | Result |
|---|---:|
| Rows | 1,516,948 |
| Gaps greater than 60 seconds | 331 |
| Continuous segments | 332 |
| Segments spanning at least five minutes | 293 |
| Segments shorter than five minutes | 39 |

The largest gaps include 172,918 seconds (about 48 hours), 130,476 seconds, and 100,981 seconds. Segmentation prevents a five-minute aggregate from bridging long periods with no observations. Segment IDs are retained as metadata for window construction and later episode logic.

Within segments, sampling is close to ten seconds: median **10 s**, mean **9.985 s**, 99th percentile **12 s**, and maximum **30 s**. There are 32 within-segment intervals longer than 15 seconds and none longer than 30 seconds in the saved diagnostic output.

## 3. Five-minute window construction and quality

The windowing step aggregates the sensor channels within five-minute intervals while preserving `segment_id`, window start/end times, and observation counts.

| Window-quality measure | Result |
|---|---:|
| Aggregated windows before quality filtering | 50,584 |
| Low-coverage windows | 453 |
| Usable windows retained | 50,131 |
| Retained percentage | 99.10% |
| Minimum observations in a usable window | 25 |
| Median observations per usable window | 30 |
| Maximum observations in a usable window | 31 |
| Missing feature values among usable windows | 0 |

A window is considered usable when it contains at least 25 observations. The 453 low-coverage windows contain between 1 and 24 observations; the usable set contains 50,131 windows and no missing feature values in the saved output. Temporal coverage among all windows has mean **0.9648** and median **0.9600**. The minimum coverage is zero, which supports retaining an explicit usability check rather than assuming that every timestamp bin is well observed.

The 14 raw sensor channels used for aggregation are `TP2`, `TP3`, `H1`, `DV_pressure`, `Reservoirs`, `Oil_temperature`, `Motor_current`, `COMP`, `DV_eletric`, `Towers`, `MPG`, `LPS`, `Pressure_switch`, `Oil_level`, and `Caudal_impulses`. Window-level features include mean, standard deviation, minimum, and maximum for these channels, yielding **56 candidate sensor features**.

## 4. Chronological train/test split

The documented split boundary is **2020-04-18 00:00:00**. The canonical saved split output reports:

| Split | Windows | Start | End |
|---|---:|---|---|
| Training | 18,575 | 2020-02-01 00:00:00 | 2020-04-17 23:58:50 |
| Test | 31,556 | 2020-04-18 00:03:50 | 2020-09-01 03:57:24 |
| Excluded in canonical split output | 0 | — | — |
| Total usable input windows | 50,131 | — | — |

The split is chronological and the train/test feature matrices have shapes `(18575, 56)` and `(31556, 56)`. The selected six-feature matrix used for the main anomaly-detection experiments has no missing or infinite values. Preprocessing transformations, clusterers, detectors, and score thresholds are intended to be fitted/calibrated on training data only.

### Split-boundary consistency item

The notebook also contains an earlier diagnostic that identifies **one five-minute window** spanning the boundary (`2020-04-17 23:58:50` to `2020-04-18 00:03:50`). Other cells report zero excluded windows and list that interval differently across metadata snapshots. The totals 18,575 + 31,556 equal 50,131, but the saved outputs are not fully consistent about the crossing window. This report therefore records the canonical split counts while leaving the crossing-window reconciliation as an explicit finalization check; the notebook should not be described as having passed a clean-kernel audit until this is resolved.

## 5. Feature engineering for anomaly detection

The common six-feature input set is:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

Each is the mean value over a five-minute window. The feature set is used consistently for global and conditional anomaly detectors and for operating-state discovery. State labels and recorded event annotations are metadata, not detector input features.

A `StandardScaler` is fitted on training data and then applied unchanged to test data. The selected features are present in both splits and have no missing values. No imputation is required for this six-feature matrix in the saved run.

## 6. Rule-based operating-state definitions

The notebook contains two related state-labeling schemes at different stages. They should not be conflated.

### 6.1 Exploratory four-state profile in Phase 2

An exploratory state profile combines compressor-control behavior and motor-current behavior to distinguish low-current operation, higher-current operation, transitional behavior, and an inactive-control/high-current pattern. The saved exploratory training counts are:

| Exploratory state | Training windows | Share |
|---|---:|---:|
| `COMP_active_low_current` | 8,782 | 47.28% |
| `Transitional` | 4,934 | 26.56% |
| `COMP_active_higher_current` | 4,168 | 22.44% |
| `COMP_inactive_high_current` | 691 | 3.72% |
| **Total** | **18,575** | **100%** |

The rare `COMP_inactive_high_current` group contains 691 training windows (3.72%), so state-specific estimates for that group require caution.

### 6.2 Three-state rule used in the final Phase 3 pipeline

The final Phase 3 state-size output uses the simpler control-signal rule based on `COMP_mean`:

| State | Rule | Train windows | Train share | Test windows | Test share |
|---|---|---:|---:|---:|---:|
| `COMP_mean = 0` | Control signal off throughout the window | 691 | 3.72% | 2,266 | 7.18% |
| `COMP_mean = 1` | Control signal on throughout the window | 12,950 | 69.72% | 17,885 | 56.68% |
| `Transitional` | `0 < COMP_mean < 1` | 4,934 | 26.56% | 11,405 | 36.14% |
| **Total** | | **18,575** | **100%** | **31,556** | **100%** |

These labels describe the control signal within each window; `COMP_mean = 1` should not be interpreted as a direct measurement of compressor load. The train/test proportions differ, especially for the fully-on and transitional states. This shift matters because conditional detectors estimate a reference distribution separately for each state.

The four-state exploratory profile and three-state final Phase 3 rule are different definitions. The report and thesis should state which one is used in each experiment and avoid presenting the tables as if they were the same labeling scheme.

## 7. Unsupervised operating-state discovery

K-Means and Gaussian Mixture Models were fitted to the six standardized continuous sensor means. Scaling is based on training data. Candidate cluster counts were assessed using training-side criteria such as silhouette score, cluster/component sizes, stability across seeds, and BIC for GMM where applicable. Rule-based labels were not used as the target for fitting the clusterers.

### K-Means candidates

The saved diagnostic reports a sampled Silhouette score of **0.6885 for K-Means k=2** and **0.4770 for k=4**. However, k=2 is highly imbalanced: 96.01% of training windows fall in one cluster and 3.99% in the other. The higher silhouette value alone does not establish that k=2 is the better conditional-monitoring representation.

The final state counts are:

| Model | Train state counts | Test state counts |
|---|---|---|
| K-Means k=2 | 17,834 / 741 | 29,295 / 2,261 |
| K-Means k=4 | 10,239 / 4,690 / 679 / 2,967 | 12,138 / 10,597 / 1,493 / 7,328 |
| GMM k=4 | 8,651 / 4,843 / 4,413 / 668 | 9,119 / 10,679 / 9,633 / 2,125 |

The ordering of cluster IDs is model-specific; cluster ID 0 in one method does not have the same meaning as cluster ID 0 in another method.

### Train/test distribution shift

The final state-distribution comparison reports total variation distance (TVD) in percentage points:

| State representation | Train/test TVD | Largest single-state share change |
|---|---:|---:|
| GMM k=4 | 17.68 pp | 17.68 pp |
| K-Means k=4 | 16.66 pp | 16.66 pp |
| Known-state (three-state rule) | 13.04 pp | 13.04 pp |
| K-Means k=2 | 3.18 pp | 3.18 pp |

The lower TVD for K-Means k=2 must be interpreted alongside its severe cluster imbalance. A more stable proportion distribution does not by itself imply more useful anomaly detection.

## 8. Phase 2 conclusions

1. Temporal segmentation identified 331 long gaps and divided the raw data into 332 continuous segments.
2. Five-minute aggregation generated 50,584 candidate windows; 50,131 met the coverage rule and were retained.
3. The selected six mean features are complete in both the chronological training and test sets and are scaled using training-fitted parameters.
4. Rule-based states and unsupervised clusters provide alternative ways to represent operating conditions, but their definitions and state counts differ.
5. Train/test state-distribution shift is present for the known-state and four-cluster representations. This is a relevant context for Phase 3 conditional thresholds.
6. The saved outputs still require reconciliation of the one boundary-crossing window and a clean-kernel execution before reproducibility can be claimed.

## 9. Handoff to Phase 3

Phase 3 uses the six-feature window matrix to compare global, known-state conditional, and clustering-derived conditional anomaly detection. Thresholds are calibrated from training scores; the test period is used for evaluation. Recorded Air Leak events and synthetic counterfactuals are reported separately. Outside-event alerts are not automatically treated as verified false positives because windows outside the four documented intervals are not independently labeled normal.

---

## Final-notebook alignment note (added after Phase 3 final analysis)

This Phase 2 report is a historical record of preprocessing and state discovery; it should not be read as the final detector comparison. The final analysis section of `metropt3_anomaly_detection.ipynb` selects **GMM_k5** for the clustering-based conditional comparison and includes **LOF** among the four final detector families. Earlier Phase 2/Phase 3 outputs for K-Means k=2/k=4 and GMM k=4 remain exploratory/intermediate results.

The canonical saved split remains 18,575 training windows and 31,556 test windows. Earlier boundary-crossing diagnostics must be reconciled in a clean-kernel rerun before claiming full reproducibility. See `notebook-audit-report.md` for the final review findings.
