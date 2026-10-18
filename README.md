# MetroPT-3 Unsupervised Anomaly Detection

**A reproducible research project for exploratory analysis and comparative evaluation of unsupervised anomaly detection methods on industrial air-compressor sensor data.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-Research-blue?style=for-the-badge" alt="Research project" />
  <img src="https://img.shields.io/badge/Domain-Predictive%20Maintenance-0A7EA4?style=for-the-badge" alt="Predictive maintenance" />
  <img src="https://img.shields.io/badge/ML-Unsupervised%20Learning-6C5CE7?style=for-the-badge" alt="Unsupervised learning" />
  <img src="https://img.shields.io/badge/Status-Phase%201%20Documented-orange?style=for-the-badge" alt="Phase 1 documented" />
</p>

## 1. Project Overview

Industrial equipment continuously produces sensor measurements that can reveal changes in operating behaviour. Detecting unusual patterns in these measurements is an important component of predictive maintenance, condition monitoring, and fault investigation.

This project investigates how unsupervised anomaly detection methods can be applied to the **MetroPT-3 air-compressor dataset**. The study focuses on identifying unusual multivariate sensor patterns and comparing candidate algorithms under a consistent experimental protocol.

The project is designed as a reproducible analytical workflow, progressing from dataset understanding and research design to preprocessing, model comparison, and interpretation.

**Current scope:** Initial data investigation and research planning have been documented. The comparative model implementation and final evaluation remain part of the subsequent phase.

## 2. Research Problem

The central problem is to investigate whether unsupervised learning methods can identify unusual operating patterns in multivariate air-compressor sensor data when comprehensive ground-truth anomaly labels are unavailable.

Several factors make this problem challenging:

- Sensor measurements are temporally ordered and may be sampled irregularly.
- Long gaps occur between some consecutive observations.
- Multiple sensors can be strongly correlated.
- Changes in operational state may appear unusual without representing equipment faults.
- Documented air-leak periods provide useful context but do not constitute complete observation-level anomaly labels.
- Large datasets can make some algorithms and parameter searches computationally expensive.

The study therefore considers not only the observations flagged by each method, but also result stability, agreement between methods, runtime, interpretability, and the limitations of the available evidence.

## 3. Research Objectives

The project has the following objectives:

1. Understand the structure, quality, and temporal characteristics of the dataset.
2. Investigate relationships among sensor measurements and operational-state indicators.
3. Define a reproducible preprocessing and experimental workflow.
4. Compare selected unsupervised anomaly detection methods.
5. Evaluate agreement and stability across methods and reasonable experimental settings.
6. Investigate the relationship between detected patterns and documented air-leak periods.
7. Document computational constraints, methodological limitations, and recommendations for further work.

## 4. Research Questions

| ID | Research question |
|---|---|
| RQ1 | How do the selected unsupervised methods differ in the observations they identify as anomalous? |
| RQ2 | How consistent are the detected observations across methods and reasonable changes in model settings? |
| RQ3 | How do the methods compare in computational runtime and practical feasibility? |
| RQ4 | To what extent do detected patterns overlap with documented air-leak periods? |
| RQ5 | How might temporal gaps, correlated sensors, and operational-state transitions affect the results? |

These questions will guide the implementation and comparative evaluation. They do not assume that any candidate method will outperform the others.

## 5. Dataset Description

The project uses the MetroPT-3 dataset published through the UCI Machine Learning Repository.

| Property | Description |
|---|---|
| Dataset | MetroPT-3 (Air Compressor) |
| Application domain | Industrial condition monitoring and predictive maintenance |
| Records | Approximately 1.52 million |
| Columns | 17 |
| Time coverage | February 1, 2020 – September 1, 2020 |
| Timestamp field | `timestamp` |
| Continuous sensor variables | 7 |
| Binary operational indicators | 8 |
| Additional index-like column | `Unnamed: 0` |
| Ground-truth anomaly labels | Not comprehensively available for every observation |

The data includes measurements associated with air pressure, temperature, motor current, and equipment operating states.

**Primary source:** [MetroPT-3 — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/791/metropt%2B3%2B)

## 6. Variables and Sensor Groups

### Continuous sensor measurements

| Variable | General interpretation |
|---|---|
| `TP2` | Pressure measurement associated with the compressor's discharge side |
| `TP3` | Pressure measurement associated with the compressed-air reservoir |
| `H1` | Pressure measurement associated with the air-drying system |
| `DV_pressure` | Pressure measurement associated with the dryer valve |
| `Reservoirs` | Reservoir pressure measurement |
| `Oil_temperature` | Oil temperature |
| `Motor_current` | Compressor motor current |

### Binary operational indicators

