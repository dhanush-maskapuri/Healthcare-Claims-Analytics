# Healthcare Claims & Utilization Analytics — Shared Data Contract (Draft)

**Status:** Draft for Team Alignment (Person 1: MySQL/SQL/Power BI & Person 2: Python/ML/SHAP/FastAPI/RAG)  
**Dataset Scope:** Synthetic 2025 Claims Dataset (`data/raw/`, Seed `20261213`, Currency: INR `₹`)  
**Convention:** Throughout this document, **Confirmed Fact** denotes behavior directly verified in `data/raw/`, and **Proposed Definition** denotes a convention requiring sign-off from both teammates.

---

## 1. Project Data Model

### 1.1 Tables & Keys (Confirmed Facts)

| Table (`data/raw/*.csv`) | Rows | Cols | Primary Key | Alternate Unique Key | Foreign Key(s) |
|---|---:|---:|---|---|---|
| `patients` | 5,000 | 8 | `patient_id` | `patient_code` | — |
| `providers` | 100 | 7 | `provider_id` | `provider_code`, `provider_name` | — |
| `services` | 12 | 5 | `service_id` | `service_code`, `service_name` | — |
| `diagnoses` | 15 | 4 | `diagnosis_id` | `diagnosis_code` | — |
| `claims` | 25,000 | 13 | `claim_id` | `claim_number` | `patient_id` → `patients.patient_id`<br>`provider_id` → `providers.provider_id`<br>`diagnosis_id` → `diagnoses.diagnosis_id` |
| `claim_lines` | 43,906 | 6 | `claim_line_id` | — | `claim_id` → `claims.claim_id`<br>`service_id` → `services.service_id` |
| `claim_payments` | 18,859 | 6 | `payment_id` | — | `claim_id` → `claims.claim_id` |
| `synthetic_anomaly_ground_truth` | 530 | 6 | `anomaly_id` | — *(4 `claim_id`s appear twice)* | `claim_id` → `claims.claim_id` |
| `data_dictionary` | 55 | 3 | — | — | Metadata reference (`table_name`, `column_name`, `suggested_sql_server_type`) |

### 1.2 Entity Relationship Summary (Confirmed Facts)
- `patients (1) ──< (0..*) claims`: `4,606` patients have ≥1 claim; `394` patients have `0` claims.
- `providers (1) ──< (1..*) claims`: All `100` providers appear in `claims`.
- `diagnoses (1) ──< (1..*) claims`: All `15` diagnoses appear in `claims`.
- `claims (1) ──< (1..*) claim_lines`: Every claim has at least 1 line (`0` claims without lines).
- `services (1) ──< (1..*) claim_lines`: All `12` services appear in `claim_lines`.
- `claims (1) ──< (0..*) claim_payments`: `16,073` claims have ≥1 payment row; `8,927` claims have `0` payment rows.
- `claims (1) ──< (0..2) synthetic_anomaly_ground_truth`: `526` unique claims appear (`522` once, `4` twice).

---

## 2. Financial Definitions

### Confirmed Facts
- **Submitted Amount (`claims.submitted_amount`):** Total billed amount on a claim header (`₹217,463,239.27` total across 25,000 claims).
- **Approved Amount (`claims.approved_amount`):** Total adjudicated/approved amount on a claim header (`₹151,713,588.82` total). `0.00` for all `Submitted` (`2,983`) and `Rejected` (`2,035`) claims.
- **Paid Amount (`claims.paid_amount`):** Total settled/paid amount on a claim header (`₹112,113,781.56` total). `0.00` for `Submitted`, `Rejected`, and `Approved` (`4,380`) claims.
- **Claim-Line Amount (`claim_lines.line_amount`):** Itemized service line charge (`quantity * unit_cost` rounded to 2 decimal places; `30` rows differ from `quantity * unit_cost` by exactly `₹0.01`).
- **Successful Payment Amount (`claim_payments.payment_amount` where `payment_status = 'Successful'`):** Actual disbursed transaction amount (`18,388` rows, summing to `₹112,113,781.56`, reconciling 100% with `claims.paid_amount`).
- **Pending Payment Amount (`claim_payments.payment_amount` where `payment_status = 'Pending'`):** `471` rows, all with `payment_amount = 0.00`.
- **Financial Ordering Invariant:** `0 <= paid_amount <= approved_amount <= submitted_amount` holds for 100% of claims.

### Proposed Definition
- **Authoritative Source of Truth:** `claims.submitted_amount`, `claims.approved_amount`, and `claims.paid_amount` are the canonical sources for claim-level financial totals in both SQL/Power BI and Python.

