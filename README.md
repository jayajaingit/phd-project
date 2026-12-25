# Objective 4: Baseline Benchmarking & Robustness Evaluation

## Overview
This folder contains all results and visualizations for **Objective 4**:
1. **AG-TAM-DNN vs Traditional Baselines (`objective4_model_comparison.png`, `baseline_benchmark_summary.csv`):**
   - Evaluated across 5 participant-level (`RID`) held-out splits on ADNI MCI (`n = 1,143` participants with valid outcomes).
   - **AG-TAM-DNN (Proposed):** C-index = 0.8383 ± 0.0285 | MMSE MAE = 0.8063 ± 0.0871
   - **Flat-DNN:** C-index = 0.8440 ± 0.0225 | MMSE MAE = 0.7816 ± 0.1037
   - **HistGBDT (Native NaN):** C-index = 0.8281 ± 0.0246 | MMSE MAE = 0.8174 ± 0.0804
   - **Random Forest (Imputed):** MMSE MAE = 0.8221 ± 0.0770
   - **Ridge Regression (Linear):** MMSE MAE = 0.8120 ± 0.0837
2. **Tier-Dropout Robustness (`ag_tam_dnn_performance.png`, `metrics_mean_std.csv`, `metrics_by_split.csv`):**
   - Performance of AG-TAM-DNN vs Flat-DNN across `observed_modalities`, `drop_csf`, `drop_mri`, `clinical_only`, and `drop_clinical`.

## Files Included
- `baseline_benchmark_summary.csv`
- `metrics_mean_std.csv`
- `metrics_by_split.csv`
- `ag_tam_dnn_performance.png`
- `objective4_model_comparison.png`
