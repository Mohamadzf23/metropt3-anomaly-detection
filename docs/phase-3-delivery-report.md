# Phase 3 Delivery Report — Final Notebook Results and Audit Notes

**Project:** MetroPT-3 Operating-State-Conditional Unsupervised Anomaly Detection  
**Evidence basis:** final analysis section and saved outputs in `metropt3_anomaly_detection.ipynb`  
**Status:** final results documented from saved notebook outputs; clean-kernel end-to-end reproducibility audit remains pending.

## 1. Objective

Phase 3 compares global anomaly detection with detection conditioned on rule-defined and clustering-discovered operating states. The final analysis evaluates four detector families—MAD Robust Z-Score, Robust Mahalanobis, Isolation Forest, and LOF—on the same chronological test split.

The final selected clustering-based conditional configuration is `GMM_k5`, selected using the notebook's documented training-only stability/BIC procedure. Earlier sections contain results for other cluster counts and should be treated as intermediate experiments, not as the selected final configuration.

## 2. Evaluation data and protocol

The final analysis reports:

| Item | Value |
|---|---:|
| Training windows | 18,575 |
| Test windows | 31,556 |
| Total usable windows | 50,131 |
| Split boundary | `2020-04-18 00:00:00` |
| Main threshold | 99.5th percentile of training scores |
| Recorded Air Leak intervals | 4 |

The principal detector matrix contains `TP2_mean`, `TP3_mean`, `H1_mean`, `DV_pressure_mean`, `Oil_temperature_mean`, and `Motor_current_mean`. Event labels and operating-state metadata are not detector features.

The three primary strategies are Global, Known-state conditional (`COMP_mean` off/on/transition), and `GMM_k5` conditional. Hybrid variants combine a conditional mask with the 24-hour longest-continuous-low-load-run monitor.

## 3. Final strategy comparison

Values below are from the final markdown table in the notebook's last analysis section. Alert counts and rates use the same 31,556-window test denominator.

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

### Interpretation

- No strategy dominates across every detector.
- Known-state conditioning reduces alert volume for all four detector families, but lowers recorded-event coverage for MAD, Robust Mahalanobis, and Isolation Forest.
- GMM_k5 conditioning reduces Robust Mahalanobis alert windows from 1,377 to 319 while matching global coverage at three of four events.
- GMM_k5 reduces Isolation Forest alert windows from 1,510 to 622 but coverage decreases from four events to three.
- GMM_k5 increases MAD alerts compared with Global while increasing event coverage from three to four.
- LOF detects all four recorded events under all three primary strategies; known-state conditioning reduces alerts from 1,536 to 1,314.

Event-level percentages must be interpreted cautiously because only four recorded events are available.

## 4. Detector threshold audit

The final code-cell output reports 18,575 training scores and 31,556 test scores for each global detector. Thresholds are based on the 99.5th training-score percentile. The saved global detector audit reports:

| Detector | Threshold | Training alert rate | Test alerts | Test alert rate |
|---|---:|---:|---:|---:|
| Isolation Forest | 0.691078 | 0.500673% | 1,510 | 4.785144% |
| LOF | 3.944207 | 0.500673% | 1,536 | 4.867537% |
| MAD | 441.719845 | 0.500673% | 1,377 | 4.363671% |
| Robust Mahalanobis | 251,412.404604 | 0.500673% | 1,377 | 4.363671% |

The identical alert counts for MAD and Robust Mahalanobis in the saved global audit are noteworthy and should be checked during the clean-kernel rerun. Equal counts alone do not prove a bug, but the underlying score arrays, masks, and threshold application should be verified.

## 5. Synthetic pressure-drop experiment

The final notebook runs five fixed-seed trials. Each trial modifies `TP2_mean` by −0.5 original feature units for six consecutive five-minute windows. The selected windows were not flagged by any global detector before injection and did not overlap the recorded Air Leak intervals. Existing models and training-derived thresholds are reused.