---

## 3. KPI Definitions

All formulas below are **Proposed Definitions** requiring joint sign-off from Person 1 and Person 2 (items marked **[Needs Approval]** have multiple valid business conventions).

| KPI | Proposed Formula | Approval Status |
|---|---|---|
| **Total Distinct Claims** | `COUNT(DISTINCT claims.claim_id)` (`25,000`) | Standard |
| **Total Patients** | `COUNT(DISTINCT patients.patient_id)` (`5,000` enrolled) | Standard |
| **Patients with Claims** | `COUNT(DISTINCT claims.patient_id)` (`4,606`) | Standard |
| **Patients without Claims** | `Total Patients - Patients with Claims` (`394`) | Standard |
| **Total Submitted Amount** | `SUM(claims.submitted_amount)` (`₹217,463,239.27`) | Standard |
| **Total Approved Amount** | `SUM(claims.approved_amount)` (`₹151,713,588.82`) | Standard |
| **Total Paid Amount** | `SUM(claims.paid_amount)` (`₹112,113,781.56`) | Standard |
| **Approval Rate** | **Option A (Amount-based):** `SUM(claims.approved_amount) / SUM(claims.submitted_amount)` (`69.77%`)<br>**Option B (Count-based):** `COUNT(claims where status IN ('Approved','Partially Paid','Paid')) / COUNT(claims)` (`79.93%` all claims, or `90.76%` excluding `Submitted`) | **[Needs Approval]** |
| **Payment Rate** | **Option A (Settlement of Approved):** `SUM(claims.paid_amount) / SUM(claims.approved_amount)` (`73.90%`)<br>**Option B (Share of Submitted):** `SUM(claims.paid_amount) / SUM(claims.submitted_amount)` (`51.56%`) | **[Needs Approval]** |
| **Avg Submitted Amount / Claim** | `SUM(claims.submitted_amount) / COUNT(DISTINCT claims.claim_id)` (`₹8,698.53`) | Standard |
| **Avg Paid Amount / Claim** | **Option A (All claims):** `SUM(claims.paid_amount) / COUNT(DISTINCT claims.claim_id)` (`₹4,484.55`)<br>**Option B (Paid/Partially Paid claims only):** `SUM(claims.paid_amount) / COUNT(DISTINCT claims where paid_amount > 0)` | **[Needs Approval]** |
| **Patient Utilization Rate** | **Enrolled Utilization Rate:** `Patients with Claims / Total Enrolled Patients` (`4,606 / 5,000 = 92.12%`); **Claims per Enrolled Patient:** `25,000 / 5,000 = 5.00` | **[Needs Approval]** |
| **Provider Concentration** | **Option A (Provider-side):** Top-N patients' share of a provider's claims<br>**Option B (Patient-side):** Share of a patient's claims at their primary provider (or HHI) | **[Needs Approval]** |
| **Anomaly Rate** | **Claim-level (Evaluation-only):** `COUNT(DISTINCT synthetic_anomaly_ground_truth.claim_id) / COUNT(DISTINCT claims.claim_id)` (`526 / 25,000 = 2.10%`) | **[Needs Approval]** |

---

## 4. Join Safety

### Why Direct Multi-Table Joins Inflate Sums (Confirmed Fact)
`claims` (`25,000` rows) has a **1-to-many** relationship with both `claim_lines` (`43,906` rows) and `claim_payments` (`18,859` rows, with `2,786` claims having >1 payment row). Joining `claims` directly to both `claim_lines` and `claim_payments` in a single query creates a **Cartesian fan-out per `claim_id`** (e.g., 3 lines × 2 payments = 6 rows for 1 claim), duplicating `claims.submitted_amount`, `claim_lines.line_amount`, and `claim_payments.payment_amount` in `SUM()` aggregations.

### Mandatory Safe Aggregation Strategy (Proposed Rule)
1. **Aggregate `claim_lines` by `claim_id` first** (producing `1` row per `claim_id`: `line_count`, `total_quantity`, `distinct_services`, `sum_line_amount`).
2. **Aggregate `claim_payments` by `claim_id` first** (producing `1` row per `claim_id`: `payment_count`, `successful_payment_count`, `pending_payment_count`, `sum_successful_payments`, `first_payment_date`, `last_payment_date`).
3. **Join the `claim_id`-level aggregated results to `claims`** (a safe 1-to-1 / 1-to-0..1 join).
4. In Power BI, keep `claim_lines` and `claim_payments` as separate fact tables connected to a `claims` dimension/bridge table—never aggregate `claims` amounts across an unaggregated `claim_lines × claim_payments` join.

