# Phase 1 Delivery Report
## MetroPT-3 State-Conditional Unsupervised Anomaly Detection

## 1. Project Overview

The project investigates unsupervised anomaly detection on the MetroPT-3 air-compressor dataset.

The initial phase focused on understanding the dataset, examining temporal behaviour and sensor relationships, investigating documented Air Leak periods, and preparing the research design.

Following the client's latest decision, the planned implementation will focus on comparing global anomaly detection with detection conditioned on known and discovered operating states. The client has chosen this direction while awaiting possible feedback from the academic supervisor.

## 2. Work Completed

The initial investigation and documentation covered:

- Inspection of dataset structure, data types, and basic data quality.
- Examination of timestamps, sampling intervals, and long temporal gaps.
- Identification of continuous sensor measurements and binary operational indicators.
- Investigation of sensor distributions and relationships, including the near-duplicate relationship between `TP3` and `Reservoirs`.
- Preliminary investigation of documented Air Leak periods and operating-state transitions.
- Documentation of initial findings, research questions, limitations, and experimental considerations in the analysis notebook and project documents.

This report describes the initial investigation. It does not claim that the state-conditional models or final evaluation experiments have already been implemented.

## 3. Preliminary Findings

The inspected dataset contains approximately 1.52 million records and 17 columns.

Initial analysis identified the following considerations:

- The median sampling interval is approximately 10 seconds, but substantial temporal gaps occur.
- `TP3` and `Reservoirs` have an extremely strong correlation, making feature redundancy an important consideration.
- Relationships between sensors may differ across operating conditions.
- A single global threshold on `DV_pressure` does not adequately characterize all four documented Air Leak periods.
- Legitimate operating-state transitions and unusual sensor values must be distinguished from confirmed equipment faults.

These are preliminary observations. They do not establish that any particular detector will perform better than another.

## 4. Updated Research Direction

The current planned direction is to compare three detection configurations:

1. **Global detection:** anomaly detection without operating-state partitioning.
2. **Known-state conditional detection:** operating states defined using documented rules based on `COMP` and `Motor_current`.
3. **Discovered-state conditional detection:** operating states learned through K-Means or GMM using training data only.

The primary anomaly detection methods are:

- Robust Z-Score based on MAD
- Robust Mahalanobis distance using MCD
- Isolation Forest

Each method is planned for all three configurations. LOF may be considered as an optional extension if time and computational resources permit.

The planned state comparison includes an agreement measure such as ARI. The main evaluation will consider false-alarm behaviour, the four documented Air Leak events, synthetic anomalies, a single-state control experiment, threshold sensitivity, method agreement, stability, and runtime.

## 5. Planned Preprocessing and Evaluation

The implementation phase is planned to include:

- Splitting the time series at sufficiently long temporal gaps.
- Creating fixed-duration windows, initially considering five-minute windows.
- Extracting mean, standard deviation, minimum, and maximum features for continuous sensors.
- Excluding `Reservoirs` from the primary feature set because of its near-duplicate relationship with `TP3`.
- Training on February 1, 2020, up to but excluding April 18, 2020, and testing from April 18 onward.
- Fitting data-dependent transformations, clustering, and thresholds using training data only.
- Applying a common event-level alarm construction rule across the detection methods.
- Evaluating each documented Air Leak event separately and defining the early-warning horizon before final result inspection.
- Injecting synthetic leak-like and sensor-drift anomalies with multiple strengths, repeated trials, and fixed random seeds.

Real Air Leak results and synthetic-anomaly metrics will be reported separately. Synthetic Precision, Recall, and F1 will use the known injected intervals as their evaluation reference; they will not be presented as ground-truth accuracy for real equipment faults.

## 6. Planned Deliverables

The expected outputs of the subsequent implementation and evaluation phases are:

- Documented preprocessing and window-level feature engineering.
- Rule-defined and clustering-discovered operating-state assignments.
- A reproducible comparison of global, known-state conditional, and discovered-state conditional detection.
- Threshold calibration and common event-level alarm construction.
- Evaluation of the four documented Air Leak events and controlled synthetic anomalies.
- A single-state control experiment.
- Comparative tables, plots, sensitivity analyses, and runtime measurements.
- Reproducible code and a technical report describing results, assumptions, and limitations.

## 7. Work Not Yet Completed

The following activities remain planned and should not be interpreted as completed results:

- Final implementation and validation of the new preprocessing workflow.
- Construction and comparison of known and discovered operating states.
- Implementation and execution of the three primary methods in all configurations.
- Threshold calibration and event-level alarm evaluation.
- Real-event and synthetic-anomaly experiments.
- Single-state control experiment.
- Comparative result analysis and final technical reporting.

No detection superiority or final performance metric is claimed in this report.

## 8. Review Point and Current Status

The next planned review point is after preprocessing and operating-state construction. At that point, the intermediate outputs can be inspected before proceeding with the complete set of detection and evaluation experiments.

The current state-conditional research direction reflects the client's preferred approach while feedback from the academic supervisor remains pending. Any resulting scope changes will be documented before they are incorporated into the implementation.

**Phase 1:** Initial dataset investigation and research documentation prepared.

**Next phase:** Preprocessing, operating-state construction, and the planned comparative experiments.

**Final evaluation:** Not yet completed.
