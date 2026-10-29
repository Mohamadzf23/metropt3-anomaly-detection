# Research Proposal: State-Conditional Unsupervised Anomaly Detection in MetroPT-3

## 1. Problem Statement

Industrial sensor measurements depend on the operating condition of the monitored equipment. A pattern that is unusual in one operating state may be expected in another. A global anomaly detector can therefore flag legitimate operating changes, while a conditional detector may use a more state-specific reference distribution. Conditional models can also become less stable when a state has too few training windows or when state assignments change over time.

This study investigates how operating-state conditioning affects unsupervised anomaly detection in the MetroPT-3 air-compressor dataset. It compares a global detector, detectors conditioned on rule-defined operating states, and detectors conditioned on states discovered through clustering. A hybrid configuration additionally combines conditional alerts with rolling operating-state-share monitoring.

The research direction reflects the current project scope. It does not assume that conditional detection will outperform global detection; that question is evaluated empirically.

## 2. Research Objectives

- To what extent does conditioning unsupervised anomaly detection on operating states affect anomaly detection performance compared with global anomaly detection in the MetroPT-3 air-compressor dataset?
- Build a reproducible workflow for temporal segmentation, five-minute window aggregation, and feature construction.
- Define rule-based operating states using compressor-control information and document the assumptions behind those labels.
- Discover alternative operating-state representations using K-Means and Gaussian Mixture Models (GMM), with clustering fitted on training data only.
- Compare global, known-state conditional, and discovered-state conditional anomaly detection using a common chronological test period.
- Evaluate alert burden, recorded-event coverage, detection timing, alert episodes, runtime, threshold sensitivity, and model/state sensitivity.
- Test detector responses to controlled synthetic sensor perturbations and a separate operating-state-share counterfactual.
- Assess agreement between rule-defined and discovered states descriptively, without treating agreement as proof that either representation is physically correct.
- Document limitations caused by incomplete anomaly labels, a small number of recorded events, and synthetic test assumptions.

## 3. Research Questions

1. How do global, known-state conditional, and discovered-state conditional detection differ in the windows and recorded events they flag?
2. How closely do rule-defined and clustering-discovered operating states agree under a descriptive clustering-agreement measure such as Adjusted Rand Index (ARI)?
3. How do the strategies compare in alert burden, recorded-event coverage, detection delay, lead time, and computational cost?
4. Which of the four documented Air Leak events are detected under the specified event-matching protocol?
5. How do the detectors respond to controlled pressure perturbations at different magnitudes and durations?
6. Does a state-share monitor flag a deliberately constructed change in operating-state proportions, and how should that result be distinguished from a physical sensor-anomaly experiment?
7. How sensitive are conclusions to thresholds, state representations, and reasonable model settings?

The central question remains whether state conditioning changes alert burden and event detection compared with global detection, and whether known or discovered states lead to different trade-offs. Outside-event alerts are treated as a descriptive measure, not automatically as verified false positives.

## 4. Dataset and Preliminary Findings

The study uses the MetroPT-3 dataset from the UCI Machine Learning Repository. Initial inspection identified **1,516,948 records and 17 columns**, spanning 1 February 2020 through 1 September 2020. The initial data-quality investigation found no missing raw fields, invalid timestamps, duplicate timestamps, exact duplicate records, infinite numeric values, or constant numeric columns in the inspected dataset. Sampling is approximately ten seconds at the median, but substantial temporal gaps occur.

Exploratory analysis found an extremely strong relationship between `TP3` and `Reservoirs` (approximately 0.99999 correlation). `Reservoirs` was therefore excluded from the primary continuous feature set to reduce near-duplicate information. The relationship between `TP2` and `H1` varies across the documented Air Leak intervals. A single global cutoff on `DV_pressure` did not adequately characterize all documented events.

These findings motivate temporal segmentation, fixed-window feature construction, and comparisons across operating conditions. They do not establish in advance that a particular detector or strategy is superior.

