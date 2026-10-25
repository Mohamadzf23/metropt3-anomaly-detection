# Phase 3 Delivery Report
## MetroPT-3 State-Conditional Unsupervised Anomaly Detection

## 1. Project Overview

Phase 3 investigates whether conditioning unsupervised anomaly detection on the compressor’s operating state changes false-alarm behaviour and event detection in the MetroPT-3 dataset.

The main comparison is between:

1. **Global detection:** one detector trained on the full normal training population.
2. **Known-state conditional detection:** separate detectors or scoring procedures for rule-defined operating states.
3. **Discovered-state conditional detection:** separate detectors or scoring procedures for states obtained through clustering.

A supplementary hybrid strategy combines conditional anomaly detection with monitoring of operating-state proportions.

The study does not assume that conditioning is superior. Its effectiveness will be assessed using a predefined evaluation protocol, including false alarms, event detection, detection delay, lead time, stability, and runtime.

## 2. Work Completed

The Phase 3 work currently completed in the notebook includes:

- Audit of the chronological training/test split.
- Validation of the five-minute window intervals and boundary handling.
- Finalization and validation of the six continuous input features.
- Training-only fitting of the feature scaler.
- Definition and measurement of rule-based operating states.
- Evaluation of candidate K-Means and GMM state representations.
- Documentation of clustering stability, component sizes, and agreement with rule-defined states.
- Definition of window-level and event-level evaluation metrics.
- Definition of alert-episode construction and event matching.
- Definition of the permitted lead-time horizon.
- Definition of training-only threshold estimation.
- Definition of the minimum sample requirement and fallback procedure for conditional detectors.

The anomaly detectors themselves have not yet been fitted and evaluated in the notebook. Therefore, this report does not include final FAR, event precision, event recall, detection-delay, lead-time, or runtime results.

## 3. Temporal Split Audit

The final audited dataset contains 50,131 usable five-minute windows. The chronological split is defined at `2020-04-18 00:00:00`.

| Dataset partition | Number of windows | Time range |
|---|---:|---|
| Training | 18,575 | `2020-02-01 00:00:00` to `2020-04-17 23:58:50` |
| Test | 31,556 | `2020-04-18 00:03:50` to `2020-09-01 03:57:24` |
| Excluded boundary-crossing windows | 0 | None |
| **Total usable windows** | **50,131** | — |

The audit verified that:

- All retained windows have the expected five-minute duration.
- No retained window crosses the train/test boundary.
- The final training window ends before the first test window begins.
- The windows are chronologically ordered.
- The training and test partitions do not overlap in time.

The final audited counts differ from the earlier provisional split counts recorded during Phase 2. The counts in this report are the final values after the Phase 3 split audit.

## 4. Features and Preprocessing

The anomaly-detection feature set contains six continuous five-minute window features:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

The notebook validated that these matrices contain no missing or infinite values in the audited data. `StandardScaler` was fitted on the training data only and then applied to the test data.

Operating-state labels, timestamps, and Air Leak annotations are used for grouping or evaluation, not as anomaly-detector input features. Event annotations are not used to fit detectors, select states, or estimate thresholds.

## 5. Operating-State Representations

### 5.1 Known States

Known operating states are defined from `COMP_mean`:

- **Off:** `COMP_mean == 0`
- **On:** `COMP_mean == 1`
- **Transition:** `0 < COMP_mean < 1`

Training-state counts are:

| State | Training windows | Share |
|---|---:|---:|
| Off | 691 | 3.72% |
| On | 12,950 | 69.72% |
| Transition | 4,934 | 26.56% |

Test-state counts are:

| State | Test windows | Share |
|---|---:|---:|
| Off | 2,266 | 7.18% |
| On | 17,885 | 56.68% |
| Transition | 11,405 | 36.14% |

The difference between training and test proportions is documented as a potential operating-pattern shift. It is not, by itself, treated as evidence of anomalous behaviour.

### 5.2 Discovered States

K-Means and GMM are considered as alternative state-discovery methods.

The K-Means comparison produced:

- \(K=2\): Silhouette score `0.6885`, with a highly imbalanced assignment of approximately 96.01% and 3.99%.
- \(K=4\): Silhouette score `0.4770`.

The two-cluster solution has the stronger Silhouette score and is retained as the initial geometric baseline. The four-cluster solution is retained for comparison and sensitivity analysis. The Silhouette result alone does not establish which configuration is best for conditional anomaly detection.

For GMM, the notebook reported BIC values of approximately `24,735` for \(K=2\), `-34,362` for \(K=3\), and `-123,476` for \(K=4\). The BIC trend over the tested values does not establish a definitive component count by itself. Seed-stability results were also examined; the reported ARI values include `1.000` for \(K=4\), `0.969` for \(K=5\), and `0.932` for \(K=6\).

A four-component GMM state contained 668 training windows, approximately 3.6% of the training set. This is below the protocol’s minimum support for fitting a separate conditional detector and will therefore require the documented fallback procedure.

The ARI between rule-defined states and K-Means \(K=2\) assignments is `0.1802`. This value is descriptive and was not used to select the clustering model.

