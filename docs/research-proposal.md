# Research Proposal: Unsupervised Anomaly Detection in the MetroPT-3 Dataset

## 1. Problem Statement

This project investigates unsupervised anomaly detection methods for identifying unusual operating patterns in the MetroPT-3 air compressor dataset. The study focuses on comparing candidate algorithms under a consistent experimental protocol, considering detection behavior, result stability, agreement between methods, and computational cost.

The dataset contains multivariate sensor measurements and operational-state indicators recorded over time. Since not every observation has a verified anomaly label, the study will not assume that every model-flagged observation represents a real fault.

## 2. Research Objectives

- Investigate the temporal structure, data quality, and relationships between sensor variables.
- Compare selected unsupervised anomaly detection methods using a reproducible workflow.
- Examine the stability and agreement of detected anomalies across methods and experimental settings.
- Evaluate computational runtime and the practical limitations of each method.
- Investigate whether detected patterns are consistent with available operational and air-leak event information, without treating event windows as complete ground-truth labels.

## 3. Research Questions

1. How do the selected unsupervised methods differ in the observations they identify as anomalous?
2. How consistent are the detected anomalies across methods and reasonable changes in model settings?
3. How do the methods compare in computational runtime and practical feasibility?
4. To what extent do detected patterns overlap with the documented air-leak event windows?
5. How might temporal gaps, correlated sensors, and operational-state changes affect anomaly detection results?

## 4. Dataset and Initial Findings

The study uses the MetroPT-3 dataset, which contains approximately 1.52 million records and 17 columns, including a timestamp, an index-like column, continuous sensor measurements, and binary operational indicators.

Initial inspection identified the following considerations:

- No missing values or exact duplicate rows were found in the inspected dataset.
- The median sampling interval is approximately 10 seconds, but substantial temporal gaps are present.
- TP3 and Reservoirs are extremely highly correlated, so their potential redundancy should be considered during modelling.
- Sensor relationships and distributions vary across operating conditions and documented event windows.
- A single threshold on DV_pressure does not capture all documented air-leak windows.

These findings motivate careful preprocessing and evaluation. They do not, by themselves, establish that a particular observation is anomalous or that a specific sensor causes a fault.

## 5. Candidate Methods

The following methods are proposed for comparison:

- **Isolation Forest:** isolates observations using randomized partitions.
- **Local Outlier Factor (LOF):** identifies observations with unusual local density relative to their neighbours.
- **One-Class SVM:** learns a boundary around the observations considered representative of normal behaviour.

The final selection and configuration will consider dataset size, computational constraints, feature scaling requirements, and the feasibility of applying each method to the temporal data.

## 6. Preprocessing and Experimental Design

The planned workflow includes:

1. Validate timestamps and investigate irregular sampling intervals.
2. Exclude or separately assess the index-like column until its meaning is established.
3. Separate continuous sensor variables from binary operational indicators.
4. Apply method-appropriate preprocessing, including scaling where required.
5. Investigate the impact of highly correlated variables through controlled comparisons where computationally feasible.
6. Define a consistent strategy for selecting the proportion of observations flagged as anomalous, while documenting its assumptions.
7. Compare results using consistent data subsets and reproducible model settings.

Temporal gaps will be handled explicitly. Long gaps must not automatically be interpreted as anomalous sensor behaviour, and any window-based features or resampling strategy must be documented before evaluation.

## 7. Evaluation Criteria

Because comprehensive ground-truth anomaly labels are not available, evaluation will use several complementary criteria:

- **Detection agreement:** overlap between the observations flagged by different methods.
- **Stability:** consistency of results under reasonable changes in model settings or data subsets.
- **Runtime and computational feasibility:** time and resources required to fit and apply each method.
- **Event-window overlap:** descriptive comparison with documented air-leak periods, acknowledging that these windows are not complete labels for every anomalous observation.
- **Qualitative interpretability:** investigation of the sensor values and operating conditions associated with detected observations.

No single criterion will be treated as sufficient proof of detection accuracy. Where ground-truth labels are unavailable, conventional supervised metrics such as precision and recall cannot be reliably calculated without additional validated labels.

## 8. Limitations and Risks

- The absence of comprehensive anomaly labels limits direct measurement of detection accuracy.
- Documented air-leak periods may not identify every anomalous observation or the exact onset and end of each fault.
- Irregular timestamps and long gaps may affect temporal feature construction and comparisons.
- Strongly correlated variables may influence distance- and boundary-based methods.
- The dataset is large enough that some algorithms or parameter searches may be computationally expensive.
- Unsupervised models may flag legitimate operating-state transitions as unusual.

These limitations will be reported alongside the results rather than concealed or interpreted as confirmed model failures.

## 9. Expected Deliverables

The planned study outputs are:

- A documented data-understanding and preprocessing workflow.
- A reproducible comparison of the selected unsupervised methods.
- Tables and visualizations summarizing detection agreement, stability, event-window overlap, and runtime.
- An interpretation of the findings, limitations, and recommendations for further investigation.

The detailed implementation, model execution, and final comparative results belong to the subsequent implementation phase.

## 10. References

1. MetroPT-3 Dataset, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/791/metropt%2B3%2B
2. The MetroPT dataset for predictive maintenance. Scientific Data. https://doi.org/10.1038/s41597-022-01877-3

