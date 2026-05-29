# Alzheimer’s Project Results Summary (Clinical + MRI + Fusion)

This README compiles final model/evaluation/explainability details from the notebooks and exported artifacts, without changing model code.

## 1) Sources Reviewed
- `alzheimers_oasis2_multimodal.ipynb` (clinical model + SHAP)
- `alzheimers_mri_3dcnn_final.ipynb` (MRI 3D CNN + Grad-CAM)
- `final_fusion_model.ipynb` (clinical/MRI weighted fusion)
- `MRI _MODELS/fusion_data/fusion_model_comparison_metrics.csv`
- `MRI _MODELS/fusion_data/fusion_explainability_table.csv`

## 2) Data Splits and Training Setup

### Clinical notebook (multimodal clinical pipeline)
- Dataset loaded: **373 rows, 15 columns**
- Initial split (10-feature stage):
  - Train: `(261, 10)`
  - Validation: `(56, 10)`
  - Test: `(56, 10)`
- Final model feature matrix: `X_model shape: (373, 5)`
- Final model split (5-feature stage):
  - Train: `(261, 5)`, labels `(261,)`
  - Val: `(56, 5)`, labels `(56,)`
  - Test: `(56, 5)`, labels `(56,)`
- Optimizer: `adam`
- Epochs: `200`
- Batch size: `16`

### MRI notebook (3D CNN)
- Split strategy (code):
  - `train_test_split(... test_size=0.30)` then split temp with `test_size=0.50` (i.e., 70/15/15)
- Printed split counts:
  - Train: `235`, Val: `50`, Test: `51`
- Batch size: `4`
- Epochs: `60`
- Learning rate: `2e-4`
- Scheduler/callback notes:
  - Uses EarlyStopping / checkpoint / ReduceLROnPlateau
  - Warmup checkpoint epochs: `5`

### Fusion notebook
- Uses test arrays loaded/generated under `MRI _MODELS/fusion_data`
- Test set size used in final fusion artifacts: `51`

## 3) Feature-Selection Results (Clinical)
- Firefly Feature Accuracy: **0.7857142857142857**
- PSO Feature Accuracy: **0.8933333333333333**
- GA Feature Accuracy: **0.88**
- Best Accuracy: **0.8933** (PSO)

## 4) Clinical Final Test Metrics
- Clinical Model Test Accuracy: **0.9107**
- Precision: **1.0000**
- Recall: **0.8000**
- F1 Score: **0.8889**

## 5) Final Comparative Metrics (Clinical vs MRI vs Fusion)
From exported artifact `fusion_model_comparison_metrics.csv`:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Clinical | 0.901961 | 0.833333 | 0.882353 | 0.857143 | 0.975779 |
| MRI | 0.509804 | 0.404762 | 1.000000 | 0.576271 | 0.735294 |
| Fusion | **0.960784** | **0.894737** | **1.000000** | **0.944444** | **0.989619** |

## 6) Confusion Matrices (TN, FP, FN, TP)
Computed from `fusion_explainability_table.csv`:
- Clinical: `(31, 3, 2, 15)`
- MRI: `(9, 25, 0, 17)`
- Fusion: `(32, 2, 0, 17)`

## 7) Fusion Weights and Contributions
- Fusion rule in notebook:
  - `fusion_pred_prob = 0.4 * clinical_pred_prob + 0.6 * mri_pred_prob`
  - Decision threshold: `0.5`
- Mean weighted contribution (from notebook output / explainability table):
  - clinical_contrib: `0.169854`
  - mri_contrib: `0.340484`
  - fusion_prob: `0.510338`
- Interpretation: fusion is MRI-weighted by design (`0.6` MRI vs `0.4` clinical), while still achieving the best overall metrics.

## 8) Explainability
### SHAP (Clinical)
- SHAP summary plot indicates strongest effects from:
  - `MMSE`
  - `M/F`
  - `Age`
  - `Visit`
  - `SES`

### Grad-CAM (MRI)
- Grad-CAM pipeline is implemented and runs over sample test scans.
- Notebook logs include sample probabilities for Grad-CAM cases (e.g., ~0.424 to ~0.667 across shown examples).
- Notebook also warns for some scans that overall Grad-CAM activations may be very low.

## 9) Important Note
- Standalone MRI final test metric printouts (as a single concise block like clinical/fusion) are not cleanly recoverable from persisted notebook outputs due large/noisy saved outputs.
- However, MRI comparative performance is available and verified through the final fusion comparison artifact table above.

---

## References (exact locations)

### Clinical notebook references
- `alzheimers_oasis2_multimodal.ipynb:158` (dataset size output)
- `alzheimers_oasis2_multimodal.ipynb:1049` to `alzheimers_oasis2_multimodal.ipynb:1051` (initial split sizes)
- `alzheimers_oasis2_multimodal.ipynb:1989` (X_model shape output)
- `alzheimers_oasis2_multimodal.ipynb:2072` to `alzheimers_oasis2_multimodal.ipynb:2074` (model split shapes)
- `alzheimers_oasis2_multimodal.ipynb:2134` (optimizer)
- `alzheimers_oasis2_multimodal.ipynb:2322` (epochs)
- `alzheimers_oasis2_multimodal.ipynb:2323` (batch size)
- `alzheimers_oasis2_multimodal.ipynb:1398` (Firefly accuracy)
- `alzheimers_oasis2_multimodal.ipynb:1609` (PSO accuracy)
- `alzheimers_oasis2_multimodal.ipynb:1831` (GA accuracy)
- `alzheimers_oasis2_multimodal.ipynb:1940` (Best accuracy)
- `alzheimers_oasis2_multimodal.ipynb:2370` to `alzheimers_oasis2_multimodal.ipynb:2373` (clinical final metrics)

### MRI notebook references
- `alzheimers_mri_3dcnn_final.ipynb:929` and `alzheimers_mri_3dcnn_final.ipynb:931` (70/15/15 split logic)
- `alzheimers_mri_3dcnn_final.ipynb:905` (printed split counts)
- `alzheimers_mri_3dcnn_final.ipynb:1031` (batch size)
- `alzheimers_mri_3dcnn_final.ipynb:1559` (epochs)
- `alzheimers_mri_3dcnn_final.ipynb:1560` (learning rate)
- `alzheimers_mri_3dcnn_final.ipynb:1587` (warmup checkpoint epochs)
- `alzheimers_mri_3dcnn_final.ipynb:1818` (Grad-CAM function description)
- `alzheimers_mri_3dcnn_final.ipynb:2201` (low-activation Grad-CAM note)

### Fusion notebook and artifact references
- `final_fusion_model.ipynb:350` to `final_fusion_model.ipynb:351` (fusion rule + threshold)
- `final_fusion_model.ipynb:451` to `final_fusion_model.ipynb:453` (mean contributions)
- `final_fusion_model.ipynb:764` (sample fusion prediction print)
- `final_fusion_model.ipynb:165` to `final_fusion_model.ipynb:168` (test arrays and shapes)
- `MRI _MODELS/fusion_data/fusion_model_comparison_metrics.csv:1` to `MRI _MODELS/fusion_data/fusion_model_comparison_metrics.csv:4` (final comparison metrics)
- `MRI _MODELS/fusion_data/fusion_explainability_table.csv:1` (columns for contribution/prediction analysis)
