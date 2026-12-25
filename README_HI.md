# AG-TAM-DNN: MCI से Alzheimer’s Dementia परिवर्तन समय और MMSE बदलाव का संयुक्त पूर्वानुमान

यह प्रोजेक्ट ADNI डेटासेट (`adni_novel_objectives_dataset.csv`) पर **clinical measures**, **structural MRI**, और **CSF biomarkers** को एकीकृत करके एक **missingness-aware, tier-aware multi-task deep neural network (AG-TAM-DNN)** विकसित और मूल्यांकित करता है।

---

## 1. मुख्य शोध उद्देश्य (Objectives)

1. **Objective 1 — Multimodal Integration & Joint Prediction:** Clinical, structural MRI और CSF डेटा को एकीकृत करके MCI से Alzheimer’s dementia में परिवर्तन का समय (`Time_to_conv_yrs`, `D5_Converted`) तथा भविष्य के MMSE स्कोर में बदलाव (`MMSE_slope`) का संयुक्त पूर्वानुमान लगाना।
2. **Objective 2 — Tier-Aware Robustness (No Dropping for Missing Inputs):** `AG-TAM-DNN` विकसित करना, जो एक या अधिक modalities अनुपलब्ध होने पर भी (जैसे **50.7% missing CSF**) उपलब्ध डेटा का उपयोग करे और केवल missing input के कारण प्रतिभागियों को विश्लेषण से बाहर न करे।
3. **Objective 3 — Interpretability (व्याख्यात्मकता):** Attention weights और permutation feature importance की मदद से conversion risk तथा MMSE decline से जुड़े प्रमुख **predictive associations** की पहचान करना (इन्हें कारणात्मक "biological drivers" सिद्ध नहीं माना जाता)।
4. **Objective 4 — Benchmarking & Validation:** Participant-level (`RID`) held-out splits पर `AG-TAM-DNN` की तुलना **Flat-DNN**, **HistGBDT (Native NaN)**, **Random Forest (Imputed)**, और **Ridge Regression** से करना।

---

## 2. डेटासेट की उपलब्धता और Feasibility (`DX_bl == 'MCI'`)

* **कुल MCI प्रतिभागी (Unique `RID`):** 1,290
* **Supervised outcome लेबल वाले प्रतिभागी:** 1,143 (केवल 147 प्रतिभागियों को बाहर रखा गया जिनके पास कोई भी outcome label नहीं था)
  * **Conversion (`D5_Converted` & `Time_to_conv_yrs`):** 1,143 उपलब्ध (**420 converters**, 723 non-converters)
  * **MMSE Trajectory (`MMSE_slope`):** 821 उपलब्ध (469 में missing)
* **Modality Tiers की उपलब्धता:**
  * `TIER1_cog_complete` (Clinical): **1,120 / 1,290** (86.8%)
  * `TIER2_cog_mri_complete` (Clinical + MRI): **1,079 / 1,290** (83.6%)
  * `TIER3_cog_mri_csf_complete` (Clinical + MRI + CSF): **600 / 1,290** (46.5%)
* **Data Leakage से बचाव:** मॉडल में केवल baseline features (`*_bl`, `AGE_bl`, `EDUC`, `SEX`, `APOE4`) शामिल किए गए हैं। `EARLY_*`, `POST_*`, `consensus_*`, `stage_index`, या `last_DX` का उपयोग predictors में नहीं किया गया है।

---

## 3. सुझाया गया फ़ोल्डर स्ट्रक्चर (Folder Structure)

```text
phd-project/
├── README.md                  # English project overview
├── README_HI.md               # यह हिंदी अनुवाद फ़ाइल
├── requirements.txt           # आवश्यक Python packages
├── src/
│   ├── ag_tam_dnn.py          # मुख्य AG-TAM-DNN और Flat-DNN स्क्रिप्ट
│   └── benchmarks_and_obj3.py # Baseline तुलना और Feature Importance
├── data/
│   └── adni_novel_objectives_dataset.csv
└── results/
    ├── metrics_mean_std.csv
    ├── metrics_by_split.csv
    ├── attention_weights_summary.csv
    ├── baseline_benchmark_summary.csv
    ├── feature_importance_summary.csv
    └── figures/
        ├── ag_tam_dnn_performance.png
        ├── ag_tam_dnn_attention_weights.png
        ├── objective3_feature_importance.png
        └── objective4_model_comparison.png
```

