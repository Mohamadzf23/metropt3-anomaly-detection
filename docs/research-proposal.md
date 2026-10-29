# Research Proposal and Final Study Record
## State-Conditional Unsupervised Anomaly Detection in MetroPT-3

> **Document status:** This document preserves the original research direction and adds a final-results record based on the notebook's final analysis section. The notebook remains the source of truth for numerical results. A clean-kernel, end-to-end rerun is still required before claiming full reproducibility.

## 1. Problem statement

Industrial sensor measurements vary with equipment operating condition. A pattern that is unusual in one state may be expected in another. A global anomaly detector may therefore generate alerts during legitimate operating changes, while a conditional detector uses a state-specific reference distribution. Conditional models also introduce risks: small state-specific samples, shifting state proportions, and instability in state assignments can weaken their reliability.

This study investigates how operating-state conditioning changes unsupervised anomaly detection in the MetroPT-3 air-compressor dataset. It compares global detectors, detectors conditioned on rule-defined states, and detectors conditioned on clustering-discovered states. A hybrid configuration combines conditional alerts with a rolling low-load-run monitoring rule.

The study does not assume in advance that conditional detection is superior. The question is evaluated empirically.

## 2. Research objectives

- Construct a reproducible workflow for temporal segmentation, five-minute aggregation, and feature engineering.
- Compare global and state-conditional unsupervised anomaly detection on a common chronological test set.
- Compare rule-defined operating states with clustering-discovered representations.
- Evaluate alert volume, alert rate, overlap with recorded events, and alerts outside recorded event intervals.
- Test detector responses to a controlled synthetic pressure perturbation without modifying the original test matrix.
- Evaluate whether a supplementary operating-state monitor contributes alerts beyond conditional detectors.
- Document limitations from incomplete event labels, a small number of recorded events, and synthetic experiment assumptions.

## 3. Research questions

1. How does conditioning on operating state change the number of alerts and recorded-event coverage compared with global detection?
2. How do known-state conditional models compare with the selected clustering-based conditional model?
3. How do MAD Robust Z-Score, Robust Mahalanobis, Isolation Forest, and LOF differ under the evaluated strategies?
4. Does a controlled pressure-drop perturbation cause new alerts under the existing training-calibrated thresholds?
5. Does the 24-hour low-load-run monitor add useful test alerts when combined with the conditional detectors?
6. How should conclusions be qualified when only four Air Leak intervals are available and non-event periods are not comprehensively labelled?

## 4. Dataset and preprocessing

The inspected local dataset contains 1,516,948 records and 17 columns, spanning 1 February to 1 September 2020. The source is the [UCI Machine Learning Repository MetroPT-3 dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset). The notebook reports no missing raw fields, invalid timestamps, duplicate timestamps, exact duplicate rows, infinite numeric values, or constant numeric columns under the checks performed. Those checks do not establish that every measurement is physically valid.

The preprocessing workflow:

1. Sorts records by timestamp.
2. Starts a new segment when a temporal gap exceeds 60 seconds.
3. Aggregates measurements into five-minute windows within segments.
4. Retains windows with at least 25 raw observations.
5. Creates window-level summary features and metadata.
6. Uses a chronological split boundary of `2020-04-18 00:00:00`.

The canonical saved counts are 50,131 usable windows, with 18,575 training windows and 31,556 test windows. Earlier notebook diagnostics contain inconsistent descriptions of a boundary-crossing window; the canonical counts should be reconfirmed in a clean-kernel run.

## 5. Feature construction

The principal detector matrix uses six continuous five-minute mean features:

- `TP2_mean`
- `TP3_mean`
- `H1_mean`
- `DV_pressure_mean`
- `Oil_temperature_mean`
- `Motor_current_mean`

`Reservoirs` is excluded because its reported correlation with `TP3` is approximately 0.99999. Event annotations and operating-state labels are metadata, not detector inputs. Scaling and model fitting are intended to use training data only; the fitted transformations are then applied unchanged to test data.

## 6. Operating-state representations

### 6.1 Rule-defined states

The final analysis uses `COMP_mean` to define three states:

- **Off:** `COMP_mean == 0`.
- **On:** `COMP_mean == 1`.
- **Transition:** `0 < COMP_mean < 1`.

These labels describe the control signal aggregated within a window; they are not verified physical load labels. The notebook also contains an earlier exploratory four-state profile using motor-current behavior. That profile must not be conflated with the final three-state rule.

### 6.2 Discovered states

The final analysis selects `GMM_k5`, a five-component Gaussian Mixture Model, using the documented training-only stability/BIC procedure. Earlier notebook sections report K-Means and lower-component GMM experiments; these remain intermediate or exploratory analyses and are not the selected configuration in the final comparison.

Cluster identifiers are model-specific. Agreement with rule-defined states is descriptive and does not prove that a cluster corresponds to a physically correct compressor state.

## 7. Anomaly detectors and thresholding

The final comparison includes:

- **MAD Robust Z-Score**, using robust feature-wise reference statistics.
- **Robust Mahalanobis distance**, based on a robust Minimum Covariance Determinant estimate.
- **Isolation Forest**, with score orientation such that larger values indicate greater anomaly score.
- **Local Outlier Factor (LOF)**, included in the final global and conditional comparison.

The primary threshold is the 99.5th percentile of training anomaly scores. Thresholds are estimated from training scores and held fixed for test scoring. The final comparison includes global detection, known-state conditional detection, GMM_k5 conditional detection, and two hybrid variants that OR the conditional alert mask with a 24-hour low-load-run monitor.

## 8. Final results from the notebook

