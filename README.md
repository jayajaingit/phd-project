# Objective 3: Interpretability (Predictive Associations & Attention Weights)

## Overview
This folder contains all results and visualizations for **Objective 3**:
1. **Modality-Level Interpretability (`ag_tam_dnn_attention_weights.png`, `attention_weights_summary.csv`):**
   - Shows how **AG-TAM-DNN** dynamically shifts attention weights across Clinical, Structural MRI, and CSF modalities when inputs are missing (e.g., when CSF is dropped, Clinical rises from 0.554 to 0.643 and MRI rises from 0.302 to 0.357).
2. **Feature-Level Interpretability (`objective3_feature_importance.png`, `feature_importance_summary.csv`):**
   - Permutation importance on held-out test splits (5-seed mean).
   - **Top Conversion Risk features (AUC drop):** `CDRSB_bl`, `ADAS13_bl`, `MMSE_bl`, `ABETA_bl`, `FAQ_bl`.
   - **Top MMSE Decline Slope features (MAE increase):** `ADAS13_bl`, `Vent_ICV_bl`, `MMSE_bl`, `PTAU_bl`, `APOE4`.

*Note: These results represent **predictive associations**, not causal biological drivers.*

## Files Included
- `attention_weights_summary.csv`
- `feature_importance_summary.csv`
- `ag_tam_dnn_attention_weights.png`
- `objective3_feature_importance.png`
