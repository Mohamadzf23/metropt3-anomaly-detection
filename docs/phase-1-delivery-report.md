# Phase 1 Delivery Report
## MetroPT-3: Initial Dataset Investigation and Research Design

## 1. Project Overview

Phase 1 established the initial research basis for unsupervised anomaly detection using the MetroPT-3 air-compressor dataset. The work focused on understanding the raw data, checking data quality and temporal continuity, characterizing sensor measurements, investigating cross-sensor relationships, and examining the four documented Air Leak intervals.

The purpose of this phase was exploratory. It was not intended to establish final detector performance, prove that individual observations were faults, or select a winning anomaly-detection algorithm.

Following the client's preferred research direction, the subsequent implementation compares global anomaly detection with detection conditioned on rule-defined and clustering-discovered operating states. The direction may be updated if feedback from the academic supervisor changes the agreed scope.

## 2. Work Completed

The Phase 1 notebook includes the following activities:

- Loaded and inspected the raw CSV structure, column names, data types, and descriptive statistics.
- Checked missing values, exact duplicate rows, invalid timestamps, duplicate timestamps, infinite values, and constant numeric features.
- Examined timestamp intervals and identified long recording gaps.
- Characterized continuous sensor distributions, including skewness and extreme values.
- Inspected the binary operational signals and their frequency distributions.
- Investigated abrupt consecutive changes in `DV_pressure`.
- Examined high `DV_pressure` observations using an explicitly exploratory threshold.
- Reviewed the four documented Air Leak intervals and compared their sensor statistics with full-dataset statistics.
- Investigated the relationships between `TP2`, `H1`, `TP3`, `Reservoirs`, motor current, and operational indicators.
- Inspected repeated forward and reverse `TP2`/`H1` transition patterns and checked whether these patterns coincided with the documented Air Leak periods.
- Documented the preliminary findings, assumptions, and limitations that inform the later preprocessing and evaluation protocol.

## 3. Dataset Overview

The inspected local dataset contains **1,516,948 records and 17 columns**. It spans from `2020-02-01 00:00:00` to `2020-09-01 03:59:50`.

**Dataset source:** [UCI Machine Learning Repository — MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)

The columns include a timestamp, an index-like column (`Unnamed: 0`), seven continuous-valued sensor measurements, and eight binary operational signals.

| Category | Variables |
|---|---|
| Continuous measurements | `TP2`, `TP3`, `H1`, `DV_pressure`, `Reservoirs`, `Oil_temperature`, `Motor_current` |
| Binary operational signals | `COMP`, `DV_eletric`, `Towers`, `MPG`, `LPS`, `Pressure_switch`, `Oil_level`, `Caudal_impulses` |
| Index/time fields | `timestamp`, `Unnamed: 0` |

The `Unnamed: 0` column is treated as an index-like field, not as a sensor feature. Its values increase by 10 per row in the inspected file, but its provenance is not established by the exploratory analysis.

## 4. Initial Data-Quality Assessment

### 4.1 Structural and value checks

The notebook reported:

| Check | Result |
|---|---:|
| Raw records | 1,516,948 |
| Columns | 17 |
| Missing values in inspected columns | 0 |
| Exact duplicate rows | 0 |
| Invalid timestamps | 0 |
| Duplicate timestamps | 0 |
| Infinite numeric values | 0 |
| Constant numeric columns | 0 |

These checks indicate that the inspected file has no missing values or exact duplicate rows under the checks performed. They do **not** prove that every sensor value is physically valid or that every unusual observation is an anomaly.

### 4.2 Binary-signal imbalance

All eight identified binary signals contain only `0` and `1` in the inspected dataset. Their frequencies are not balanced. For example, `LPS` equals `1` in 5,188 records, approximately 0.34% of the dataset.

A rare binary state is not automatically anomalous: its meaning depends on the signal definition and operational context. Binary-state rarity should therefore not be used as a standalone fault criterion.

## 5. Temporal Characteristics and Recording Gaps

The median interval between consecutive timestamps is **10 seconds**, consistent with a nominal sampling interval of approximately 0.1 Hz in the inspected CSV. The actual series is not perfectly regular.

| Temporal diagnostic | Result |
|---|---:|
| Median interval | 10 seconds |
| Intervals longer than 10 seconds | 51,147 |
| Intervals longer than 60 seconds | 331 |
| Largest observed gap | 172,918 seconds (approximately 48 hours) |

The notebook grouped observed intervals as follows:

| Interval between records | Number of gaps |
|---|---:|
| Up to 10 seconds | 1,465,800 |
| More than 10 and up to 60 seconds | 50,816 |
| More than 1 and up to 5 minutes | 56 |
| More than 5 minutes and up to 1 hour | 115 |
| More than 1 hour and up to 24 hours | 155 |
| More than 24 hours | 5 |

These gaps matter when calculating consecutive changes, durations, event boundaries, and lead times. The later preprocessing phase therefore treats long gaps explicitly rather than assuming a uniformly sampled series.

