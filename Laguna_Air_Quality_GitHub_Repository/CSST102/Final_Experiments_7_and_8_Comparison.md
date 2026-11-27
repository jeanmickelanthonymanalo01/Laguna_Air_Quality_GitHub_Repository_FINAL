# CSST102 — Final Experiment 7 and Experiment 8 Comparison

This file records the later enhanced-model experiments in addition to the initial model evaluation shown in the included notebook/report. Experiment 7 and Experiment 8 used different chronological test windows, so their scores should not be treated as a direct same-test comparison.

## Experiment 7 — Extra Trees optimization

- Dataset: 991 daily rows; 60 columns.
- Feature set: 22 original features.
- Chronological split: 792 training rows / 199 test rows.
- Training dates: 2023-11-23 to 2026-03-30.
- Test dates: 2026-03-31 to 2026-10-15.

| Method | Accuracy | Macro-F1 | Balanced accuracy | Moderate-or-worse recall |
|---|---:|---:|---:|---:|
| Persistence baseline | 0.7337 | 0.6585 | 0.6586 | 0.4706 |
| Optimized Extra Trees | 0.7085 | 0.5798 | 0.5731 | 0.2353 |

## Experiment 8 — CAMS feature comparison

- Dataset: 991 daily rows; 68 columns after adding eight CAMS-related columns.
- Feature sets: 22 original features and 30 CAMS-enhanced features.
- Chronological split: 788 training rows / 203 test rows.
- Training dates: 2023-11-22 to 2026-03-25.
- Test dates: 2026-03-26 to 2026-10-14.

| Method | Features | Accuracy | Macro-F1 | Balanced accuracy | Moderate-or-worse recall |
|---|---:|---:|---:|---:|---:|
| Persistence baseline | — | 0.7389 | 0.6633 | 0.6633 | 0.4706 |
| Extra Trees, original features | 22 | 0.7143 | 0.5853 | 0.5788 | 0.2353 |
| Extra Trees, CAMS-enhanced | 30 | 0.7094 | 0.5449 | 0.5451 | 0.1176 |

## Interpretation

The persistence baseline outperformed both tested Extra Trees variants. Adding the CAMS-related features did not improve the model on this test period; the CAMS-enhanced version had lower macro-F1, balanced accuracy, and moderate-or-worse recall than the original-feature Extra Trees model. The project therefore reports the negative result rather than claiming that the added features improved prediction.

The minority class remains difficult to identify. The model results should be interpreted cautiously because the dataset is limited, some air-quality values are modelled/API-derived estimates rather than reference-grade local sensor measurements, and the class distribution is imbalanced.

## Important file-version note

The included `CSST102_Air_Quality_Prediction.ipynb` and `CSST102_Report_Manalo.docx/.pdf` are the earlier initial-model workflow and report. This comparison records the later Experiment 7 and Experiment 8 results, but it does **not** replace an updated executable Experiment 8 notebook or a revised full final report. If a newer Experiment 8 notebook/report exists in the user's Colab or local project folder, replace the older copies before treating this repository as the definitive final source-code package.
