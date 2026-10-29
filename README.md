<p align="center">
  <img src="https://img.shields.io/badge/Project-Research%20Study-blue?style=for-the-badge" alt="Research study" />
  <img src="https://img.shields.io/badge/Phase%201-Complete-success?style=for-the-badge" alt="Phase 1 complete" />
  <img src="https://img.shields.io/badge/Phase%202-Complete-success?style=for-the-badge" alt="Phase 2 complete" />
  <img src="https://img.shields.io/badge/Phase%203-Evaluation%20Implemented-brightgreen?style=for-the-badge" alt="Phase 3 evaluation implemented" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--learn-ML-orange?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
</p>

# MetroPT-3 Unsupervised Anomaly Detection Study

A reproducible research study of unsupervised anomaly detection for industrial air-compressor telemetry. The project compares global detectors, operating-state-conditional detectors, clustering-discovered states, and supplementary hybrid monitoring on the MetroPT-3 dataset.

> **Research status:** The main detector and strategy experiments have been implemented and evaluated in the notebook. A clean-kernel, end-to-end rerun and final repository/documentation audit remain part of the delivery checklist. Results below are experimental findings, not a production-ready fault-diagnosis system.

## Table of Contents

- [Research Question](#research-question)
- [Study Design](#study-design)
- [Dataset and Preprocessing](#dataset-and-preprocessing)
- [Detection Methods](#detection-methods)
- [Detection Strategies](#detection-strategies)
- [Evaluation Protocol](#evaluation-protocol)
- [Main Results](#main-results)
- [Synthetic and Counterfactual Experiments](#synthetic-and-counterfactual-experiments)
- [State Discovery and Agreement](#state-discovery-and-agreement)
- [Runtime and Reproducibility](#runtime-and-reproducibility)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Limitations](#limitations)
- [References](#references)

## Research Question

**Primary research question**

> Does conditioning anomaly detection on the compressor's operating state reduce false alarms compared with a global detector, and how does conditioning on known operating states compare with states discovered through clustering?

The study addresses this question by comparing detection coverage, alert burden outside recorded Air Leak intervals, event-detection delay, state-distribution shift, and computational considerations. It also examines whether adding temporal state-share monitoring changes event coverage and alert volume.

### Sub-questions

1. How do MAD-based robust Z-scores, Robust Mahalanobis distance, and Isolation Forest compare on the same test partition?
2. Does conditioning on rule-defined operating states behave differently from conditioning on K-Means or GMM states?
3. What trade-offs appear between recorded-event coverage, detection delay, and alerts outside recorded events?
4. How sensitive are results to injected pressure-drop magnitude and duration?
5. What can state-share counterfactuals establish about the monitoring rule—and what can they not establish about a physical Air Leak?

## Study Design

The workflow uses chronological data partitioning and training-only fitting/calibration to reduce temporal leakage.

| Design item | Current setting |
|---|---|
| Raw dataset | MetroPT-3 industrial air-production system telemetry |
| Window length | 5 minutes |
| Window usability filter | At least 25 raw samples per window |
| Gap-based segmentation | Split recording segments when gaps exceed 60 seconds |
| Train/test boundary | `2020-04-18 00:00:00` |
| Training windows | 18,575 |
| Test windows | 31,556 |
| Total usable windows | 50,131 |
| Boundary-crossing windows | 0 in the recorded split audit |
| Primary training threshold | 99.5th percentile of training anomaly scores |
| Conditional-model minimum support | 200 training windows; otherwise use the same detector's global fallback |
| Alert episode grouping | Alerts grouped within the same segment when adjacent alert-window starts are no more than 10 minutes apart |
| Early-warning horizon | 60 minutes before a recorded event |

The test partition contains four documented Air Leak intervals. Event-level scores are therefore based on a small set of recorded events and should be interpreted cautiously.

## Dataset and Preprocessing

**Dataset source:** [UCI Machine Learning Repository — MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The dataset contains approximately 1.52 million raw observations and 17 columns spanning February to September 2020.

### Primary detector features

The six continuous window-level mean features are:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is excluded from the primary detector feature set because it is almost perfectly correlated with `TP3` (reported correlation approximately 0.99999). Operating-state labels, cluster labels, and event annotations are not included in the detector feature matrix.

### Preprocessing safeguards

- Sort records chronologically and split data at recording gaps exceeding 60 seconds.
- Aggregate sensor readings into five-minute windows.
- Keep windows with at least 25 raw observations.
- Fit `StandardScaler` on the training partition only, then transform the test partition.
- Fit detector parameters and calibrate score thresholds using training data only.
- Keep recorded Air Leak intervals separate from model fitting and threshold selection.

### Recorded Air Leak intervals

| Event | Start | End | Test windows overlapping interval |
|---|---|---|---:|
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59 | 286 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 | 79 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 | 571 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 | 55 |
| **Total** | — | — | **991** |

The four intervals provide contextual event references; they are not a complete ground-truth labeling of every test window.

## Detection Methods

Three primary unsupervised detectors are compared.

| Detector | Role | Score interpretation |
|---|---|---|
| MAD-based Robust Z-Score | Robust feature-wise deviation from training medians, aggregated into a window-level score | Larger values indicate a more unusual window |
| Robust Mahalanobis (MCD) | Multivariate deviation using a robust covariance estimate from Minimum Covariance Determinant | Larger distances indicate a more unusual multivariate observation |
| Isolation Forest | Tree-ensemble isolation-based anomaly scoring | The implementation negates `score_samples`, so larger values indicate greater anomaly score |

Local Outlier Factor (LOF) is not included in the main results table because it was not established as a fully evaluated end-to-end detector in the reported comparison.

## Detection Strategies

| Strategy | Definition |
|---|---|
| **Global** | One detector calibrated on the full training reference set |
| **Known-state conditional** | Separate detectors for rule-defined states based on `COMP_mean` |
| **K-Means k=2 conditional** | Separate detectors for states discovered by K-Means with two clusters |
| **K-Means k=4 conditional** | Separate detectors for states discovered by K-Means with four clusters |
| **GMM k=4 conditional** | Separate detectors for states discovered by a four-component Gaussian Mixture Model |
| **Hybrid, 1-hour share** | Known-state conditional alert OR a 1-hour rolling higher-current-state-share alert |
| **Hybrid, 2-hour share** | Known-state conditional alert OR a 2-hour rolling higher-current-state-share alert |

K-Means k=2, K-Means k=4, and GMM k=4 are kept distinct in the comparison; “discovered-state” does not silently combine them into one detector configuration.

### Rule-defined states

| State | Rule | Train windows | Train share | Test windows | Test share |
|---|---|---:|---:|---:|---:|
| Off / inactive | `COMP_mean == 0` | 691 | 3.72% | 2,266 | 7.18% |
| On / active | `COMP_mean == 1` | 12,950 | 69.72% | 17,885 | 56.68% |
| Transition | `0 < COMP_mean < 1` | 4,934 | 26.56% | 11,405 | 36.14% |
| **Total** | — | **18,575** | **100%** | **31,556** | **100%** |

The difference in state proportions is treated as operational distribution shift. It does not by itself establish sensor drift or a model failure.

## Evaluation Protocol

The notebook evaluates documented events, alert burden outside those intervals, and separate synthetic/counterfactual experiments.

### Metrics

- **Recorded-event coverage:** number of the four recorded events flagged by the strategy.
- **Alert windows:** number of test windows crossing the calibrated score threshold or hybrid rule.
- **Alert rate:** alert windows divided by all test windows.
- **Outside-event alert windows/rate:** alerts in windows outside the recorded event intervals. This is a reference-based measure, not a verified false-positive rate because all remaining windows are not independently confirmed normal.
- **Detection delay:** time from recorded event start to the first qualifying detection under the strategy's event-evaluation rule.
- **Alert episodes:** grouped sequences of alert windows using the documented episode-gap rule.
- **Synthetic response:** alert counts before and after controlled sensor perturbations.

The final strategy table below uses the notebook's direct window-mask summary: a recorded event is counted as detected when at least one alert window starts within its recorded interval. Episode-based matching and early-warning analysis are complementary views and can produce different delay/coverage values because their matching rules differ. These definitions should not be mixed when reproducing or comparing tables.

## Main Results

The table below summarizes the latest strategy-level test-mask output available for the study.

| Strategy | Recorded events detected | Alert windows | Test alert rate | Alerts outside recorded events | Outside-event alert rate | Mean detection delay (min) | Alert episodes | Episodes outside recorded events |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Global | 4/4 (100%) | 1,527 | 4.839% | 548 | 1.793% | 6.0 | 77 | 68 |
| Known-state conditional | 3/4 (75%) | 1,194 | 3.784% | 775 | 2.536% | 215.7 | 366 | 361 |
| K-Means k=2 conditional | 2/4 (50%) | 342 | 1.084% | 340 | 1.112% | 2,022.3 | 281 | 280 |
| K-Means k=4 conditional | 2/4 (50%) | 312 | 0.989% | 311 | 1.018% | 184.7 | 251 | 250 |
| GMM k=4 conditional | 4/4 (100%) | 1,849 | 5.859% | 901 | 2.948% | 41.8 | 323 | 315 |
| Hybrid (1h state share) | 4/4 (100%) | 2,534 | 8.030% | 1,558 | 5.097% | 16.1 | 351 | 344 |
| Hybrid (2h state share) | 4/4 (100%) | 2,499 | 7.919% | 1,532 | 5.012% | 29.9 | 351 | 344 |

**How to read the results**

- Global detection flagged all four recorded events and had 77 alert episodes in the current summary.
- Known-state conditional detection produced fewer total alert windows than the global approach, but detected three of four events and had more alerts outside the recorded intervals.
- K-Means conditional variants had lower alert volume, but each detected two of four events and had long mean delays in this event summary.
- GMM k=4 flagged all four events, with more alert windows and outside-event alerts than the global approach.
- Both hybrid variants flagged all four events but produced the largest alert volume and higher outside-event alert rates.
- Consequently, **lower alert volume alone is not evidence of better anomaly detection**. Event coverage, delay, alert burden, and the uncertainty of the event labels must be considered together.

> **Metric caution:** The “outside-event alert rate” is not a confirmed false-alarm rate. Windows outside the four recorded Air Leak intervals are used as a reference set, but they have not all been independently verified as normal. Also, episode-based matching and direct window-mask event coverage use different rules; the reported delay is tied to the direct strategy summary described above.

## Synthetic and Counterfactual Experiments

These experiments are separate from the real-event evaluation and should not be interpreted as physical fault simulations.

### 1. Sensor perturbation: pseudo-Air-Leak

A copy of the test matrix was modified by reducing `TP2_mean` by **0.5 original feature units** in six consecutive five-minute windows (30 minutes). The original test matrix was preserved and the fitted detectors and thresholds were reused.

| Evaluation | Detector | Event windows | Alerts before | Alerts after | New alerts |
|---|---|---:|---:|---:|---:|
| Fixed-state sensor injection | MAD | 6 | 0 | 0 | 0 |
| Fixed-state sensor injection | Robust Mahalanobis | 6 | 3 | 6 | 3 |
| Fixed-state sensor injection | Isolation Forest | 6 | 0 | 0 | 0 |
| Global sensor injection | MAD | 6 | 0 | 0 | 0 |
| Global sensor injection | Robust Mahalanobis | 6 | 0 | 0 | 0 |
| Global sensor injection | Isolation Forest | 6 | 6 | 6 | 0 |

The global Isolation Forest result indicates that all six affected windows were already flagged in the baseline; it did not create new alerts for this injection. The fixed-state Robust Mahalanobis experiment produced three additional alerts. The result demonstrates detector-specific sensitivity under this chosen perturbation, not general detection performance for real Air Leaks.

### 2. Injection-magnitude and duration sensitivity

The notebook also evaluates pressure-drop magnitudes of **0.3, 0.5, and 0.7** original feature units and durations of **15, 30, and 45 minutes** on fresh copies of the baseline test matrix. These experiments reuse existing fitted detectors and training-calibrated thresholds; they do not refit models for each scenario.

Exact sensitivity counts are available in the notebook's `magnitude_sensitivity` and `duration_sensitivity` tables. They should be regenerated from a clean run before being copied into a final thesis table.

### 3. State-share counterfactual

A separate control changes the higher-current-state indicator for six consecutive windows without changing raw sensor values. At thresholds of 0.60, 0.70, and 0.80, both 1-hour and 2-hour share rules produced six alerts from six counterfactual windows in the recorded experiment.

This checks the logic of the state-share rule only. Because sensor values are unchanged, it is **not** evidence that a physical Air Leak was detected.

## State Discovery and Agreement

### Clustering

- K-Means was explored for cluster counts from 2 to 6. K-Means k=2 had a reported silhouette score of 0.6885, but the resulting clusters were strongly imbalanced (approximately 96.01% versus 3.99%). K-Means k=4 was retained for sensitivity analysis, with a reported silhouette score of 0.4770.
- GMM was examined using BIC, with a reported value near -123,476 at k=4 and decreasing BIC over the examined range. Seed-stability analysis reported ARI values of at least 0.93 for k=4–6.
- Cluster IDs are arbitrary partitions and are not interpreted as physical fault labels.

### Descriptive ARI with rule-defined states

| Clustering strategy | Train ARI | Test ARI |
|---|---:|---:|
| K-Means k=2 | 0.1802 | 0.2177 |
| K-Means k=4 | 0.3842 | 0.3098 |
| GMM k=4 | 0.5471 | 0.5785 |

ARI is included as a descriptive measure of agreement with the rule-based state labels. It is not the primary criterion for choosing a clustering method, and it does not measure Air Leak detection accuracy.

## Runtime and Reproducibility

The notebook includes scoring-runtime measurements for the three global detectors, repeated after a warm-up run, and an Isolation Forest sensitivity experiment using 100, 200, and 300 trees. Runtime depends on hardware, package versions, and workload; use the notebook outputs rather than assuming timing is portable across machines.

The current audit reports that the original test matrix remained unchanged during the counterfactual and sensor-injection experiments. A **full clean-kernel, end-to-end notebook execution must still be completed in the environment where the raw dataset is available** before claiming full reproducibility.

## Repository Structure

```text
metropt3-anomaly-detection-study/
├── data/
│   ├── raw/                 # Downloaded source data; not committed if too large
│   └── processed/           # Reproducible derived data, if retained
├── docs/
│   ├── research-proposal.md
│   ├── phase-1-delivery-report.md
│   ├── phase-2-delivery-report.md
│   └── phase-3-delivery-report.md
├── notebooks/
│   └── metropt3_anomaly_detection.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

The exact filenames in the repository should be aligned with the files actually committed. Do not commit temporary notebook backups or machine-specific outputs.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Mohamadzf23/metropt3-anomaly-detection-study.git
cd metropt3-anomaly-detection-study
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Obtain the dataset

Download MetroPT-3 from the [UCI repository](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset) and place the raw CSV at the path expected by the notebook. Keep large raw data files out of Git unless repository policy explicitly allows them.

### 5. Run the notebook

```bash
jupyter notebook
```

Open the notebook under `notebooks/` and run all cells from a fresh kernel, in order. The raw-data path and required package versions must match the actual repository setup. The end-to-end clean-kernel run is part of the final reproducibility audit.

## Limitations

1. **Small number of recorded events:** only four documented Air Leak intervals are used for event-level evaluation.
2. **Incomplete negative ground truth:** test windows outside recorded events are not independently verified as normal; outside-event alert rates are reference-based.
3. **Synthetic perturbations:** a numerical pressure drop does not reproduce the physics of an Air Leak, and a state-indicator counterfactual does not modify sensor readings.
4. **Operating-state shift:** train/test state proportions differ, which can affect conditional detector behavior and test-set alert burden.
5. **Clustering interpretation:** unsupervised clusters do not inherently correspond to physical operating states or faults.
6. **Metric definitions:** direct window-mask coverage and episode-based matching/early-warning metrics may differ. Each result must be interpreted with its documented definition.
7. **Reproducibility:** final claims should be frozen only after a successful clean-kernel run and alignment of notebook outputs, README tables, and technical reports.
8. **Deployment readiness:** the study is an offline research comparison, not a validated real-time safety or maintenance system.

## References

1. UCI Machine Learning Repository. [MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset).
2. The MetroPT dataset for predictive maintenance. *Scientific Data*. [https://doi.org/10.1038/s41597-022-01877-3](https://doi.org/10.1038/s41597-022-01877-3).
3. Scikit-learn documentation. [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/).

---

**Project milestone:** Phases 1 and 2 are complete. Phase 3 detector experiments and strategy comparisons have been implemented, with final clean-kernel reproducibility and repository/documentation alignment remaining before final delivery.