All figures below are from the final analysis section and use the same 31,556-window test set.

| Detector | Strategy | Alert windows | Alert rate | Recorded events detected |
|---|---|---:|---:|---:|
| MAD | Global | 1,377 | 4.3637% | 3/4 |
| MAD | Known-state conditional | 186 | 0.5894% | 1/4 |
| MAD | GMM_k5 conditional | 1,569 | 4.9721% | 4/4 |
| Robust Mahalanobis | Global | 1,377 | 4.3637% | 3/4 |
| Robust Mahalanobis | Known-state conditional | 187 | 0.5926% | 2/4 |
| Robust Mahalanobis | GMM_k5 conditional | 319 | 1.0109% | 3/4 |
| Isolation Forest | Global | 1,510 | 4.7851% | 4/4 |
| Isolation Forest | Known-state conditional | 405 | 1.2834% | 2/4 |
| Isolation Forest | GMM_k5 conditional | 622 | 1.9711% | 3/4 |
| LOF | Global | 1,536 | 4.8675% | 4/4 |
| LOF | Known-state conditional | 1,314 | 4.1640% | 4/4 |
| LOF | GMM_k5 conditional | 1,350 | 4.2781% | 4/4 |

### 8.1 Interpretation

No single strategy is best across all detector families.

- Known-state conditioning reduces alert volume for each detector in this table. However, recorded-event coverage falls for MAD, Robust Mahalanobis, and Isolation Forest.
- For Robust Mahalanobis, GMM_k5 conditioning reduces alerts from 1,377 to 319 while retaining three-of-four event coverage, matching its global baseline.
- For Isolation Forest, GMM_k5 conditioning reduces alerts from 1,510 to 622, but coverage falls from four events to three.
- For MAD, GMM_k5 conditioning increases alerts relative to global detection while increasing coverage from three events to four.
- For LOF, all three strategies detect all four events; known-state conditioning produces fewer alerts than global detection.

These findings support detector-specific conclusions rather than a general claim that conditional detection is always better.

## 9. Synthetic pressure-drop experiment

The final experiment uses five fixed random seeds. Each trial modifies `TP2_mean` by a drop of 0.5 original feature units in six consecutive five-minute windows. The selected windows were not flagged by any global detector before injection and did not overlap the four recorded Air Leak intervals. The original test matrix is preserved, and existing models and thresholds are reused.

| Detector | Mean score change | Mean injected scores increased | Mean new alerts on injected windows |
|---|---:|---:|---:|
| Isolation Forest | 0.00595 | 100.00% | 0 |
| LOF | 0.37006 | 100.00% | 0 |
| MAD | 9.48879 | 100.00% | 0 |
| Robust Mahalanobis | 0.87235 | 83.33% | 0 |

The perturbation changed scores but did not produce new alerts on the injected windows at the current thresholds. This experiment therefore does not demonstrate successful detection of the synthetic perturbation. It is a controlled feature-level test, not a physical simulation of an air leak.

## 10. Operating-state monitor and hybrid result

The 24-hour longest-continuous-low-load-run monitor has a raw training-derived threshold of 35 minutes and a tie-adjusted operational threshold of 30 minutes. The saved output reports a 21.1448% training alert rate and zero test alerts.

The monitor therefore does not meet the intended 0.5% training alert rate in the saved result. Since it generates no test alerts, the hybrid strategies are identical to the corresponding conditional strategies on the test set. The current outputs do not establish an incremental benefit from hybrid monitoring. Threshold calibration and tie handling require further validation.

## 11. Evaluation terminology

Four recorded Air Leak intervals are used for event-level evaluation. An event is counted as detected when at least one alert window overlaps the recorded interval under the final event-mask rule.

Alerts outside recorded event intervals are reported as **outside-event alerts**, not verified false positives. The rest of the timeline has not been comprehensively labelled as normal, and unrecorded anomalies may exist.

The final notebook's lead-time diagnostic can include alerts occurring during an event; its median should not be described as pure pre-event warning time without restricting the calculation to alerts before event onset.

## 12. Limitations

1. **Small event sample:** four recorded events are insufficient for strong generalization claims.
2. **Incomplete ground truth:** absence of a recorded event does not establish normal operation.
3. **Synthetic experiment scope:** one aggregated feature is modified; this does not reproduce the physical mechanisms of an air leak.
4. **Hybrid monitor calibration:** the saved training alert rate is 21.1448%, not the intended 0.5%, and no test alerts are generated.
5. **Reproducibility:** saved outputs and execution counts do not substitute for a clean-kernel end-to-end rerun.
6. **Intermediate notebook material:** earlier sections contain older state configurations, metrics, and methodological descriptions. The final section should be treated as the latest analysis, while historical claims should be labelled accordingly.

## 13. Conclusion

The final results show that state conditioning changes the alert–coverage trade-off, but do not support a universal claim that it improves anomaly detection. Known-state conditioning sharply reduces alert counts at the cost of lower recorded-event coverage for several detectors. GMM_k5 conditioning is particularly favorable for Robust Mahalanobis in the current comparison, while LOF retains four-event coverage under all three primary strategies with a modest reduction in alerts under known-state conditioning.

The synthetic pressure-drop experiment produced score changes but no new alerts, and the hybrid monitor produced no test alerts. Both should be reported as limitations of the current implementation rather than successful demonstrations.

## References

- [UCI Machine Learning Repository — MetroPT-3 Dataset](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset)
- [The MetroPT dataset for predictive maintenance, *Scientific Data*](https://doi.org/10.1038/s41597-022-01877-3)