---

## 5. Payment Handling

| Category | Confirmed Dataset Rule | Count (Claims / Rows) |
|---|---|---|
| **Successful Payments** | `claim_payments.payment_status = 'Successful'` (`payment_amount > 0`) | `18,388` payment rows (`₹112,113,781.56`) |
| **Pending Payments** | `claim_payments.payment_status = 'Pending'` (`payment_amount = 0.00` for 100% of rows) | `471` payment rows (`₹0.00`) |
| **Claims Without Payment Records** | Claims with `0` rows in `claim_payments` (`Submitted`, `Rejected`, and most `Approved` claims) | `8,927` claims |
| **Partially Paid Claims** | `claims.claim_status = 'Partially Paid'` (`0 < paid_amount < approved_amount`) | `1,747` claims |
| **Fully Paid Claims** | `claims.claim_status = 'Paid'` (`paid_amount == approved_amount > 0`) | `13,855` claims |

**Proposed Rule:** Payment transaction counts in operational KPIs should distinguish `successful_payment_count` from `pending_payment_count`, and financial totals should only sum `Successful` payments.

---

## 6. Patient Utilization

- **Confirmed Fact:** `5,000` patients are enrolled (`enrollment_date` in 2024); `4,606` have ≥1 claim in 2025, and `394` (`7.88%`) have `0` claims.
- **Proposed Definition:**
  - **Enrolled-Patient Utilization Metrics** (e.g., Claims per Enrolled Member, Per-Member-Per-Year [PMPY] / Per-Member-Per-Month [PMPM] Spend, and Patient Risk/Utilization Segmentation) **must include all `5,000` enrolled patients in the denominator**, assigning `0` claims and `₹0.00` spend to the `394` non-utilizing enrollees.
  - Any metric computed strictly over utilizing patients (`4,606`) must be explicitly labeled **"Active-Patient"** (e.g., *Active-Patient Avg Spend*).

---

## 7. Anomaly Handling

- **Confirmed Fact:** `synthetic_anomaly_ground_truth.csv` contains `530` rows across `526` unique `claim_id`s (`4` claims carry 2 anomaly types), covering 6 synthetic patterns (`High claim frequency`, `High claim amount`, `Repeated service pattern`, `Provider concentration pattern`, `Temporal expenditure spike`, `Duplicate-like claim pattern`).
- **Mandatory ML Safety Rule:** `synthetic_anomaly_ground_truth.csv` is **strictly evaluation-only**. Its columns (`anomaly_id`, `anomaly_type`, `anomaly_level`, `injection_reason`, `is_injected_anomaly`) must **never** be used as model input features (target leakage).
- **Synthetic Evaluation vs. Real-World Fraud:** As documented in `README.txt`, these records are controlled synthetic test patterns, **not** clinically or legally validated fraud. Model outputs must be framed as **utilization/billing anomaly scores** rather than fraud accusations.

---

## 8. ML Output Contract (Proposed Schemas)

All exported ML tables in `data/model_outputs/` must exclude patient names, `patient_code`, and unnecessary PII.

### 8.1 `claim_anomaly_predictions.csv`
| Column | Type | Description |
|---|---|---|
| `claim_id` | `int` | Foreign key to `claims.claim_id` |
| `claim_number` | `str` | Business claim reference (`CLM...`) |
| `predicted_is_anomaly` | `int` | Binary flag (`0` / `1`) at chosen threshold |
| `anomaly_score` | `float` | Normalized anomaly score (`[0.0, 1.0]`, higher = more anomalous) |
| `model_name` | `str` | Model identifier (e.g., `isolation_forest_v1`) |
| `scored_at` | `datetime` | UTC timestamp of scoring run |

### 8.2 `claim_anomaly_scores.csv`
| Column | Type | Description |
|---|---|---|
| `claim_id` | `int` | Foreign key to `claims.claim_id` |
| `raw_anomaly_score` | `float` | Unnormalized model decision score |
| `normalized_score` | `float` | Scaled `[0.0, 1.0]` score |
| `risk_band` | `str` | `Low` / `Medium` / `High` |
| `top_shap_feature_1` | `str` | Primary contributing feature name (SHAP) |
| `top_shap_value_1` | `float` | Primary SHAP contribution |
| `top_shap_feature_2` | `str` | Secondary contributing feature name (SHAP) |
| `top_shap_value_2` | `float` | Secondary SHAP contribution |