---

## 4. मुख्य परिणाम (5 Participant-Level Splits, Mean ± Std)

### A. AG-TAM-DNN बनाम Flat-DNN (Modality-Dropout Robustness)

| स्थिति (Scenario) | AG-TAM-DNN C-index | Flat-DNN C-index | AG-TAM-DNN MMSE MAE | Flat-DNN MMSE MAE |
| :--- | :---: | :---: | :---: | :---: |
| **Observed (Actual)** | 0.8383 ± 0.0285 | 0.8440 ± 0.0225 | 0.8063 ± 0.0871 | 0.7816 ± 0.1037 |
| **Drop CSF** | 0.8348 ± 0.0279 | 0.8376 ± 0.0189 | 0.7995 ± 0.0841 | 0.7813 ± 0.0941 |
| **Drop MRI** | 0.8282 ± 0.0253 | 0.8334 ± 0.0184 | 0.8351 ± 0.1117 | 0.8233 ± 0.1059 |
| **Clinical Only** | 0.8293 ± 0.0277 | 0.8300 ± 0.0202 | 0.8293 ± 0.1115 | 0.8236 ± 0.0975 |
| **Drop Clinical** | 0.7314 ± 0.0401 | 0.7337 ± 0.0454 | 0.8713 ± 0.0800 | 0.8728 ± 0.0980 |

### B. Modality Attention Weights (Objective 3 — AG-TAM-DNN)

| स्थिति (Scenario) | Clinical Weight | Structural MRI Weight | CSF Weight |
| :--- | :---: | :---: | :---: |
| **Observed (Actual)** | **0.5540** | **0.3018** | **0.1442** |
| **Drop CSF** | 0.6434 | 0.3566 | 0.0000 |
| **Drop MRI** | 0.8019 | 0.0000 | 0.1981 |
| **Clinical Only** | 1.0000 | 0.0000 | 0.0000 |
| **Drop Clinical** | 0.0054 | **0.7196** | **0.2750** |

### C. Baseline Benchmarking (Objective 4 — Observed Modalities)

| मॉडल (Model) | Conversion C-index (अधिक बेहतर) | MMSE Slope MAE (कम बेहतर) |
| :--- | :---: | :---: |
| **AG-TAM-DNN (Proposed)** | **0.8383 ± 0.0285** | **0.8063 ± 0.0871** |
| **Flat-DNN** | 0.8440 ± 0.0225 | 0.7816 ± 0.1037 |
| **HistGBDT (Native NaN)** | 0.8281 ± 0.0246 | 0.8174 ± 0.0804 |
| **Random Forest (Imputed)** | — | 0.8221 ± 0.0770 |
| **Ridge Regression (Linear)** | — | 0.8120 ± 0.0837 |

### D. प्रमुख Predictive Features (Permutation Importance)

* **Conversion Risk (शीर्ष 5):** `CDRSB_bl` (Clinical), `ADAS13_bl` (Clinical), `MMSE_bl` (Clinical), `ABETA_bl` (CSF), `FAQ_bl` (Clinical)
* **MMSE Decline Slope (शीर्ष 5):** `ADAS13_bl` (Clinical), `Vent_ICV_bl` (MRI), `MMSE_bl` (Clinical), `PTAU_bl` (CSF), `APOE4` (Clinical)

---

## 5. कैसे चलाएँ (How to Run)

```bash
pip install -r requirements.txt
python src/ag_tam_dnn.py --csv data/adni_novel_objectives_dataset.csv --id-col RID --out results
```