**Dataset source:** [UCI MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

**Dataset paper:** [The MetroPT dataset for predictive maintenance, *Scientific Data*](https://doi.org/10.1038/s41597-022-01877-3)

## 5. Temporal Preprocessing and Feature Engineering

The implemented preprocessing workflow sorts observations by timestamp and divides the series into continuous segments at temporal gaps exceeding **60 seconds**. Five-minute windows are aggregated within each segment so that windows do not span long periods without observations.

For each window, the workflow computes descriptive statistics (mean, standard deviation, minimum, and maximum) for sensor measurements, along with window boundaries and observation/coverage metadata. The primary anomaly-detection input uses six continuous mean features:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is excluded from this primary feature set because of its near-duplicate relationship with `TP3`. Timestamp, index-like columns, event labels, and operating-state metadata are not used as continuous detector inputs. The selected six-feature matrix was checked for missing and infinite values. Where scaling is required, `StandardScaler` is fitted on training data only and then applied unchanged to the test data.

Window coverage is retained as diagnostic metadata. Low-coverage windows occur at segment boundaries, and some overlap a documented event; therefore, low coverage is not silently equated with an anomaly or automatically removed without sensitivity analysis.

## 6. Chronological Train/Test Split

The canonical split boundary is **18 April 2020 at 00:00:00**. Windows ending before the boundary belong to training; windows starting at or after the boundary belong to test. The current Phase 3 split audit reports:

| Split | Five-minute windows |
|---|---:|
| Training | 18,575 |
| Test | 31,556 |
| Excluded at split | 0 |
| Total usable windows | 50,131 |

The last training window ends at `2020-04-17 23:58:50`; the first test window starts at `2020-04-18 00:03:50`. The current audit reports no window crossing the split boundary. Because earlier intermediate notebook outputs used different counts, these canonical counts must be reconfirmed during the final clean-kernel run before delivery.

The split is intended to prevent future observations from influencing model fitting, data-dependent transformations, clustering, or threshold calibration. All reported counts and results must be generated from the same canonical split.

## 7. Operating-State Modelling

### 7.1 Rule-defined states

The current Phase 3 implementation defines rule-based operating states from `COMP_mean`, the fraction of active compressor-control samples in each five-minute window:

- **Off:** `COMP_mean == 0`.
- **On:** `COMP_mean == 1`.
- **Transition:** `0 < COMP_mean < 1`.

These labels describe the control signal, not verified physical load states. The separate Phase 2 exploratory analysis also considered motor-current-based categories; those labels should not be silently substituted for the three-state definition used by the Phase 3 evaluation. The final notebook and report must clearly distinguish these state schemes if both are retained.

The Phase 3 state-distribution output reports the following proportions:

| State | Training windows | Training (%) | Test windows | Test (%) |
|---|---:|---:|---:|---:|
| Off | 691 | 3.72 | 2,266 | 7.18 |
| On | 12,950 | 69.72 | 17,885 | 56.68 |
| Transition | 4,934 | 26.56 | 11,405 | 36.14 |
| **Total** | **18,575** | **100.00** | **31,556** | **100.00** |

The different proportions indicate a change in the distribution of rule-defined states between the training and test periods. They do not, by themselves, prove a physical fault or a failure of the state rules.

### 7.2 Discovered states

The project evaluates three clustering configurations separately:

- K-Means with two clusters (`KMeans_k2`).
- K-Means with four clusters (`KMeans_k4`).
- A four-component Gaussian Mixture Model (`GMM_k4`).

Clustering uses the six selected continuous features. The scaler and clustering models are fitted on training data only, then applied to test data without refitting. Cluster count and suitability are considered using unsupervised criteria, cluster balance, and stability; a high Silhouette score alone is not sufficient evidence that a state partition is suitable for conditional anomaly detection.

### 7.3 State agreement

ARI is used as a descriptive measure of agreement between rule-defined and discovered assignments. In the current notebook output, the reported ARI values are:

| Clustering configuration | Train ARI | Test ARI |
|---|---:|---:|
| K-Means, 2 clusters | 0.1802 | 0.2177 |
| K-Means, 4 clusters | 0.3842 | 0.3098 |
| GMM, 4 components | 0.5471 | 0.5785 |

These values describe agreement with the rule-defined labels under the current feature and state definitions. They do not establish that one clustering solution is objectively correct or that it provides better anomaly detection.

## 8. Anomaly Detection Methods and Configurations

The primary detector families implemented in the quantitative comparisons are:

### 8.1 Robust Z-Score based on MAD

The MAD-based detector uses robust feature-wise reference values and scales to identify unusually large deviations. The implementation must handle near-zero MAD values explicitly and document how feature-wise deviations are aggregated into a window-level score.

### 8.2 Robust Mahalanobis Distance using MCD

The robust Mahalanobis detector uses Minimum Covariance Determinant (MCD) estimates to score multivariate deviations while accounting for covariance among selected features. Its suitability depends on sample size, covariance stability, and computational cost.

### 8.3 Isolation Forest

Isolation Forest produces an unsupervised anomaly score based on how readily observations can be isolated. Its settings and random seed are documented, and the same fitted model is used for the corresponding test scoring.

### 8.4 Detection strategies

The strategy comparison includes:

1. **Global:** one detector is applied across the test population.
2. **Known-state conditional:** detector scoring and thresholds are conditioned on rule-defined operating states.
3. **KMeans_k2 conditional:** separate conditional scores for states discovered by two-cluster K-Means.
4. **KMeans_k4 conditional:** separate conditional scores for states discovered by four-cluster K-Means.
5. **GMM_k4 conditional:** separate conditional scores for states discovered by a four-component GMM.
6. **Hybrid (1h state share):** known-state conditional alerts combined with a rolling state-share rule using a one-hour window.
7. **Hybrid (2h state share):** known-state conditional alerts combined with a rolling state-share rule using a two-hour window.

The core detector comparison uses MAD, Robust Mahalanobis, and Isolation Forest. LOF is not included in quantitative conclusions unless its scoring, thresholding, and evaluation pipeline has been executed and validated end to end.

## 9. Threshold Calibration and Alert Episodes

The evaluation protocol estimates anomaly-score thresholds from training scores only and preserves them during test evaluation. The notebook documents the **99.5th percentile** as the primary training-score threshold and the 99th and 99.9th percentiles as sensitivity settings. For conditional models, thresholds are state-specific when the state has sufficient training observations; the minimum sample rule and any fallback behavior must be applied consistently and documented.

A window is flagged when its anomaly score is strictly greater than the applicable threshold. Consecutive alerts are grouped into episodes using the same documented temporal rule, including segment identity and the maximum permitted gap between alert-window starts. The final episode rule and its exact implementation must remain aligned in the code, result tables, and report.

For hybrid strategies, the rolling operating-state-share component is intended to identify sustained changes in the proportion of a designated state. Its threshold and comparison operator must be validated against the actual rolling-share distribution and the generated alert masks. A threshold at the maximum possible share can produce no alerts under a strict `>` rule; this edge case must not be overlooked when interpreting Hybrid results.

## 10. Evaluation Protocol

### 10.1 Alert burden outside recorded events

The project reports the number and rate of alert windows outside the four recorded Air Leak intervals, together with alert episodes. These are descriptive outside-event measures. They are **not verified false-positive rates**, because all windows outside the recorded intervals have not been independently labelled as normal and may contain unrecorded anomalies.

A formal False Alarm Rate requires a defensible normal reference set and a consistent denominator. If such labels are unavailable, the report must use terms such as *outside-event alert rate* or *outside-event alert burden*, rather than presenting the value as a verified FAR.

### 10.2 Documented Air Leak events

The four recorded intervals used for event-level evaluation are:

| Event | Start | End |
|---|---|---|
| Air Leak 1 | 2020-04-18 00:00:00 | 2020-04-18 23:59:59 |
| Air Leak 2 | 2020-05-29 23:30:00 | 2020-05-30 06:00:00 |
| Air Leak 3 | 2020-06-05 10:00:00 | 2020-06-07 14:30:00 |
| Air Leak 4 | 2020-07-15 14:30:00 | 2020-07-15 19:00:00 |

Each event is assessed separately under the predefined event-matching rule. Detection delay is calculated from the event start to the first valid alert at or after the event start. Lead time is reported only for qualifying pre-event alerts within the permitted **60-minute primary horizon**; 30-minute and 120-minute horizons are documented as sensitivity settings. Event-level coverage, detection delay, and lead time are reported separately. With only four documented events, aggregate percentages and average timings are sensitive to individual cases.

### 10.3 Synthetic anomaly experiments

The notebook includes separate controlled experiments, which must not be confused with confirmed real-world fault detection:

- **Synthetic pseudo-Air-Leak:** reduce `TP2_mean` by `0.5` original feature units for six consecutive five-minute windows, beginning at `2020-05-20 12:03:41`. The original test matrix is preserved and existing fitted detectors and thresholds are reused.
- **Magnitude sensitivity:** evaluate pressure-drop magnitudes of `0.3`, `0.5`, and `0.7`.
- **Duration sensitivity:** evaluate 15-, 30-, and 45-minute perturbations.
- **Operating-state-share counterfactual:** alter state-indicator metadata in a separate copy while leaving the sensor matrix unchanged, to test the behavior of the rolling-share rule.

For synthetic sensor tests, pre-existing alerts are distinguished from new alerts attributable to the perturbation. The current output shows detector-dependent behavior: the global Isolation Forest already flags the six affected windows before the perturbation, while the fixed-state conditional Robust Mahalanobis detector produces three additional alerts after the pressure drop. The state-share counterfactual is a metadata-level rule test, not a physical sensor simulation.

Synthetic precision, recall, and F1 depend on treating the injected interval as positive and all other windows as negative. Because unlabelled anomalies may exist elsewhere in the test set, these metrics describe the controlled experiment and must not be presented as real-world precision or recall.

### 10.4 Single-state control experiment

A fixed-state control compares unchanged control windows with the synthetic pressure-injection windows under existing conditional detectors. The aim is to examine how scores change when the state representation is held fixed. This experiment is limited to the selected state, windows, sensor perturbation, and fitted models; it does not establish general behavior across all operating conditions.

### 10.5 Runtime and sensitivity

Runtime is measured separately for scoring/inference and, where valid measurements exist, fitting. Parameter, threshold, state, and injection sensitivity results are reported separately from the primary real-event evaluation. A runtime comparison is only considered complete when the same workload and timing definitions are used across methods; missing fit-time measurements must be stated rather than inferred.

## 11. Reproducibility and Leakage Prevention

The implementation is designed to preserve the chronological split and avoid test leakage:

- Fit scaling and clustering on training data only.
- Estimate detector thresholds from training scores only.
- Do not use the four test-period event outcomes to select thresholds or cluster counts.
- Preserve the original test matrix when running synthetic perturbations; evaluate altered copies separately.
- Record model parameters, random seeds, thresholds, feature definitions, event intervals, and episode rules.
- Keep window-level, event-level, outside-event, and synthetic metrics distinct.
- Reconcile every reported table and plot with the current notebook execution.

The latest notebook contains a reproducibility-audit checklist, but a saved notebook with outputs is not equivalent to a successful clean-kernel execution. The acceptance criterion remains a complete run from a restarted kernel, with the required raw dataset available at the documented relative path and all final outputs regenerated without manual intervention.

## 12. Limitations

- Only four documented Air Leak events are available for event-level evaluation.
- The recorded intervals are contextual references, not complete observation-level anomaly labels.
- Outside-event alerts cannot automatically be classified as false positives.
- Rule-defined states describe measured control signals; they are not independently verified physical labels.
- Discovered states depend on features, scaling, clustering configuration, and state balance.
- State-specific detectors may be unstable or infeasible when training samples are insufficient.
- Temporal gaps and low-coverage boundary windows can affect window-level features.
- Synthetic sensor perturbations and state-metadata counterfactuals do not reproduce every physical mechanism of a real Air Leak.
- Detector responses to tested perturbations are not consistently monotonic with magnitude or duration.
- Conclusions from one chronological split and one dataset may not generalize to other compressors or future periods.
- LOF is excluded from quantitative claims unless its complete pipeline has been executed and validated.
- Full clean-kernel reproducibility remains a separate final acceptance check.

## 13. Current Implementation Status

The current notebook has implemented the principal preprocessing and comparison framework: five-minute segmented windows, a canonical chronological split, six continuous mean features, rule-defined and clustering-discovered operating states, three primary detector families, global and conditional strategies, Hybrid state-share monitoring, recorded-event evaluation, synthetic experiments, sensitivity analyses, runtime measurements, and strategy-level comparison tables.

The latest saved strategy comparison reports the following test-window and recorded-event results:

| Strategy | Alert windows | Alert rate (%) | Recorded events detected |
|---|---:|---:|---:|
| Global | 1,527 | 4.839 | 4/4 |
| Known-state conditional | 1,194 | 3.784 | 3/4 |
| KMeans_k2 conditional | 342 | 1.084 | 2/4 |
| KMeans_k4 conditional | 312 | 0.989 | 2/4 |
| GMM_k4 conditional | 1,849 | 5.859 | 4/4 |
| Hybrid (1h state share) | 2,534 | 8.030 | 4/4 |
| Hybrid (2h state share) | 2,499 | 7.919 | 4/4 |

These are the values in the currently saved notebook output, not yet a claim that the notebook has passed a clean-kernel audit. They illustrate the trade-off in this run: fewer alert windows do not necessarily mean better event coverage. The final report should use these values only after the final clean execution confirms them and after the rolling-share threshold/mask behavior is reconciled.

## 14. Expected and Final Deliverables

The project deliverables are:

- Reproducible temporal preprocessing and five-minute feature construction.
- Rule-defined and clustering-discovered operating-state assignments.
- Global, known-state conditional, and discovered-state conditional anomaly detection.
- Hybrid state-share monitoring and explicit documentation of its threshold behavior.
- Evaluation of the four recorded Air Leak events under a common event-matching protocol.
- Controlled synthetic sensor and state-share experiments, clearly separated from real-event results.
- Tables and figures for alert burden, event coverage, timing, runtime, state agreement, and sensitivity.
- A technical report documenting methods, results, limitations, and conclusions.
- A clean-kernel reproducibility audit and repository cleanup before final delivery.

## 15. References

1. MetroPT-3 Dataset. UCI Machine Learning Repository. [https://archive.ics.uci.edu/dataset/791/metropt+3+dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)
2. *The MetroPT dataset for predictive maintenance*. *Scientific Data*. [https://doi.org/10.1038/s41597-022-01877-3](https://doi.org/10.1038/s41597-022-01877-3)

---

**Status note:** This document preserves the research-proposal framing while aligning the methods and current-status section with the latest saved notebook. It does not claim that the clean-kernel audit or final repository commit has been completed.