The UCI dataset page was noted to contain inconsistent descriptions of sampling frequency. The local timestamp intervals support a nominal interval of approximately 10 seconds for this file, but the original acquisition and preprocessing history was not independently verified in Phase 1.

## 6. Sensor Distributions and Relationships

### 6.1 Descriptive statistics

`DV_pressure` has a strongly right-skewed distribution. Its mean is approximately `0.056`, while its median is `-0.020`; its observed maximum is `9.844`, and its skewness is approximately `5.721`.

| Feature | Mean | Median | Standard deviation | Minimum | Maximum | Skewness |
|---|---:|---:|---:|---:|---:|---:|
| `TP2` | 1.368 | -0.012 | 3.251 | -0.032 | 10.676 | 1.986 |
| `TP3` | 8.985 | 8.960 | 0.639 | 0.730 | 10.302 | -0.877 |
| `H1` | 7.568 | 8.784 | 3.333 | -0.036 | 10.288 | -1.765 |
| `DV_pressure` | 0.056 | -0.020 | 0.382 | -0.032 | 9.844 | 5.721 |
| `Reservoirs` | 8.985 | 8.960 | 0.638 | 0.712 | 10.300 | -0.886 |
| `Oil_temperature` | 62.644 | 62.700 | 6.516 | 15.400 | 89.050 | -0.046 |
| `Motor_current` | 2.050 | 0.045 | 2.302 | 0.020 | 9.295 | 0.449 |

The mean–median difference and positive skewness of `DV_pressure` indicate that relatively high values affect its distribution. Such values warrant investigation but cannot be interpreted as confirmed faults based on magnitude alone.

### 6.2. Strongly correlated features

The correlation audit identified two particularly strong relationships:

| Feature pair | Correlation |
|---|---:|
| `TP3` and `Reservoirs` | 0.999993 |
| `TP2` and `H1` | -0.961269 |

A separate direct comparison found that `TP3` and `Reservoirs` were exactly equal in 33.1583% of observations and differed by no more than 0.01 in 99.9662% of observations.

The near-duplicate relationship between `TP3` and `Reservoirs` makes redundant information a material feature-selection concern. Later modelling excludes `Reservoirs` from the primary continuous feature set. The strong negative relationship between `TP2` and `H1` also suggests that correlated sensor behavior must be considered when interpreting multivariate anomaly scores.

### 6.3. Relationships can vary across event periods

The notebook compared `TP2`–`H1` correlations within the four documented Air Leak intervals. The observed values differed across periods:

| Documented interval | `TP2`–`H1` correlation | `TP3`–`Reservoirs` correlation |
|---|---:|---:|
| Air Leak 1 | -0.7769 | 0.999863 |
| Air Leak 2 | -0.7271 | 0.999964 |
| Air Leak 3 | 0.0135 | 0.999983 |
| Air Leak 4 | -0.7757 | 0.999999 |

This is a descriptive observation about the selected intervals, not proof that the Air Leak caused the correlation changes. It supports examining sensor relationships in operational context rather than assuming a single relationship holds uniformly across all periods.

## 7. Exploratory Investigation of `DV_pressure`

### 7.1. Abrupt changes

The notebook calculated absolute consecutive changes in `DV_pressure` and inspected the largest changes alongside other sensor measurements and `COMP`. Several of the largest changes were short-lived and were not consistently accompanied by a change in `COMP`.

This reinforces the need to account for temporal context and multiple signals when investigating extreme measurements. It does not establish whether individual changes represent sensor artifacts, normal switching behavior, or equipment faults.

### 7.2. Exploratory high-pressure threshold

An exploratory threshold of `DV_pressure >= 5` identified **351 observations**, which were grouped into **350 candidate events** using a maximum gap of 60 seconds. Of these candidate events, 349 contained one observation and one contained two observations.

| Diagnostic | Result |
|---|---:|
| Observations with `DV_pressure >= 5` | 351 |
| Candidate events after grouping | 350 |
| Candidate events with one observation | 349 |
| Candidate events with two observations | 1 |

This threshold was an exploratory diagnostic, not a calibrated anomaly detector. The threshold-generated candidates were not confirmed failures and were not treated as ground-truth anomaly labels.

The threshold also did not characterize the four documented Air Leak intervals consistently: no observations within those intervals reached `DV_pressure >= 5` in the Phase 1 inspection. The maximum `DV_pressure` values reported for Air Leak 1–4 were approximately `2.064`, `2.120`, `2.332`, and `0.008`, respectively. Therefore, a single high-pressure cutoff cannot be assumed to identify all documented Air Leak behavior.

## 8. Documented Air Leak Periods

The initial investigation used the following four intervals as contextual references:

| Event | Start | End | Raw records in interval |
|---|---|---|---:|
| Air Leak 1 | `2020-04-18 00:00:00` | `2020-04-18 23:59:59` | 8,663 |
| Air Leak 2 | `2020-05-29 23:30:00` | `2020-05-30 06:00:00` | 2,360 |
| Air Leak 3 | `2020-06-05 10:00:00` | `2020-06-07 14:30:00` | 17,315 |
| Air Leak 4 | `2020-07-15 14:30:00` | `2020-07-15 19:00:00` | 1,622 |

The raw-record counts above describe the number of observations whose timestamps fall inside each interval. They are not window counts and do not indicate whether an anomaly detector detected the event.

The sensor summaries showed that the intervals do not all share the same `DV_pressure` behavior. Air Leak 1–3 had median `DV_pressure` values around `2.000`, `2.050`, and `2.104`, while Air Leak 4 had a median around `-0.008`. This difference is an important reason to avoid treating one sensor threshold as a universal Air Leak signature.

The intervals provide event-level context, but they do not supply complete observation-level labels. Observations outside the intervals cannot automatically be assumed normal, and temporal overlap alone is not evidence of successful detection.

## 9. Recurrent `TP2`/`H1` Transition Patterns

The notebook also examined recurring transitions where `TP2` changed from a high value to a low value while `H1` changed from a low value to a high value, and the reverse pattern.

The forward pattern was observed 9,100 times under the explicitly defined conditions. The reverse pattern was observed 104 times. Most forward transitions occurred with `COMP = 1` and `DV_eletric = 0`; all 104 reverse transitions in the inspected set occurred with `COMP = 0` and `DV_eletric = 1`.

Only two of the forward-pattern transitions fell inside the four documented intervals: one in Air Leak 2 and one in Air Leak 4. No matching forward transitions were found in Air Leak 1 or Air Leak 3 under that exact pattern definition.

These counts demonstrate that the pattern is recurrent in the overall dataset and therefore should not automatically be labelled a fault. They are counts of matches to an explicitly defined transition rule, not validated anomaly detections.

## 10. Preliminary Research Direction

The findings motivated the subsequent comparison of three detection configurations:

1. **Global detection:** one detector fitted without partitioning the training population by operating state.
2. **Known-state conditional detection:** separate detectors or scoring procedures based on rule-defined states.
3. **Discovered-state conditional detection:** separate detectors or scoring procedures based on states discovered through K-Means or GMM.

The primary planned anomaly-detection methods are:

- MAD-based Robust Z-Score.
- Robust Mahalanobis distance using Minimum Covariance Determinant (MCD).
- Isolation Forest.

The later workflow also investigates state-distribution monitoring as a supplementary hybrid strategy. These choices were motivated by the Phase 1 observations; Phase 1 itself does not demonstrate that any configuration or detector is superior.

## 11. Methodological Considerations and Limitations

The initial investigation established several precautions for later phases:

- **Temporal irregularity:** recording gaps must be respected when constructing windows and measuring event timing.
- **Feature redundancy:** `Reservoirs` is nearly duplicated by `TP3` and should not be included alongside it without a justified reason.
- **Extreme values:** extreme values should be investigated, not automatically removed or labelled anomalous.
- **Operational context:** transitions in pressure signals can recur during ordinary operation.
- **Incomplete ground truth:** documented Air Leak intervals are contextual references, not complete labels for every observation.
- **Threshold limitations:** the exploratory `DV_pressure >= 5` rule does not capture all four documented Air Leak intervals.
- **Relationship variation:** sensor relationships can differ between the selected intervals.
- **Binary-signal imbalance:** rare binary values are not automatically faults.
- **Reproducibility:** subsequent data transformations, state discovery, and thresholds must be documented and fitted without using test-period information.

No observations were removed as a result of the Phase 1 exploratory anomaly checks, and no final detector performance claim is made in this report.

## 12. Phase 1 Status and Handover

Phase 1 completed the initial dataset investigation and prepared the research design for subsequent implementation. It established the raw-data dimensions, data-quality checks, sampling irregularities, sensor distribution and correlation findings, exploratory pressure-transition analysis, and the limitations of interpreting the four documented Air Leak intervals.

The next phases carry forward these findings into a documented window-construction procedure, chronological train/test split, operating-state analysis, and comparative unsupervised anomaly-detection experiments.

**Phase 1 status:** Initial dataset investigation and research-design groundwork completed.

**Phase 2 handover:** Temporal segmentation, five-minute window construction, quality filtering, feature preparation, and operating-state analysis.

**Final anomaly-detection evaluation:** Not a Phase 1 deliverable; no detector superiority or final performance metric is claimed here.

## References

1. UCI Machine Learning Repository. *MetroPT-3 Dataset*. https://archive.ics.uci.edu/dataset/791/metropt+3+dataset
2. *The MetroPT dataset for predictive maintenance*. Scientific Data. https://doi.org/10.1038/s41597-022-01877-3
3. Scikit-learn documentation. https://scikit-learn.org/stable/