| Variable | General interpretation |
|---|---|
| `COMP` | Compressor operating-state indicator |
| `DV_eletric` | Electrical state indicator for the dryer valve |
| `Towers` | Dryer tower state indicator |
| `MPG` | Pressure-gauge-related state indicator |
| `LPS` | Low-pressure switch indicator |
| `Pressure_switch` | Pressure switch state |
| `Oil_level` | Oil level indicator |
| `Caudal_impulses` | Flow-related impulse indicator |

Variable interpretations should be understood in the context of the dataset documentation. Binary indicators are not automatically anomaly labels, and their meaning should not be inferred beyond the source documentation.

The `Unnamed: 0` column is treated as an index-like field during initial investigation. It should not be used as a predictive feature until its provenance and intended meaning are established.

## 7. Initial Data Investigation

The first phase examined the dataset's structure, data quality, temporal behaviour, sensor relationships, and selected operational periods.

### 7.1 Data quality

| Check | Initial observation |
|---|---|
| Number of records | Approximately 1.52 million |
| Number of columns | 17 |
| Missing values | None identified in the inspected dataset |
| Exact duplicate rows | None identified |
| Duplicate timestamps | None identified |
| Infinite numeric values | None identified |
| Constant columns | None identified |
| Data representation | Timestamp, continuous measurements, binary indicators, and index-like field |

These findings describe the inspected source file and do not guarantee that all subsequent transformations will remain free of data-quality issues.

### 7.2 Temporal characteristics

| Metric | Initial observation |
|---|---:|
| Median sampling interval | 10 seconds |
| Mean sampling interval | Approximately 12.14 seconds |
| Maximum observed interval | Approximately 48 hours |
| Intervals greater than 60 seconds | 331 |

The sampling interval is not uniform throughout the dataset. Long gaps must be considered during preprocessing and interpretation. A long gap is not, by itself, proof of an equipment anomaly.

### 7.3 Sensor relationships

The initial correlation analysis identified several relationships worth investigating during modelling.

| Relationship | Initial observation | Research implication |
|---|---|---|
| `TP3` and `Reservoirs` | Extremely strong positive correlation, approximately 0.99999 | Investigate potential redundancy and the effect of retaining both variables |
| `TP2` and `H1` | Strong negative overall correlation, approximately -0.961 | Examine how operating conditions influence multivariate relationships |
| `TP2` and `Motor_current` | Positive correlation, approximately 0.697 | Consider joint behaviour when interpreting detected observations |
| `H1` and `Motor_current` | Negative correlation, approximately -0.600 | Investigate the influence of operating states and changing sensor distributions |

Correlation does not establish causality. Relationships calculated over the full dataset may also differ within particular operating periods.

### 7.4 Preliminary investigation of documented air-leak periods

Four documented air-leak periods were examined as contextual information:

| Event | Start | End |
|---|---|---|
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 |

Initial investigation found that a simple high-value threshold on `DV_pressure` did not identify observations with values greater than or equal to 5 within these four periods. However, the distribution of `DV_pressure` differed across the periods, demonstrating that a single global threshold is insufficient to characterize all documented events.

The third period also contained a substantial gap in the recorded observations. This illustrates why event-window analysis must account for temporal coverage and missing intervals.

**Interpretation caution:** Documented air-leak periods are contextual references, not exhaustive labels for every anomalous observation. Event-window overlap will be used descriptively rather than treated as definitive proof of detection accuracy.

## 8. Candidate Anomaly Detection Methods

The following methods are proposed for comparative evaluation.

| Method | Principle | Considerations |
|---|---|---|
| Isolation Forest | Isolates observations using randomized feature partitions | Candidate for multivariate anomaly detection; contamination settings and runtime require evaluation |
| Local Outlier Factor (LOF) | Compares local observation density with that of neighbouring observations | Sensitive to neighbourhood parameters, scaling, and the chosen novelty-detection workflow |
| One-Class SVM | Learns a boundary around observations considered representative of normal behaviour | Requires appropriate scaling and may be computationally expensive on a dataset of this size |

These methods are candidates, not confirmed final selections. Feasibility testing may be required before running them on the full dataset. Any sampling strategy, parameter selection, and feature representation will be documented to preserve comparability.

## 9. Proposed Experimental Workflow

The subsequent implementation phase is planned to follow this workflow:

1. **Data validation:** Validate timestamps, data types, ordering, and temporal gaps.
2. **Feature definition:** Separate continuous measurements, binary indicators, timestamps, and index-like fields.
3. **Preprocessing:** Apply method-appropriate transformations and scaling.
4. **Temporal handling:** Define how long gaps and irregular intervals affect analysis and any derived temporal features.
5. **Baseline experiments:** Execute feasible candidate methods using documented settings.
6. **Controlled comparisons:** Investigate the effects of selected parameters and potentially redundant features.
7. **Result analysis:** Compare flagged observations, agreement, stability, runtime, and contextual event overlap.
8. **Documentation:** Prepare tables, plots, reproducible results, and a limitations-focused interpretation.

