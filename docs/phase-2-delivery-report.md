# Phase 2 Delivery Report
## MetroPT-3 State-Conditional Unsupervised Anomaly Detection

## 1. Project Overview

Phase 2 focused on developing the preprocessing workflow for the MetroPT-3 air-compressor dataset, constructing fixed-duration analysis windows, preparing a chronological train/test split, and investigating rule-defined and clustering-discovered operating states.

The purpose of this phase was to prepare candidate data representations and operating-state definitions for the conditional anomaly-detection experiments planned for Phase 3. Phase 2 does not establish that any detector performs better than another.

## 2. Work Completed

The Phase 2 analysis in the notebook covered:

- Segmentation of the time series at temporal gaps greater than 60 seconds.
- Aggregation of sensor observations into five-minute windows.
- Calculation of window-level statistics for continuous sensor measurements.
- Filtering windows with fewer than 25 observations.
- Construction of a chronological training and test split at `2020-04-18 00:00:00`.
- Selection and scaling of the six continuous sensor features used in the Phase 3 protocol.
- Definition of rule-based operating states from `COMP_mean`.
- Investigation of operating states discovered using K-Means and Gaussian Mixture Models (GMM).
- Preliminary analysis of cluster stability, cluster sizes, state proportions, and overlap with documented Air Leak periods.
- Examination of rolling operating-state-share monitoring as a supplementary analysis.

The final split and feature checks were revisited and documented in Phase 3. The final audited counts are reported in the Phase 3 Delivery Report.

## 3. Preprocessing and Window Construction

The time series was divided into continuous segments whenever the time difference between consecutive observations exceeded 60 seconds. Within each segment, observations were aggregated into five-minute windows.

For each window, the notebook calculated mean, standard deviation, minimum, and maximum statistics for the sensor variables. Windows containing fewer than 25 observations were marked as unusable and excluded from the usable-window analysis.

