# Research Proposal: State-Conditional Unsupervised Anomaly Detection in MetroPT-3

## 1. Problem Statement

Industrial sensor measurements depend on the operating condition of the monitored equipment. A sensor pattern that is unusual during one operating state may be normal during another. A global anomaly detector may therefore flag legitimate state changes as anomalies.

This study investigates whether conditioning unsupervised anomaly detection on operating states changes the detection of unusual patterns in the MetroPT-3 air-compressor dataset.

The planned comparison includes global detection, detection conditioned on rule-defined operating states, and detection conditioned on states discovered through clustering.

The current design reflects the client's preferred research direction while feedback from the academic supervisor remains pending. The study does not assume that conditional detection will outperform global detection.

## 2. Research Objectives

- Construct a reproducible preprocessing workflow that accounts for irregular timestamps and long temporal gaps.
- Create fixed-duration windows and extract descriptive sensor features.
- Define operating states using documented rules based on `COMP` and `Motor_current`.
- Discover alternative operating states through clustering fitted on training data only.
- Compare rule-defined and discovered operating states using an appropriate agreement measure, such as ARI.
- Compare global, known-state conditional, and discovered-state conditional anomaly detection.
- Evaluate false-alarm behaviour, documented Air Leak events, synthetic anomalies, runtime, stability, and threshold sensitivity.
- Investigate whether differences between global and conditional detection diminish in a single-state control experiment.

## 3. Research Questions

1. How do global, known-state conditional, and discovered-state conditional detection differ in the observations and events they flag?
2. How closely do rule-defined and clustering-discovered operating states agree?
3. How do the three detection configurations compare in false-alarm behaviour, event detection, runtime, and stability?
4. Which of the four documented Air Leak events are detected, and what lead times are observed under a predefined evaluation protocol?
5. How do the methods respond to synthetic leak-like anomalies and sensor drift at different strengths?
6. Does restricting the analysis to a single operating state reduce differences between global and conditional detection?
7. How sensitive are the results to thresholds, operating-state definitions, and reasonable parameter changes?

## 4. Dataset and Preliminary Findings

The study uses the MetroPT-3 dataset from the UCI Machine Learning Repository. Initial inspection identified approximately 1.52 million records and 17 columns.

Preliminary findings relevant to the proposed design include:

- The median sampling interval is approximately 10 seconds, although substantial temporal gaps occur.
- `TP3` and `Reservoirs` exhibit an extremely strong correlation, approximately 0.99999.
- The overall relationship between `TP2` and `H1` may differ across operating conditions.
- A single global threshold on `DV_pressure` does not adequately characterize all documented Air Leak periods.
- Long temporal gaps and legitimate operating-state transitions must not automatically be interpreted as anomalies.

These findings motivate explicit temporal segmentation, feature construction, and state-aware comparisons. They do not establish that any particular method will produce more accurate detections.

**Dataset source:** https://archive.ics.uci.edu/dataset/791/metropt+3+dataset

## 5. Temporal Preprocessing and Feature Engineering

The planned preprocessing procedure is:

1. Validate timestamps, data types, chronological ordering, and sampling intervals.
2. Divide the series into continuous segments at long temporal gaps, using a documented criterion.
3. Construct fixed-duration windows, initially considering five-minute windows.
4. Calculate the mean, standard deviation, minimum, and maximum for each selected continuous sensor within each window.
5. Exclude `Reservoirs` from the primary sensor feature set because of its near-duplicate relationship with `TP3`; document the rationale.
6. Keep timestamps, binary operational indicators, and index-like columns separate from the continuous sensor feature matrix.
7. Define the treatment of incomplete windows and segments that contain insufficient observations.
8. Fit data-dependent transformations on training data only and apply them to test data without refitting.

The final implementation will document all preprocessing choices that can affect the resulting scores or alarm events.

## 6. Chronological Train/Test Split

The planned chronological split is:

- **Training period:** February 1, 2020, up to but excluding April 18, 2020.
- **Test period:** April 18, 2020, onward.

The split is intended to prevent test-period information from influencing model fitting, cluster selection, preprocessing, or threshold calibration.

The first documented Air Leak period begins on April 18, 2020, and therefore belongs to the test period. All four documented Air Leak events will be evaluated individually.

## 7. Operating-State Modelling

### 7.1 Known operating states

Rule-defined operating states will be derived from `COMP` and `Motor_current`, with the intended categories:

- Under-load operation
- Unloaded or idle operation
- Transition periods

The rules will specify how the variables are combined, how transition periods are identified, and how ambiguous windows are treated. Any thresholds that require empirical calibration will be determined from training data only.

The state definitions will be documented before the final test evaluation.

### 7.2 Discovered operating states

An alternative state representation will be learned using K-Means or Gaussian Mixture Models (GMM).

Clustering will use continuous sensor features from training data only. The number of clusters will be selected using an appropriate criterion, such as Silhouette score for K-Means or BIC for GMM, depending on the selected algorithm and computational feasibility.

The selected clustering model and all fitted transformations will be applied to test data without refitting on test observations.

### 7.3 Comparing state assignments

The agreement between rule-defined and discovered state assignments will be examined using ARI or another justified clustering-agreement measure.

The comparison will document the representation used, the handling of transition or ambiguous states, and any constraints required for a meaningful comparison. Agreement will not be interpreted as proof that either state representation is objectively correct.

## 8. Anomaly Detection Methods

The three primary methods are:

### 8.1 Robust Z-Score based on MAD

Use robust location and scale estimates based on the median and median absolute deviation to identify unusual sensor-window values. A documented procedure will combine individual sensor scores into a window-level anomaly score.

Zero or near-zero MAD values and the aggregation of scores across sensors require explicit handling.