The final workflow will be adjusted where required by computational feasibility and the agreed project scope.

## 10. Evaluation Strategy

Since comprehensive ground-truth anomaly labels are not available, evaluation will use complementary criteria.

| Criterion | Purpose |
|---|---|
| Detection agreement | Quantify the overlap or disagreement between methods' flagged observations |
| Stability | Investigate sensitivity to reasonable changes in model settings or data subsets |
| Runtime | Compare computational cost under documented experimental conditions |
| Event-window overlap | Describe the relationship between flagged observations and documented air-leak periods |
| Qualitative interpretability | Inspect sensor values and operational conditions associated with detected observations |
| Feature sensitivity | Investigate whether selected correlated or redundant features affect the results |

Agreement between algorithms does not establish correctness: multiple methods can share the same limitations. Likewise, an observation flagged outside a documented event window is not necessarily a false positive.

Conventional supervised metrics such as precision and recall require sufficiently reliable labels. They will not be reported as ground-truth accuracy measures without appropriate validated labels.

## 11. Limitations and Research Risks

The following limitations have been identified for the study:

- Comprehensive observation-level anomaly labels are unavailable.
- Documented event periods may not specify every anomalous observation or exact fault boundaries.
- Long temporal gaps may affect temporal feature construction and interpretation.
- Strong sensor correlations may introduce redundancy into the feature representation.
- Normal operating-state transitions may be flagged as unusual.
- Some algorithms and parameter searches may be expensive on the full dataset.
- Model outputs may be sensitive to scaling, feature selection, hyperparameters, and the assumed anomaly proportion.

These limitations will be explicitly reported in the final analysis. Model predictions will be interpreted as candidate anomalies requiring contextual investigation, not as confirmed equipment failures.

## 12. Repository Structure

The repository is organized as follows:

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
| `README.md` | Project overview, dataset description, initial findings, and research workflow |
| `requirements.txt` | Python dependency list |
| `.gitignore` | Excludes files that should not be tracked by Git |
| `docs/research-proposal.md` | Research objectives, questions, proposed methods, evaluation strategy, and limitations |
| `docs/phase-1-delivery-report.md` | Summary of the initial phase and proposed next steps |
| `data/raw/` | Location for the original dataset; raw data should not be committed without authorization |
| `data/processed/` | Location for derived datasets, if generated |
| `notebooks/metropt3_anomaly_detection.ipynb` | Notebook containing the documented initial data investigation |

The directory tree describes the intended project organization. Empty directories may not appear in Git unless they contain tracked files.

## 13. Technology Stack

| Technology | Role |
|---|---|
| Python | Main analysis language |
| Pandas | Data loading, manipulation, and temporal analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Proposed preprocessing and anomaly detection methods |
| Jupyter Notebook | Exploratory analysis and reproducible documentation |
| Git and GitHub | Version control and project collaboration |

The actual versions and dependencies should be taken from `requirements.txt`. Reproducibility requires recording relevant package versions and model settings when the experiments are implemented.

## 14. Project Status and Milestones

| Phase | Activities | Status |
|---|---|---|
| Phase 1 — Research and initial investigation | Dataset inspection, temporal analysis, sensor relationships, initial event-window investigation, and research documentation | Documented; pending client review and acceptance |
| Phase 2 — Implementation | Finalize preprocessing, implement selected methods, and execute controlled experiments | Planned |
| Phase 3 — Comparative evaluation | Analyse agreement, stability, runtime, and event-window overlap | Planned |
| Phase 4 — Final reporting | Produce comparative tables, visualizations, interpretations, and limitations | Planned |

The status refers to the documented project workflow. It does not imply that the candidate models have already been trained or evaluated.

## 15. Expected Deliverables

The expected outputs of the complete study are:

- A documented and reproducible data preparation workflow.
- Implementations and configurations of the selected anomaly detection methods.
- Comparative tables and visualizations.
- Analyses of detection agreement, stability, runtime, and contextual event overlap.
- Interpretation of findings, methodological limitations, and recommendations for further investigation.

The implementation and final comparative results are planned for the subsequent phase and should not be considered completed deliverables at the current stage.

## 16. References

1. **MetroPT-3 Dataset.** UCI Machine Learning Repository.  
   https://archive.ics.uci.edu/dataset/791/metropt%2B3%2B

2. **The MetroPT dataset for predictive maintenance.** *Scientific Data*.  
   https://doi.org/10.1038/s41597-022-01877-3

## 17. Acknowledgement and Scope

This repository documents a research-oriented workflow for studying unsupervised anomaly detection on industrial sensor data. Conclusions will be based on reproducible experiments and the available evidence. No particular algorithm is assumed to be superior before evaluation, and no detected observation will automatically be interpreted as a confirmed fault.