The six continuous features carried forward into the Phase 3 protocol are:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` was not included in this feature set because the preliminary analysis identified it as extremely highly correlated with `TP3`, making redundant information a concern. Timestamp fields, operating indicators, cluster labels, and event annotations were not included as continuous anomaly-detector input features.

## 4. Operating-State Definitions

### 4.1 Rule-Defined Operating States

Rule-defined states were initially investigated using compressor-control information, particularly `COMP_mean`. The Phase 3 protocol uses the following categories:

- **Off:** `COMP_mean == 0`
- **On:** `COMP_mean == 1`
- **Transition:** `0 < COMP_mean < 1`

In the final audited training set, these states contained:

| State | Training windows | Percentage of training windows |
|---|---:|---:|
| Off | 691 | 3.72% |
| On | 12,950 | 69.72% |
| Transition | 4,934 | 26.56% |

The small number of Off-state training windows is an important consideration for conditional models. The state proportions also differ between the training and test periods, so results will need to be interpreted with possible operating-pattern changes in mind.

### 4.2 K-Means State Discovery

K-Means clustering was investigated using scaled continuous sensor features.

The notebook compared two- and four-cluster solutions:

- **K-Means, \(K=2\):** Silhouette score of approximately `0.6885`.
- **K-Means, \(K=4\):** Silhouette score of approximately `0.4770`.

The two-cluster solution has the higher Silhouette score and is retained as the stronger geometric baseline. However, the two-cluster assignment is highly imbalanced, with approximately 96% of training windows assigned to one cluster and 4% to the other. This imbalance may limit the reliability of a separate conditional model for the smaller cluster.

The four-cluster solution is retained for comparison and sensitivity analysis. It is not treated as the preferred solution solely because it produces more detailed partitions.

### 4.3 Gaussian Mixture Model State Discovery

GMM configurations with different numbers of components were investigated using BIC and seed-stability analysis.

For the reported GMM comparison:

- BIC decreased substantially as the number of components increased over the examined range.
- The recorded values include approximately `24,735` for \(K=2\), `-34,362` for \(K=3\), and `-123,476` for \(K=4\).
- The notebook reported high seed stability for several configurations, including ARI values of `1.000` for \(K=4\), `0.969` for \(K=5\), and `0.932` for \(K=6\).

Because BIC continued to decrease across the tested configurations, the reported values do not, by themselves, establish a definitive optimal component count. Component sizes, stability, interpretability, and suitability for conditional modelling must also be considered.

One GMM component in the four-component analysis contained 668 training windows, approximately 3.6% of the training data. This small component was flagged as having limited support for a reliable state-specific detector.

### 4.4 Agreement with Rule-Defined States

The notebook calculated an ARI of approximately `0.1802` between the rule-defined states and the K-Means \(K=2\) assignments.

This ARI is descriptive: it indicates limited agreement between these two state representations. It is not used as the primary criterion for choosing a clustering configuration, and cluster identifiers are not interpreted as physical fault labels.

## 5. Preliminary Air Leak and State-Share Analysis

The notebook examined the overlap between test windows and the four documented Air Leak intervals. In the final Phase 3 audit, the four intervals overlapped 991 test windows:

| Event | Overlapping test windows |
|---|---:|
| Air Leak 1 | 286 |
| Air Leak 2 | 79 |
| Air Leak 3 | 571 |
| Air Leak 4 | 55 |
| **Total** | **991** |

These counts describe temporal overlap only; they are not anomaly-detection results.

A preliminary analysis found that a GMM cluster was strongly associated with windows overlapping the documented Air Leak periods. This is treated as an observed association, not as evidence of validated detection performance. The cluster labels and Air Leak annotations are not anomaly-detector input features.

The notebook also found that the previously examined GMM state-share threshold of `1.0`, under the rule `share > threshold`, produced no test alerts. This configuration is therefore not considered a successful monitoring result. The share definition, rolling-window method, and threshold procedure require further review before state-share monitoring can be evaluated.

## 6. Limitations and Interpretation

The Phase 2 state-discovery results have several limitations:

- Rule-defined states depend on the selected control-signal definitions.
- The Off state and some discovered clusters contain relatively few training windows.
- K-Means Silhouette scores favour two clusters, but the resulting cluster sizes are highly imbalanced.
- GMM BIC decreased across the tested range and did not, by itself, resolve the final component count.
- Cluster stability and agreement with rule-defined states do not establish that clusters correspond to physically meaningful operating modes.
- Overlap between a cluster and a documented Air Leak interval does not establish anomaly-detection performance.
- The documented Air Leak intervals are contextual annotations and do not provide complete ground-truth labels for every window.

## 7. Work Not Yet Completed

The following activities were not completed in Phase 2 and remain part of Phase 3:

- Implementation and evaluation of the MAD Robust Z-Score detector.
- Implementation and evaluation of Robust Mahalanobis distance using MCD.
- Implementation and evaluation of Isolation Forest.
- Comparison of global, known-state conditional, and discovered-state conditional detectors.
- Final threshold sensitivity analysis.
- Event-level evaluation of the four documented Air Leak periods using a predefined alarm-matching rule.
- Synthetic anomaly experiments and control experiments.
- Final evaluation of operating-state-share monitoring and the proposed hybrid strategy.
- Final conclusions about false alarms, event detection, and the research question.

No detector superiority or final performance metric is claimed in this report.

## 8. Review Point and Current Status

Phase 2 produced the windowed dataset, candidate feature representation, rule-defined operating states, and exploratory clustering results required to define the Phase 3 protocol.

The final audited split, feature set, state definitions, and evaluation rules are documented in the Phase 3 notebook. The next step is to implement and validate the anomaly-detection models under the agreed training-only fitting and threshold procedures.

**Phase 2:** Preprocessing, window construction, and candidate operating-state analysis completed.

**Next phase:** Implement and evaluate the global and state-conditional anomaly detectors.

**Final detection evaluation:** Not yet completed.