### 8.3 `patient_risk_segments.csv`
| Column | Type | Description |
|---|---|---|
| `patient_id` | `int` | Surrogate key (`patients.patient_id`); no `patient_code` or names |
| `utilization_segment` | `str` | Segment label (e.g., `Zero-Utilizer`, `Low`, `Moderate`, `High-Utilizer`) |
| `annual_claim_count` | `int` | 2025 claim count (`0` for non-utilizers) |
| `annual_submitted_amount` | `float` | 2025 total submitted INR |
| `mean_anomaly_score` | `float` | Mean claim anomaly score (`0.0` if 0 claims) |
| `max_anomaly_score` | `float` | Max claim anomaly score (`0.0` if 0 claims) |

### 8.4 `model_evaluation.csv`
| Column | Type | Description |
|---|---|---|
| `model_name` | `str` | Evaluated model name |
| `evaluation_scope` | `str` | e.g., `all_claims` or specific `anomaly_type` slice |
| `roc_auc` | `float` | ROC-AUC against `synthetic_anomaly_ground_truth` |
| `pr_auc` | `float` | Precision-Recall AUC (key for `2.10%` prevalence) |
| `precision_at_k` | `float` | Precision at top `k` flagged claims |
| `recall_at_k` | `float` | Recall at top `k` flagged claims |
| `f1_score` | `float` | F1 score at operating threshold |
| `evaluated_at` | `datetime` | UTC timestamp |

---

## 9. Financial Precision

- **Confirmed Fact:** Using exact `Decimal` arithmetic on `data/raw/`:
  - `claim_lines`: `43,876` rows have exact equality (`|quantity * unit_cost - line_amount| == ₹0.00`), `30` rows differ by exactly `₹0.01`, and `0` rows differ by `> ₹0.01`.
  - `claims` vs `claim_lines`: `24,975` claims have exact equality (`|submitted_amount - sum(line_amount)| == ₹0.00`), `25` claims differ by exactly `₹0.01`, and `0` claims differ by `> ₹0.01`.
- **Standardized Rule (Proposed):**
  - Store monetary columns as `DECIMAL(12,2)` in MySQL and compute reconciliation checks using `Decimal` or **integer paise** (`round(amount * 100)`) in Python—never raw `float64` threshold comparisons (`> 0.01`) that suffer IEEE-754 boundary noise.
  - **Tolerance Tiers:**
    - **Exact equality:** `₹0.00` (`0` paise)
    - **Acceptable rounding difference:** `<= ₹0.01` (`<= 1` paisa)
    - **Material discrepancy (FAIL):** `> ₹0.01` (`> 1` paisa)

---

## 10. Open Questions Requiring Approval (Person 1 & Person 2)

1. **Approval Rate Formula:** Use amount-based (`SUM(approved) / SUM(submitted)`) or count-based (and if count-based, exclude `Submitted` pending claims from the denominator)?
2. **Payment Rate Formula:** Define as `SUM(paid) / SUM(approved)` (settlement rate) or `SUM(paid) / SUM(submitted)`?
3. **Average Paid Amount Denominator:** Divide by all `25,000` claims or only claims with `paid_amount > 0`?
4. **Pending Payment Rows:** Exclude `Pending` (`₹0.00`) rows from payment-count KPIs, or track separately as `pending_payment_count`?
5. **Enrolled vs. Active Patient Denominator:** Confirm `5,000` enrolled patients as the default denominator for utilization KPIs, with `4,606` active patients clearly labeled separately.
6. **Provider Concentration Metric:** Agree on one primary definition (top-1 provider share per patient, top-N patient share per provider, or HHI).
7. **Ground-Truth Multi-Label Grain:** Confirm `526 / 25,000` (`2.10%`) as the claim-level anomaly rate and `anomaly_id` (`530` rows) for `anomaly_type` breakdowns.
8. **Post-2025 Dates in Power BI Slicers:** Confirm whether 2025 dashboard date filters bind to `claims.claim_date` (`2025-01-01` to `2025-12-31`) while allowing `discharge_date` (`<= 2026-01-10`) and `payment_date` (`<= 2026-02-13`) for LOS/settlement lag KPIs.
9. **Surrogate `patient_id` in `patient_risk_segments.csv`:** Confirm whether `patient_id` (integer surrogate key) is acceptable for SQL/Power BI joins, while strictly omitting `patient_code` and all PII.