### 8.2 Robust Mahalanobis Distance using MCD

Use robust location and covariance estimates obtained through Minimum Covariance Determinant to calculate multivariate deviation scores.

Feature scaling, covariance stability, sample-size requirements, and runtime will be assessed before applying this method to all windows.

### 8.3 Isolation Forest

Use Isolation Forest to produce multivariate anomaly scores. Model settings, random seeds, feature representation, and computational constraints will be documented.

### 8.4 Detection configurations

Each primary method will be evaluated in three configurations:

1. **Global:** one detector without operating-state partitioning.
2. **Known-state conditional:** separate detection models or scoring procedures for the rule-defined states.
3. **Discovered-state conditional:** separate detection models or scoring procedures for clustering-discovered states.

This yields nine primary method/configuration combinations.

LOF may be added as an optional extension if time and computational resources permit. It is not a required primary method.

## 9. Threshold Calibration and Event Construction

Detection thresholds will be estimated from training scores only. A percentile such as the 99th percentile is a candidate starting point; the final threshold settings will be documented rather than assumed in advance to be optimal.

For conditional configurations, thresholds will be calibrated separately for each state where enough training observations are available. A fallback procedure will be defined for states with insufficient training samples.

A common event-construction rule will be applied across all methods. It will specify how adjacent flagged windows are merged, how short gaps between alarms are handled, and how event boundaries are determined.

Threshold sensitivity will be evaluated using multiple predeclared threshold settings. The same event-construction and evaluation rules will be used for all primary configurations.

## 10. Evaluation Protocol

### 10.1 False-alarm behaviour

Measure the rate of alarms during test periods designated as normal under a documented protocol.

Because complete ground-truth labels are unavailable, the analysis will clearly state the assumptions used to designate normal periods. An alarm outside a documented Air Leak window will not automatically be classified as a false positive.

### 10.2 Documented Air Leak events

Evaluate the four documented events separately:

| Event | Start | End |
|---|---|---|
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 |

For each event, report whether the event was detected according to a predefined event-level matching rule. Lead time will be calculated only when the detection occurs before the event start and satisfies a predefined early-warning horizon.

The early-warning horizon and event-matching rule must be specified before inspecting final detection results. Documented event windows will be treated as contextual references, not complete observation-level labels.

### 10.3 Synthetic anomalies

Inject controlled synthetic anomalies into otherwise unmodified evaluation data or a clearly defined evaluation subset:

- Leak-like behaviour, represented by an accelerated pressure drop during an unloaded operating condition.
- Sensor drift, represented by a gradual change in a selected sensor signal.

Use multiple anomaly strengths and repeated trials with fixed random seeds. Record the injection mechanism, affected sensors, duration, strength, and event boundaries.

Report event-level Precision, Recall, and F1 using the known injected intervals as the evaluation reference. Synthetic-anomaly metrics and real-event results will be reported separately.

### 10.4 Single-state control experiment

Repeat the global-versus-conditional comparison using only windows assigned to one operating state.

This control experiment will investigate whether the observed differences between global and conditional detection diminish when the evaluated data contains less operating-state heterogeneity. Any remaining differences will be interpreted in light of the model-fitting and threshold procedures.

### 10.5 Additional evaluation

- Runtime and computational feasibility
- Agreement among detection methods
- Stability across repeated runs and reasonable settings
- Threshold sensitivity
- Sensitivity to state definitions and clustering choices

## 11. Reproducibility and Leakage Prevention

The experimental implementation will document:

- The chronological train/test split
- The temporal gap criterion and window-construction procedure
- Feature selection and preprocessing
- Training-only scaling and clustering
- Training-only threshold estimation
- Random seeds and model settings
- Event-merging and event-matching rules
- Synthetic anomaly generation settings
- Package versions and computational environment

Test data will not be used to select the number of clusters, fit data-dependent transformations, calibrate thresholds, or tune models.

## 12. Limitations

- Comprehensive observation-level anomaly labels are unavailable.
- The documented Air Leak periods may not identify exact fault boundaries or all anomalous observations.
- Long temporal gaps and incomplete windows can affect temporal features.
- Rule-defined operating states depend on documented thresholds and transition criteria.
- Discovered states depend on the selected features, clustering method, and number of clusters.
- Conditional methods may be unstable when a state has too few training windows.
- Some algorithms may be computationally expensive on the full dataset.
- Synthetic anomalies provide controlled tests but do not represent all real-world faults.

These limitations will be reported alongside the results. No algorithm will be declared superior without evidence from the agreed evaluation protocol.

## 13. Expected Deliverables

- Documented preprocessing and fixed-window feature construction
- Rule-defined and clustering-discovered operating-state assignments
- A comparison of global and state-conditional anomaly detection
- Threshold calibration and common event-level alarm construction
- Evaluation of four documented Air Leak events
- Controlled synthetic-anomaly experiments
- A single-state control experiment
- Comparative tables, plots, runtime measurements, and sensitivity analyses
- Reproducible code and a technical report discussing findings and limitations

## 14. References

1. MetroPT-3 Dataset. UCI Machine Learning Repository.  
   https://archive.ics.uci.edu/dataset/791/metropt+3+dataset

2. The MetroPT dataset for predictive maintenance. *Scientific Data*.  
   https://doi.org/10.1038/s41597-022-01877-3

## 15. Current Status

Initial dataset investigation and preliminary research documentation have been prepared. The client has selected state-conditional anomaly detection as the current preferred direction while awaiting possible feedback from the academic supervisor.

Implementation, model comparison, threshold calibration, and final evaluation remain planned activities. The proposal does not claim that the proposed experiments have already been completed or that any method has demonstrated superior performance.
