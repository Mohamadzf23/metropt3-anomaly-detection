# Phase 3 Delivery Report — Conditional Unsupervised Anomaly Detection

**Project:** MetroPT-3 Unsupervised Anomaly Detection  
**Evidence basis:** saved source cells and outputs in `metropt3_anomaly_detection(20261028-231014).ipynb`  
**Status:** detector and strategy comparisons are documented from the saved outputs. A clean-kernel end-to-end reproducibility audit remains pending; several earlier notebook cells contain stale or inconsistent outputs and should be reconciled before final thesis submission.

---

## 1. Research question

The phase evaluates whether conditioning unsupervised anomaly detection on compressor operating state reduces alert burden compared with a global detector, and how known-state rules compare with states discovered through clustering. It also evaluates whether combining conditional alerts with rolling operating-state-share monitoring changes recorded-event coverage and alert burden.

The tested algorithms are:

- Robust Z-score based on Median Absolute Deviation (MAD)
- Robust Mahalanobis distance using Minimum Covariance Determinant (MCD)
- Isolation Forest

LOF is mentioned in the planned framework but is not represented in the final strategy comparison outputs summarized here; it must not be claimed as an evaluated method unless a complete result table is produced.

## 2. Evaluation design

### 2.1 Data and features

The final strategy table evaluates the same **31,556 test windows**. The model input is the six continuous five-minute mean features: `TP2_mean`, `TP3_mean`, `H1_mean`, `DV_pressure_mean`, `Oil_temperature_mean`, and `Motor_current_mean`. Event labels and state metadata are not detector features.

The chronological boundary is `2020-04-18 00:00:00`; training contains 18,575 windows. Scaling and anomaly-score thresholds are intended to be estimated using training data only and then held fixed during test evaluation.

### 2.2 Strategies

1. **Global:** one detector fitted to the training population.
2. **Known-state conditional:** state-specific detectors for the three-state `COMP_mean` rule (`COMP_mean = 0`, `COMP_mean = 1`, or transitional).
3. **Discovered-state conditional:** state-specific detectors for K-Means k=2, K-Means k=4, or GMM k=4 labels.
4. **Hybrid:** the known-state conditional alert mask combined with a rolling GMM higher-current-state-share rule over one-hour or two-hour windows.

### 2.3 Recorded events and metrics

Four recorded Air Leak intervals are used for event-level evaluation. The saved final table counts an event as detected when at least one valid alert episode matches the event under the notebook's matching procedure. Detection delay and pre-event lead time are reported separately. The number of alert windows and alert episodes describes alert burden.

**Important terminology:** windows outside documented event intervals are reported as *outside-event alerts*, not confirmed false positives. The dataset does not independently establish that every window outside the four intervals is normal. Therefore, the outside-event alert rate is a proxy for alert burden, not a verified false-positive rate.

## 3. Main strategy comparison

The following values are from the final strategy-level table in the saved notebook output (31,556 test windows for every strategy).

| Strategy | Alert windows | Alert rate | Events detected | Event coverage | Mean detection delay (min) | Mean lead time (min) | Alert episodes | Episodes outside events |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Global | 1,527 | 4.839% | 4/4 | 100% | 6.0 | 21.917 | 77 | 68 |
| Known-state conditional | 1,194 | 3.784% | 3/4 | 75% | 215.694 | 17.567 | 366 | 361 |
| Discovered-state conditional (K-Means k=2) | 342 | 1.084% | 2/4 | 50% | 2,022.317 | 17.567 | 281 | 280 |
| Discovered-state conditional (K-Means k=4) | 312 | 0.989% | 2/4 | 50% | 184.650 | 17.567 | 251 | 250 |
| Discovered-state conditional (GMM k=4) | 1,849 | 5.859% | 4/4 | 100% | 41.767 | 42.567 | 323 | 315 |
| Hybrid (1h state share) | 2,534 | 8.030% | 4/4 | 100% | 16.125 | 17.567 | 351 | 344 |
| Hybrid (2h state share) | 2,499 | 7.919% | 4/4 | 100% | 29.875 | 17.567 | 351 | 344 |

### Interpretation

- Global detection identifies all four recorded events and has 77 alert episodes. Its event coverage is high in this dataset, with lower episode count than the conditional and hybrid approaches.
- Known-state conditional detection produces fewer alert windows than Global (1,194 versus 1,527) but detects three rather than four recorded events and has a much larger mean detection delay. This is a trade-off, not an unqualified improvement.
- K-Means conditional strategies produce the fewest alert windows in this comparison, but detect only two of four events. Lower alert counts alone do not establish better detection.
- GMM k=4 detects all four recorded events, but has more alert windows than Global (1,849 versus 1,527) and a higher alert rate (5.859% versus 4.839%). It does not support a claim that discovered-state conditioning always reduces alert burden.
- Both Hybrid variants detect all four events but have the highest alert-window counts and alert rates in the table. Their extra coverage comes with more outside-event alerts and episodes.
- The reported mean delay and lead-time columns summarize different event conditions and should not be treated as interchangeable. The four-event sample is small, so these averages are sensitive to individual events.