| Detector | Trials | Mean score change | Mean percentage of injected scores increased | Mean new alerts |
|---|---:|---:|---:|---:|
| Isolation Forest | 5 | 0.00595 | 100.00% | 0 |
| LOF | 5 | 0.37006 | 100.00% | 0 |
| MAD | 5 | 9.48879 | 100.00% | 0 |
| Robust Mahalanobis | 5 | 0.87235 | 83.33% | 0 |

The original test matrix is reported unchanged. Scores change, but no new alerts occur on injected windows at the current thresholds. This experiment therefore does not demonstrate successful detection of the synthetic pressure drop.

## 6. Operating-state monitor and hybrid strategies

The final monitor uses the longest continuous low-load run within a trailing 24-hour window. The saved output reports:

- Raw training-derived threshold: 35 minutes.
- Tie-adjusted operational threshold: 30 minutes.
- Training alert rate: 21.1448%.
- Valid test windows: 4,543.
- Test alert windows: 0.

The resulting training alert rate does not meet the intended 0.5% rate. Because the monitor generates no test alerts, the hybrid masks equal their corresponding conditional masks in the saved test output. The current results do not demonstrate an incremental benefit from the hybrid component. The threshold/tie-adjustment procedure should be corrected or its target redefined and then validated on a clean run.

## 7. Event evaluation and terminology

The final event-level output counts a recorded event when at least one alert window overlaps the interval. Four recorded Air Leak intervals are used.

Alerts outside recorded intervals are not verified false positives because the rest of the test timeline is not comprehensively labelled as normal. They should be described as **outside-event alerts** or **outside-event alert burden**.

The final code calculates the first alert within a 24-hour window before or during each event. Consequently, its `lead_time_minutes_positive_before_event` field can be negative when the first alert occurs after event onset. Its median must not be presented as pure early-warning lead time without a separate pre-event-only calculation.

## 8. Notebook consistency and code-review findings

The following items should be addressed before thesis submission or a reproducibility claim:

1. **Historical versus final configurations:** the notebook contains earlier comparisons using K-Means k=2/k=4 and GMM k=4, while the final section selects GMM_k5. Label earlier outputs as exploratory/intermediate and use final-section values in the README and final report.
2. **Hybrid threshold calibration:** saved output is inconsistent with the intended 0.5% training alert target and generates zero test alerts.
3. **Lead-time definition:** the current lead-time diagnostic includes alerts during events and can produce negative values.
4. **Split-boundary history:** earlier notebook sections describe a boundary-crossing window inconsistently with the canonical 18,575/31,556 split. Reconcile and rerun.
5. **Global count parity:** MAD and Robust Mahalanobis have identical global test alert counts and training alert rates. Verify their masks and scores rather than assuming they should differ.
6. **Execution state:** the notebook has saved outputs and sequential execution counts with one gap in the count sequence. No saved error outputs were found in the inspected notebook, but that does not establish a successful clean-kernel rerun.
7. **Older Markdown:** some cells describe older methods, state definitions, metrics, and planned procedures. They should be labelled as historical or rewritten so that the final analysis is unambiguous.
8. **Reproducible environment:** the notebook references a relative raw-data path and no tested lockfile was supplied in the reviewed files. Record package versions and the working-directory/data-path requirements.

## 9. Limitations

- Four recorded events provide a small event-level sample.
- Non-event windows are not comprehensively labelled normal.
- Synthetic feature perturbation does not simulate physical fault mechanisms.
- The hybrid monitor does not produce test alerts in the saved final output.
- Saved outputs must be confirmed by a clean-kernel run before claiming full reproducibility.

## 10. Phase 3 conclusion

The final notebook does not support a universal claim that state conditioning improves detection. It shows detector-specific trade-offs between alert burden and recorded-event coverage. Robust Mahalanobis with GMM_k5 offers a substantial alert reduction while matching global event coverage in this four-event sample; LOF under known-state conditioning retains four-event coverage while modestly reducing alert count. These are exploratory findings that require clean-run verification and should not be generalized beyond the dataset and evaluation protocol.
