<p align="center">
  <img src="https://img.shields.io/badge/Project-Research%20Study-blue?style=for-the-badge" alt="Research study" />
  <img src="https://img.shields.io/badge/Phase%201-Complete-success?style=for-the-badge" alt="Phase 1 complete" />
  <img src="https://img.shields.io/badge/Phase%202-Complete-success?style=for-the-badge" alt="Phase 2 complete" />
  <img src="https://img.shields.io/badge/Phase%203-Experimental%20Evaluation-brightgreen?style=for-the-badge" alt="Phase 3 experimental evaluation" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--learn-ML-orange?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
</p>

# MetroPT-3 Unsupervised Anomaly Detection Study

An exploratory research project on unsupervised anomaly detection in industrial air-compressor telemetry using the [MetroPT-3 dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset). The notebook investigates sensor data quality and temporal behavior, builds window-level features, compares statistical and machine-learning detectors, and evaluates whether conditioning detectors on operating states changes alert volume and recorded Air Leak event coverage.

> **Research status:** The final comparison and experiments are implemented in the notebook. A successful clean-kernel run with the raw dataset available is still required before claiming full end-to-end reproducibility. These results are offline research findings—not a validated real-time fault-diagnosis or safety system.

## Table of Contents

- [Research Question](#research-question)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Notebook Workflow](#notebook-workflow)
- [Preprocessing and Features](#preprocessing-and-features)
- [Detection Methods and Strategies](#detection-methods-and-strategies)
- [Evaluation Protocol](#evaluation-protocol)
- [Final Results](#final-results)
- [Synthetic Pressure-Drop Experiment](#synthetic-pressure-drop-experiment)
- [Reproducibility and How to Run](#reproducibility-and-how-to-run)
- [Limitations](#limitations)
- [References](#references)

## Research Question

**Does conditioning unsupervised anomaly detection on compressor operating state reduce alerts compared with a global detector, and which is preferable: rule-based known states or states discovered by clustering?**

The notebook compares four detectors under three main strategies: a global model, conditional detection using rule-defined operating states, and conditional detection using the selected five-component Gaussian Mixture Model (`GMM_k5`). A supplementary 24-hour low-load monitoring rule and controlled synthetic pressure-drop experiments are also evaluated.

The goal is to understand trade-offs between alert volume and coverage of the four recorded Air Leak intervals. The event annotations are useful reference points, but they do not provide complete normal/anomalous labels for the full timeline.

## Repository Structure

The repository is organized as follows:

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

### Where the files go

| File or directory | Purpose |
|---|---|
| `notebooks/metropt3_anomaly_detection.ipynb` | Main analysis notebook, including exploratory analysis, preprocessing, detector experiments, plots, and final comparisons |
| `data/raw/MetroPT3(AirCompressor).csv` | Raw MetroPT-3 CSV input expected by the notebook |
| `data/processed/` | Optional location for derived datasets if the project later saves reproducible intermediate files |
| `docs/research-proposal.md` | Research motivation, questions, and planned methodology |
| `docs/phase-1-delivery-report.md` | Phase 1 findings and exploratory/data-quality work |
| `docs/phase-2-delivery-report.md` | Phase 2 methodology and intermediate development record |
| `docs/phase-3-delivery-report.md` | Phase 3 experiments, evaluation, and interpretation |
| `.gitignore` | Rules for excluding virtual environments, caches, and large/local data files |
| `requirements.txt` | Python package dependencies for running the notebook |

The notebook defines its input path as `../data/raw/MetroPT3(AirCompressor).csv`. Therefore, run it from the `notebooks/` directory context in Jupyter, or preserve the relative directory layout above. The raw CSV is not included in this repository by default; download it separately from UCI.

## Dataset

**Source:** [UCI Machine Learning Repository — MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The notebook's initial inspection reports **1,516,948 rows and 17 columns** in the local CSV. It examines timestamp integrity, duplicate records, missing values, numeric sensor distributions, binary operational variables, sampling intervals, and long temporal gaps. The median timestamp interval is approximately 10 seconds, although sampling is irregular and longer gaps occur.

Four documented Air Leak intervals are used for event-level reference:

| Event | Start | End |
|---|---|---|
| Air Leak 1 | 2020-04-18 00:00 | 2020-04-18 23:59:59 |
| Air Leak 2 | 2020-05-29 23:30 | 2020-05-30 06:00 |
| Air Leak 3 | 2020-06-05 10:00 | 2020-06-07 14:30 |
| Air Leak 4 | 2020-07-15 14:30 | 2020-07-15 19:00 |

These intervals are not a complete ground-truth annotation of all observations.

## Notebook Workflow

The notebook is the source of truth for the implemented analysis. Its main stages are:

1. **Initial data inspection:** schema, data types, missing values, duplicates, numeric distributions, binary variables, and timestamp ordering.
2. **Temporal exploration:** sampling intervals and gaps, pressure behavior, extreme `DV_pressure` values, and their temporal context.
3. **Failure-window investigation:** compare sensor behavior within the four recorded Air Leak intervals without treating every extreme value as a confirmed fault.
4. **Window construction and preprocessing:** split recording segments at gaps greater than 60 seconds, aggregate into five-minute windows, and retain windows with at least 25 raw observations.
5. **Feature and operating-state analysis:** build window-level sensor summaries and compare rule-defined states with states discovered by clustering.
6. **Detector experiments:** fit and compare statistical and machine-learning anomaly detectors.
7. **Strategy evaluation:** compare global, known-state conditional, and `GMM_k5` conditional masks on the same chronological test partition.
8. **Supplementary experiments:** evaluate a 24-hour low-load monitor and inject controlled pressure drops into copies of the test matrix.
9. **Final interpretation:** report event coverage and alert burden while documenting what the available labels can and cannot establish.

## Preprocessing and Features

The final detector comparison uses a chronological split with boundary **2020-04-18 00:00:00**:

| Item | Final notebook setting |
|---|---:|
| Window length | 5 minutes |
| Minimum raw observations per retained window | 25 |
| Recording-gap segmentation threshold | 60 seconds |
| Training windows | 18,575 |
| Test windows | 31,556 |
| Total usable windows | 50,131 |
| Primary score threshold | 99.5th percentile of training scores |
| Minimum support for a conditional state model | 200 training windows; otherwise use the detector's global fallback |

The six primary continuous window-level mean features are:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is excluded from the primary detector feature set because it is almost perfectly correlated with `TP3` in the notebook's analysis. Operating-state labels, cluster assignments, and event annotations are not used as detector input features.

Scaling and detector calibration are fit using training data only. The chronological test partition is reserved for evaluation. The test feature matrix is also checked after synthetic experiments to verify that the original matrix remains unchanged.

## Detection Methods and Strategies

### Detectors

| Detector | Summary |
|---|---|
| **MAD** | Feature-wise robust deviation based on medians and median absolute deviations, combined into a window-level score |
| **Robust Mahalanobis** | Multivariate distance based on a robust covariance estimate (`MinCovDet`) |
| **Isolation Forest** | Tree-based isolation detector; scores are oriented so larger values indicate more anomalous observations |
| **Local Outlier Factor (LOF)** | Local-density anomaly detector evaluated alongside the other detectors in the final strategy comparison |

The main threshold is calibrated at the **99.5th percentile of training scores**. This is a calibration target, not a guarantee that the test alert rate will be 0.5%; distribution shift and conditional scoring can change test alert rates.

### Strategies

- **Global:** use one detector fitted and calibrated on the training reference set.
- **Known-state conditional:** use rule-defined operating states based on the window-level `COMP_mean` value.
- **`GMM_k5` conditional:** use states assigned by the selected five-component Gaussian Mixture Model.
- **Hybrid monitor:** combine a conditional detector's alerts with a trailing 24-hour low-load-run monitor. This is supplementary and did not add test alerts in the final run.

Earlier exploratory sections also investigate clustering configurations and intermediate strategies. The final detector-by-detector table below is from the notebook's final comparison section and uses `GMM_k5` as the selected discovered-state configuration.

## Evaluation Protocol

The notebook reports:

- **Alert windows and test alert rate:** the number and fraction of test windows flagged.
- **Recorded-event coverage:** the number of the four documented Air Leak intervals overlapped by at least one alert window.
- **Alerts outside recorded events:** alerts outside the four intervals. This is a reference-based measure, **not a verified false-positive rate**, because the rest of the timeline is not comprehensively labelled normal.
- **Event lead-time context:** alerts are examined in the 24 hours before and during each event. The current calculation can include alerts during an event, so it must not be described as pure early-warning time.
- **Synthetic response:** score changes and threshold crossings after controlled pressure-drop perturbations.

## Final Results

The following values are taken from the notebook's **Final Results and Interpretation** table. All strategies use the same test set of 31,556 windows.

| Detector | Strategy | Alert windows | Test alert rate | Recorded events detected |
|---|---|---:|---:|---:|
| MAD | Global | 1,377 | 4.3637% | 3/4 |
| MAD | Known-state conditional | 186 | 0.5894% | 1/4 |
| MAD | `GMM_k5` conditional | 1,569 | 4.9721% | 4/4 |
| Robust Mahalanobis | Global | 1,377 | 4.3637% | 3/4 |
| Robust Mahalanobis | Known-state conditional | 187 | 0.5926% | 2/4 |
| Robust Mahalanobis | `GMM_k5` conditional | 319 | 1.0109% | 3/4 |
| Isolation Forest | Global | 1,510 | 4.7851% | 4/4 |
| Isolation Forest | Known-state conditional | 405 | 1.2834% | 2/4 |
| Isolation Forest | `GMM_k5` conditional | 622 | 1.9711% | 3/4 |
| LOF | Global | 1,536 | 4.8675% | 4/4 |
| LOF | Known-state conditional | 1,314 | 4.1640% | 4/4 |
| LOF | `GMM_k5` conditional | 1,350 | 4.2781% | 4/4 |

### Interpretation

- **MAD:** `GMM_k5` detected all four recorded events but raised more alerts than the global strategy. Known-state conditioning greatly reduced alert volume, but detected only one event.
- **Robust Mahalanobis:** `GMM_k5` detected three events—the same number as the global model—while reducing alert windows from 1,377 to 319. This is the clearest reduction in alert volume without reducing event coverage relative to the global baseline in this comparison.
- **Isolation Forest:** `GMM_k5` reduced alert windows from 1,510 to 622, while coverage decreased from four events to three. Known-state conditioning reduced alerts further but detected only two events.
- **LOF:** all three strategies detected all four recorded events. Known-state conditioning produced 1,314 alerts compared with 1,536 for global detection, while `GMM_k5` produced 1,350.

There is no universally best strategy across all detectors. Lower alert volume is not automatically better if it comes with missed recorded events.

### 24-hour low-load hybrid monitor

The notebook's final monitor uses the longest continuous low-load run within each trailing 24-hour window. Its raw training-derived threshold was 35 minutes, with a tie-adjusted operational threshold of 30 minutes. However, its training alert rate was **21.1448%**, not the intended 0.5%, and it produced **zero test alerts**. As a result, hybrid test masks were identical to their corresponding conditional masks. The current experiment does not demonstrate incremental benefit from the hybrid monitor; its threshold calibration needs further work.

## Synthetic Pressure-Drop Experiment

The final synthetic experiment uses five fixed random seeds, six consecutive five-minute windows per trial, and a `TP2_mean` reduction of **0.5 original feature units**. Selected windows were not flagged by any global detector before injection and did not overlap the recorded Air Leak intervals. The original test matrix is preserved, and fitted models and thresholds are reused.

| Detector | Mean score change | Injected-window scores increased | New alerts on injected windows |
|---|---:|---:|---:|
| Isolation Forest | 0.00595 | 100% | 0 |
| LOF | 0.37006 | 100% | 0 |
| MAD | 9.48879 | 100% | 0 |
| Robust Mahalanobis | 0.87235 | 83.33% | 0 |

Although scores changed, **none of the detectors generated a new alert on the injected windows**. This experiment therefore does not demonstrate successful detection of the tested synthetic pressure drop. It is a sensitivity check for one specific perturbation, not a physical simulation of an Air Leak or proof of general fault-detection performance.

## Reproducibility and How to Run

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

If `requirements.txt` is present and up to date:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The notebook imports Python packages including NumPy, pandas, Matplotlib, Seaborn, SciPy, scikit-learn, and IPython/Jupyter. Keep `requirements.txt` aligned with the package versions used for the final clean run.

### 4. Download the raw dataset

Download MetroPT-3 from the [UCI dataset page](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset) and place the CSV at:

```text
data/raw/MetroPT3(AirCompressor).csv
```

Do not commit the raw data if it is too large or its redistribution is not intended. The notebook expects the relative path `../data/raw/MetroPT3(AirCompressor).csv`.

### 5. Launch Jupyter and run the notebook

From the repository root:

```bash
jupyter notebook
```

Open `notebooks/metropt3_anomaly_detection.ipynb` and run the cells in order using a fresh kernel. Ensure the dataset path resolves correctly. Review any errors and regenerate the result tables before publishing results.

### Final reproducibility checklist

- [ ] Confirm the raw CSV is present at the expected path.
- [ ] Confirm the installed package versions and update `requirements.txt` if needed.
- [ ] Restart the kernel and run every cell in order.
- [ ] Confirm the final split contains 18,575 training windows and 31,556 test windows.
- [ ] Confirm final result tables match the README and Phase 3 report.
- [ ] Recheck the synthetic experiment's assertion that the original test matrix remains unchanged.
- [ ] Do not describe outside-event alerts as confirmed false positives.
- [ ] Do not describe the current hybrid monitor as validated; its training alert rate missed its intended calibration target.

## Limitations

1. **Only four recorded events:** event-level conclusions are based on four documented Air Leak intervals.
2. **Incomplete normal labels:** windows outside those intervals are not comprehensively confirmed normal; outside-event alert rates are not verified false-positive rates.
3. **Operating-state distribution shift:** train and test state proportions differ, which can affect conditional detector behavior and alert burden.
4. **Synthetic injection realism:** changing `TP2_mean` is a controlled perturbation, not a physical simulation of an Air Leak. In the final experiment, no new alerts were produced on the injected windows.
5. **Hybrid monitor calibration:** the monitor's training alert rate was 21.1448%, substantially above the intended 0.5%, and it produced no test alerts.
6. **Lead-time interpretation:** the event lead-time window includes alerts during events, so it is not equivalent to strictly pre-event warning time.
7. **Reproducibility:** the notebook should be executed end-to-end from a clean kernel before final publication.
8. **Deployment readiness:** this is an offline research study, not a validated real-time maintenance or safety system.

## References

1. UCI Machine Learning Repository. [MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset).
2. *The MetroPT dataset for predictive maintenance*. **Scientific Data**. [https://doi.org/10.1038/s41597-022-01877-3](https://doi.org/10.1038/s41597-022-01877-3).
3. Scikit-learn documentation: [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/).