## 4. Detector-level alert counts by strategy

The final detector breakdown reports these test-alert counts and rates:

| Strategy | Detector | Test alerts | Test alert rate |
|---|---|---:|---:|
| Global | MAD | 51 | 0.162% |
| Global | Robust Mahalanobis | 40 | 0.127% |
| Global | Isolation Forest | 1,510 | 4.785% |
| Known-state conditional | MAD | 173 | 0.548% |
| Known-state conditional | Robust Mahalanobis | 917 | 2.906% |
| Known-state conditional | Isolation Forest | 349 | 1.106% |
| K-Means k=2 conditional | MAD | 165 | 0.523% |
| K-Means k=2 conditional | Robust Mahalanobis | 180 | 0.570% |
| K-Means k=2 conditional | Isolation Forest | 203 | 0.643% |
| K-Means k=4 conditional | MAD | 123 | 0.390% |
| K-Means k=4 conditional | Robust Mahalanobis | 154 | 0.488% |
| K-Means k=4 conditional | Isolation Forest | 172 | 0.545% |
| GMM k=4 conditional | MAD | 1,518 | 4.811% |
| GMM k=4 conditional | Robust Mahalanobis | 1,507 | 4.776% |
| GMM k=4 conditional | Isolation Forest | 445 | 1.410% |

These are detector-level counts. They should not be added across detectors to infer unique windows, because the same window can be flagged by more than one detector. Strategy-level counts are based on the notebook's strategy-level combined masks.

## 5. Known-state versus discovered-state analysis

### 5.1 State distribution

The final state-size table reports the following train/test distributions:

| Representation | Train state counts | Test state counts |
|---|---|---|
| Known-state | 691 / 12,950 / 4,934 | 2,266 / 17,885 / 11,405 |
| K-Means k=2 | 17,834 / 741 | 29,295 / 2,261 |
| K-Means k=4 | 10,239 / 4,690 / 679 / 2,967 | 12,138 / 10,597 / 1,493 / 7,328 |
| GMM k=4 | 8,651 / 4,843 / 4,413 / 668 | 9,119 / 10,679 / 9,633 / 2,125 |

The labels are model-specific. A cluster index is not a shared semantic label across different clustering algorithms.

### 5.2 Train/test distribution shift

| Representation | Total variation distance | Largest state-share change |
|---|---:|---:|
| GMM k=4 | 17.68 percentage points | 17.68 pp |
| K-Means k=4 | 16.66 pp | 16.66 pp |
| Known-state | 13.04 pp | 13.04 pp |
| K-Means k=2 | 3.18 pp | 3.18 pp |

K-Means k=2 has the smallest measured distribution shift, but its training distribution is highly imbalanced (96.01% in one cluster). The state-distribution metric is descriptive and is not sufficient to choose a model on its own.

### 5.3 Descriptive agreement with rule-based states (ARI)

| Clustering model | Train ARI | Test ARI |
|---|---:|---:|
| K-Means k=2 | 0.1802 | 0.2177 |
| K-Means k=4 | 0.3842 | 0.3098 |
| GMM k=4 | 0.5471 | 0.5785 |

ARI is reported as descriptive agreement with rule-based states, not as anomaly-detection accuracy or proof that clusters correspond to physical operating states.

### 5.4 Conditional-model score-count validation

The final validation table contains 12 GMM state-detector combinations, 12 K-Means k=4 combinations, 6 K-Means k=2 combinations, 9 known-state combinations, and 3 global detectors. The saved validation output reports zero train-score-count mismatches and zero test-score-count mismatches for these combinations. This establishes array-count alignment in that output; it does not establish statistical adequacy or reliable generalization for small states.

## 6. Operating-state-share monitoring and Hybrid strategy

The rolling share monitors use GMM-derived higher-current-state indicators over one-hour and two-hour windows. The saved diagnostic output uses the 99.5th percentile of training shares and reports a threshold of **1.0** for both durations. With a strict `share > threshold` rule, no test windows are flagged because the share is bounded by 1.0. The Hybrid strategy table therefore needs to be interpreted using the exact alert rule and mask construction in the final pipeline; the separate diagnostic output alone is not evidence that a standalone share monitor generated alerts.

A separate counterfactual experiment changes state metadata in a copy of six control windows, not raw sensor values. At share thresholds 0.6, 0.7, and 0.8, all six counterfactual windows are flagged for both durations, compared with zero original alerts. This verifies the behavior of the share rule under that constructed state-distribution change. It is a rule-behavior test, not a physical Air Leak simulation.

## 7. Synthetic sensor-injection experiment