## 6. Evaluation Protocol

### 6.1 Window-Level Metrics

The planned window-level metric is the False Alarm Rate (FAR), calculated as the proportion of normal-reference test windows flagged as anomalous.

For this analysis, test windows overlapping any of the four documented Air Leak intervals are excluded from the normal reference set. Because observation-level ground-truth labels are unavailable, this is reported as a recorded-event-based estimate rather than a fully ground-truth-validated false-alarm rate.

### 6.2 Event-Level Metrics

For the four documented Air Leak events, the protocol defines:

- **Event Recall:** the proportion of documented events detected.
- **Event Precision:** the proportion of alert episodes that match a documented event.
- **Detection Delay:** elapsed time from event start to the first valid alert after the event starts.
- **Lead Time:** elapsed time between a valid pre-event alert and the event start.
- **Runtime:** fitting time and inference time, recorded separately.

The four event intervals overlap 991 test windows in total:

| Event | Overlapping test windows |
|---|---:|
| Air Leak 1 | 286 |
| Air Leak 2 | 79 |
| Air Leak 3 | 571 |
| Air Leak 4 | 55 |
| **Total** | **991** |

These are overlap counts, not detector results.

### 6.3 Alert Episodes and Matching

Consecutive anomalous windows are grouped into an alert episode when they belong to the same temporal segment and the gap between consecutive alert-window starts is no more than 10 minutes.

Sensitivity checks are planned with alternative maximum gaps of 5 and 15 minutes. An alert episode matches an Air Leak event when their time intervals overlap.

### 6.4 Lead-Time Horizon

The primary permitted lead-time horizon is 60 minutes before an event begins. Sensitivity analyses are planned at 30 and 120 minutes.

### 6.5 Thresholds and Score-to-Alert Rule

Thresholds are estimated using training anomaly scores only. The primary threshold is the 99.5th percentile, with 99th and 99.9th percentiles retained for sensitivity analysis.

For global models, the threshold is estimated from training scores across the training population. For conditional models, thresholds are estimated separately for each state or cluster when there are enough training observations.

A test window is flagged when its anomaly score is strictly greater than the applicable threshold.

### 6.6 Minimum State Support and Fallback

A conditional detector requires at least 200 training windows in its state. If a state has fewer than 200 training windows, the protocol falls back to the global detector of the same algorithm. Any fitting failure will be recorded explicitly.

## 7. Planned Anomaly Detection Models

The three primary algorithms are:

1. **MAD Robust Z-Score:** robust feature-level deviation scores based on medians and median absolute deviations, combined into a documented window-level score.
2. **Robust Mahalanobis Distance using MCD:** multivariate robust distances estimated from training data.
3. **Isolation Forest:** an unsupervised detector fitted on training data, with anomaly scores oriented consistently across configurations.

Each algorithm is planned for the global, known-state conditional, and discovered-state conditional strategies. This defines nine primary algorithm/strategy combinations before sensitivity analyses.

## 8. Work Not Yet Completed

At the current notebook checkpoint, the following work remains:

- Fitting and validating the MAD Robust Z-Score detector.
- Fitting and validating Robust Mahalanobis models using MCD.
- Fitting and validating Isolation Forest models.
- Producing anomaly scores and applying the predefined thresholds.
- Computing the test alert counts and FAR for each configuration.
- Evaluating event recall, event precision, detection delay, and lead time.
- Running threshold, model, state-size, and alert-stability sensitivity analyses.
- Running synthetic within-state sensor-drift and pseudo-Air-Leak experiments.
- Evaluating operating-state-share monitoring and the hybrid strategy under the reviewed protocol.
- Preparing the final comparison tables, plots, conclusions, and technical report.

No final detector results or claim of superiority is reported at this stage.

## 9. Limitations and Interpretation

The planned evaluation has several limitations:

- Only four documented Air Leak events are available.
- Recorded event intervals may not identify the exact physical fault onset or every anomalous observation.
- Windows outside documented intervals cannot automatically be assumed to be fully normal.
- Conditional models may be unreliable for states with insufficient training data.
- The train/test operating-state proportions differ.
- Clustering results depend on feature selection, scaling, algorithm, and cluster/component count.
- Synthetic anomalies are controlled tests and are not equivalent to real Air Leak events.
- Threshold and event-construction choices can affect reported performance.

These limitations will be considered when interpreting the final results.

## 10. Current Status and Next Steps

Phase 3.1 has established and documented the split audit, feature set, operating-state representations, metrics, alert-episode rule, lead-time horizon, threshold procedure, and minimum state-support rule.

The next step is to implement the MAD Robust Z-Score detector first, validate its outputs, and then implement Robust Mahalanobis distance and Isolation Forest under the same protocol. Subsequent stages will compare the models and strategies on real Air Leak events and controlled synthetic anomalies.

**Phase 3.1:** Evaluation protocol and split audit documented.

**Phase 3.2 onward:** Detector implementation and evaluation remain in progress.

**Final research conclusion:** Not yet available.
