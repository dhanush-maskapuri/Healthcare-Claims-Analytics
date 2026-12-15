# Stage 6H — Power BI ML Handoff Report

**Date:** 2026-12-15  
**Scope:** Generated the four Power BI handoff CSVs in `data/model_outputs/` from verified Stage 6C–6F outputs and raw tables (`data/raw/`), without retraining models or modifying existing notebooks/models/raw datasets.

---

## 1. Files Generated & Schemas

| File (`data/model_outputs/`) | Rows | Cols | Grain | Validation |
|---|---:|---:|---|---|
| `claim_anomaly_predictions.csv` | `13,118` | `8` | `(claim_id, model_name)` across `6,559` Q4 holdout claims × 2 models | **PASS** (`0` dups, no PII) |
| `claim_anomaly_scores.csv` | `6,559` | `10` | `claim_id` across `6,559` Q4 holdout claims | **PASS** (`0` dups, no PII) |
| `patient_risk_segments.csv` | `80` | `8` | `(utilization_segment, insurance_plan, age_band)` across all `5,000` enrollees | **PASS** (`0` dups, no PII) |
| `model_evaluation.csv` | `10` | `13` | `(stage, model_name)` across Stages 6C, 6D, and 6E | **PASS** (`0` dups, no PII) |

### Column Schemas
- **`claim_anomaly_predictions.csv`:** `claim_id`, `claim_date`, `evaluation_partition`, `model_name`, `anomaly_probability`, `predicted_flag`, `threshold_used`, `is_synthetic_benchmark_anomaly`
- **`claim_anomaly_scores.csv`:** `claim_id`, `claim_date`, `lr_anomaly_prob`, `rf_anomaly_prob`, `risk_band`, `top_driver_1`, `top_driver_1_shap`, `top_driver_2`, `top_driver_2_shap`, `is_synthetic_benchmark_anomaly`
- **`patient_risk_segments.csv`:** `utilization_segment`, `insurance_plan`, `age_band`, `enrolled_patient_count`, `total_claims`, `total_submitted_inr`, `mean_claims_per_patient`, `disclaimer`
- **`model_evaluation.csv`:** `stage`, `model_name`, `evaluation_partition`, `pr_auc`, `roc_auc`, `precision_05`, `recall_05`, `f1_05`, `precision_at_100`, `recall_at_100`, `precision_at_250`, `recall_at_250`, `is_primary_candidate`

---

## 2. Data Sources Used
- `data/model_outputs/final_holdout_predictions.csv` (`6,559` independent Q4 holdout claims)
- `data/model_outputs/shap/lr_shap_values_holdout.csv` & `feature_mapping.csv` (Stage 6F Logistic Regression SHAP)
- `data/model_outputs/baseline_model_summary.json`, `model_tuning_summary.json`, `threshold_analysis.csv`, `final_chronological_metrics.csv`, `final_topk_metrics.csv`
- `data/raw/patients.csv` (`5,000` enrollees) and `data/raw/claims.csv` (`25,000` claims)

---

## 3. Evaluation Partition Definitions
- **`5_fold_StratifiedGroupKFold_OOF` (Stages 6C & 6D):** Out-of-fold cross-validation predictions grouped by `patient_id` (`0` patient overlap across folds). Explicitly kept separate from independent holdout metrics.
- **`chronological_holdout_oct_dec_2025` (Stage 6E):** Independent `Oct–Dec 2025` holdout (`6,559` claims; `131` synthetic benchmark positives) scored by models fitted strictly on `Jan–Sep 2025` (`18,441` claims).

---

## 4. Threshold, Risk-Band & Utilization Segment Definitions
- **`claim_anomaly_predictions.csv` Thresholds:**
  - `LogisticRegression_Tuned`: `0.5` (**default operating threshold**, as no OOF threshold was tuned for LR).
  - `RandomForest_Tuned`: `0.30726` (**documented provisional Stage 6D OOF threshold**, not tuned on holdout).
- **`claim_anomaly_scores.csv` Risk Bands (based on `lr_anomaly_prob`, NOT clinical risk):**
  - `High`: `lr_anomaly_prob >= 0.50` (`45` claims)
  - `Medium`: `0.10 <= lr_anomaly_prob < 0.50` (`72` claims)
  - `Low`: `lr_anomaly_prob < 0.10` (`6,442` claims)
- **`claim_anomaly_scores.csv` SHAP Drivers:** `top_driver_1`/`2` and `top_driver_1_shap`/`2_shap` use `LogisticRegression_Tuned` grouped SHAP values (**log-odds scale**, not probabilities).
- **`patient_risk_segments.csv` Utilization Rule (2025 claim count per enrollee):**
  - `Zero-Utilizer`: `0` claims (`394` patients)
  - `Low-Utilizer`: `1–3` claims (`2,221` patients)
  - `Moderate-Utilizer`: `4–7` claims (`1,466` patients)
  - `High-Utilizer`: `>=8` claims (`919` patients)
  - Totals reconcile 100%: `5,000` enrolled patients, `25,000` claims, `₹217,463,239.27` submitted INR.

---

## 5. SHAP Mapping Verification Result
- **Verified Mathematically (PASS):** Recomputing `predict_proba` and `decision_function` from `final_logistic_regression_pipeline.joblib` on `holdout_df` (`chrono_split == 'test'`) matched `final_holdout_predictions.csv["LogisticRegression_Tuned_prob"]` with max abs diff `0.00e+00`, and `expected_value + sum(lr_shap_values_holdout)` matched `decision_function` with max abs diff `3.55e-14`, proving exact 1-to-1 `claim_id` alignment for all `6,559` rows.

---

## 6. Privacy & Compliance Checks
- **PASS:** Zero `patient_id`, `patient_code`, or patient name columns in any generated CSV.
- **PASS:** Synthetic benchmark labels (`is_synthetic_benchmark_anomaly`) are clearly marked as evaluation-only and not real-world fraud.
- **PASS:** `patient_risk_segments.csv` carries the explicit disclaimer: `"Utilization segment only — not a clinically validated medical risk score."`
- **PASS:** `LogisticRegression_Tuned` is marked as provisional primary candidate (`is_primary_candidate = True`), and unavailable Stage 6C/6D Top-K metrics in `model_evaluation.csv` are preserved as null (`NaN`).