A separate copy of the test matrix was used to reduce `TP2_mean` by **0.5 original feature units** across six consecutive five-minute windows (30 minutes). The original test matrix was preserved.

| Evaluation | Detector | Alerts before | Alerts after | New alerts in injected windows |
|---|---|---:|---:|---:|
| Fixed-state sensor injection | MAD | 0 | 0 | 0 |
| Fixed-state sensor injection | Robust Mahalanobis | 3 | 6 | 3 |
| Fixed-state sensor injection | Isolation Forest | 0 | 0 | 0 |
| Global sensor injection | MAD | 0 | 0 | 0 |
| Global sensor injection | Robust Mahalanobis | 0 | 0 | 0 |
| Global sensor injection | Isolation Forest | 6 | 6 | 0 |

The experiment shows that response depends on detector and conditioning strategy. Robust Mahalanobis produced three new alerts in the fixed-state setup, while the other fixed-state detectors did not. The global Isolation Forest already flagged all six windows before injection, so the injection did not create new alerts there. These results do not establish general real-fault sensitivity; the injection modifies one feature in a controlled copy and does not reproduce all physical fault mechanisms.

The notebook also explores injection magnitude and duration sensitivity, but the reported summary above should be used only for the explicitly specified 0.5-unit, 30-minute case. Any additional sensitivity claim should be tied to the corresponding executed output table.

## 8. Computational cost and parameter sensitivity

The notebook contains a five-repeat inference-timing experiment and an Isolation Forest `n_estimators` sensitivity experiment (100, 200, and 300 estimators). Timing results depend on the execution environment. Training time is not populated consistently for every strategy/model object, so the current output does not support a complete apples-to-apples comparison of end-to-end fitting cost across all strategies. Runtime claims should be restricted to the measured inference runs and the saved parameter-sensitivity table, not generalized beyond that environment.

## 9. Limitations

1. **Only four recorded Air Leak events.** Event coverage percentages and average timing can change substantially with one event.
2. **Incomplete normal labels.** Outside-event alerts are not verified false positives; the absence of a recorded event does not prove normal operation.
3. **State distribution changes.** The known-state, K-Means k=4, and GMM k=4 distributions shift between train and test. Conditional thresholds may be affected by state-specific sample size and distribution change.
4. **Rare states.** Some discovered states have relatively few training windows, which can make state-specific estimates unstable.
5. **State definition differs by phase.** Phase 2 includes an exploratory four-state profile, while the final Phase 3 pipeline uses a three-state `COMP_mean` rule. These definitions must be named explicitly in the report.
6. **Synthetic experiments are limited.** The sensor injection changes one pressure feature; the state-share counterfactual changes metadata only.
7. **Notebook output consistency.** Some intermediate cells retain older outputs or report different window/event summaries than the final strategy comparison. The final table at the end of the notebook should be the source of truth only after the notebook is restarted and run from top to bottom.
8. **Reproducibility audit is not complete.** The notebook's Phase 3.7 section still presents the clean-kernel audit as a checklist. It must not be described as passed until actually executed successfully from a fresh kernel with the dataset available.

## 10. Answer to the research question

The saved final comparison does **not** support a universal claim that conditioning reduces false alarms while preserving event detection.

- Known-state conditioning reduces alert windows relative to Global (1,194 vs. 1,527) but detects three rather than four recorded events and has a longer mean detection delay.
- K-Means conditional strategies reduce alert burden substantially but detect only two of the four events in the final strategy table.
- GMM k=4 and both Hybrid strategies detect all four events, but their alert-window counts and rates exceed the Global strategy.
- The state-distribution and ARI results show that different clusterings represent operating conditions differently; neither measure alone establishes which strategy is best for anomaly detection.

The defensible conclusion is a trade-off between event coverage, alert burden, timing, and state representation. The small number of events and lack of fully verified normal labels limit claims about true false-positive reduction and generalization.

## 11. Finalization items before delivery

The following are still required before calling the project fully reproducible:

1. Restart the kernel and run the entire current notebook from the first cell to the last with the raw MetroPT-3 CSV available.
2. Reconcile the boundary-crossing-window diagnostic with the canonical split counts.
3. Reconcile the rolling state-share threshold (`1.0`, strict `>` yields zero standalone alerts) with the Hybrid masks and ensure the final rule is documented consistently.
4. Verify that final event matching, detection-delay, lead-time, and outside-event episode tables are generated by the same final execution and use consistent definitions.
5. Align the Phase 2/Phase 3 Markdown text and final report tables with the final execution; remove or label stale outputs.
6. Update README and dependency documentation, remove only confirmed temporary files, inspect Git diff, and commit the verified final artifacts.

Until these items are complete, the numerical comparisons in this report are a faithful summary of the saved final notebook outputs, not a claim that a clean-kernel reproduction has already passed.
