# Healthcare Claims & Utilization Analytics — Initial Dataset Inspection Report

**Inspection Date:** 2026-12-15  
**Dataset Location:** `data/raw/`  
**Scope:** Read-only initial inspection of all raw CSV, JSON, and TXT files. No files were modified, no cleaning was performed, and no machine learning models were trained.

---

## 1. Dataset Overview

**Confirmed Facts (from `README.txt`, `dataset_summary.json`, and direct inspection):**
- The dataset is a **synthetic** healthcare claims and utilization dataset (Version `1.0`, generation seed `20261213`).
- All monetary values are denominated in **INR (`₹`)**.
- The claim period spans **2025-01-01 through 2025-12-31** (`claims.claim_date`), while `discharge_date` extends to **2026-01-10** and `claim_payments.payment_date` extends to **2026-02-13** due to post-year-end discharge and payment settlement lag.
- Patient enrollment dates span **2024-01-01 to 2024-12-30** (all prior to 2025 claims).
- The dataset models a normalized relational schema consisting of 4 dimension/reference tables (`patients`, `providers`, `services`, `diagnoses`), 3 transactional tables (`claims`, `claim_lines`, `claim_payments`), 1 evaluation-only anomaly label table (`synthetic_anomaly_ground_truth`), and 4 metadata/documentation files (`data_dictionary.csv`, `README.txt`, `dataset_summary.json`, `validation_report.json`).
- **Privacy / PII Check:** `patients.csv` contains no patient names, addresses, phone numbers, emails, or government IDs—only synthetic identifiers (`patient_id`, `patient_code`), `date_of_birth`, `gender`, `city`, `state`, `enrollment_date`, and `insurance_plan`. `providers.csv` contains synthetic facility names (e.g., `Ahmedabad Clinic 001`).

---

## 2. File Inventory

All 12 files present in `data/raw/`:

| File Name | Size (Bytes) | Format | Role |
|---|---:|---|---|
| `patients.csv` | 322,445 | CSV | Patient demographics & insurance plan dimension |
| `providers.csv` | 6,784 | CSV | Healthcare provider directory dimension |
| `services.csv` | 538 | CSV | Medical service & standard cost catalog |
| `diagnoses.csv` | 628 | CSV | Diagnosis code & category reference |
| `claims.csv` | 2,378,255 | CSV | Claim-level header, dates, status, and financials |
| `claim_lines.csv` | 1,351,102 | CSV | Service-line itemized breakdown per claim |
| `claim_payments.csv` | 992,403 | CSV | Payment transactions linked to claims |
| `synthetic_anomaly_ground_truth.csv` | 59,652 | CSV | Evaluation-only injected anomaly registry |
| `data_dictionary.csv` | 1,850 | CSV | Column-level schema & suggested SQL Server types |
| `README.txt` | 2,011 | TXT | Dataset documentation, relationships, and rules |
| `dataset_summary.json` | 616 | JSON | Record counts and anomaly scenario counts |
| `validation_report.json` | 424 | JSON | Pre-computed boolean integrity check results |

---

## 3. Table Dimensions

Confirmed row counts, column counts, and exact row-level duplicate checks across all 9 CSV files:

| Table (`*.csv`) | Rows | Columns | Exact Duplicate Rows | Matches `dataset_summary.json` |
|---|---:|---:|---:|---|
| `patients.csv` | 5,000 | 8 | 0 | Yes (5,000) |
| `providers.csv` | 100 | 7 | 0 | Yes (100) |
| `services.csv` | 12 | 5 | 0 | Yes (12) |
| `diagnoses.csv` | 15 | 4 | 0 | Yes (15) |
| `claims.csv` | 25,000 | 13 | 0 | Yes (25,000) |
| `claim_lines.csv` | 43,906 | 6 | 0 | Yes (43,906) |
| `claim_payments.csv` | 18,859 | 6 | 0 | Yes (18,859) |
| `synthetic_anomaly_ground_truth.csv` | 530 | 6 | 0 | Yes (530) |
| `data_dictionary.csv` | 55 | 3 | 0 | N/A (metadata) |

---

## 4. Column Names and Data Types

Each table below lists the observed columns, inferred runtime data type from actual values, `suggested_sql_server_type` from `data_dictionary.csv`, null counts, and distinct non-null value counts.

### 4.1 `patients.csv` (5,000 rows × 8 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `patient_id` | integer | `INT` | 0 | 5,000 |
| `patient_code` | string | `VARCHAR` | 0 | 5,000 |
| `date_of_birth` | date | `DATE` | 0 | 4,510 |
| `gender` | string | `VARCHAR` | 0 | 4 (`Female`: 2,453, `Male`: 2,441, `Other`: 57, `Not disclosed`: 49) |
| `city` | string | `VARCHAR` | 0 | 12 |
| `state` | string | `VARCHAR` | 0 | 11 |
| `enrollment_date` | date | `DATE` | 0 | 365 |
| `insurance_plan` | string | `VARCHAR` | 0 | 4 (`Silver`: 1,781, `Gold`: 1,469, `Basic`: 1,256, `Platinum`: 494) |

### 4.2 `providers.csv` (100 rows × 7 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `provider_id` | integer | `INT` | 0 | 100 |
| `provider_code` | string | `VARCHAR` | 0 | 100 |
| `provider_name` | string | `VARCHAR` | 0 | 100 |
| `provider_type` | string | `VARCHAR` | 0 | 3 (`Clinic`: 40, `Hospital`: 38, `Diagnostic Centre`: 22) |
| `city` | string | `VARCHAR` | 0 | 12 |
| `state` | string | `VARCHAR` | 0 | 11 |
| `provider_tier` | string | `VARCHAR` | 0 | 3 (`Tier 2`: 40, `Tier 3`: 31, `Tier 1`: 29) |

### 4.3 `services.csv` (12 rows × 5 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `service_id` | integer | `INT` | 0 | 12 |
| `service_code` | string | `VARCHAR` | 0 | 12 |
| `service_name` | string | `VARCHAR` | 0 | 12 |
| `service_category` | string | `VARCHAR` | 0 | 7 |
| `standard_cost` | float | `DECIMAL(12,2)` | 0 | 12 (range `₹450.00` – `₹45,000.00`) |

### 4.4 `diagnoses.csv` (15 rows × 4 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `diagnosis_id` | integer | `INT` | 0 | 15 |
| `diagnosis_code` | string | `VARCHAR` | 0 | 15 |
| `diagnosis_category` | string | `VARCHAR` | 0 | 15 |
| `diagnosis_description` | string | `VARCHAR` | 0 | 15 |

### 4.5 `claims.csv` (25,000 rows × 13 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `claim_id` | integer | `BIGINT` | 0 | 25,000 |
| `claim_number` | string | `VARCHAR` | 0 | 25,000 |
| `patient_id` | integer | `INT` | 0 | 4,606 |
| `provider_id` | integer | `INT` | 0 | 100 |
| `diagnosis_id` | integer | `INT` | 0 | 15 |
| `claim_date` | date | `DATE` | 0 | 365 |
| `admission_date` | date | `DATE` | 20,118 (80.47%) | 365 |
| `discharge_date` | date | `DATE` | 20,118 (80.47%) | 373 |
| `claim_status` | string | `VARCHAR` | 0 | 5 (`Paid`: 13,855, `Approved`: 4,380, `Submitted`: 2,983, `Rejected`: 2,035, `Partially Paid`: 1,747) |
| `submitted_amount` | float | `DECIMAL(12,2)` | 0 | 24,616 |
| `approved_amount` | float | `DECIMAL(12,2)` | 0 | 19,710 |
| `paid_amount` | float | `DECIMAL(12,2)` | 0 | 15,426 |
| `created_at` | datetime | `DATETIME2` | 0 | 24,363 |

### 4.6 `claim_lines.csv` (43,906 rows × 6 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `claim_line_id` | integer | `BIGINT` | 0 | 43,906 |
| `claim_id` | integer | `BIGINT` | 0 | 25,000 |
| `service_id` | integer | `INT` | 0 | 12 |
| `quantity` | integer | `INT` | 0 | 3 |
| `unit_cost` | float | `DECIMAL(12,2)` | 0 | 40,522 |
| `line_amount` | float | `DECIMAL(12,2)` | 0 | 41,060 |

### 4.7 `claim_payments.csv` (18,859 rows × 6 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `payment_id` | integer | `BIGINT` | 0 | 18,859 |
| `claim_id` | integer | `BIGINT` | 0 | 16,073 |
| `payment_date` | date | `DATE` | 0 | 402 |
| `payment_amount` | float | `DECIMAL(12,2)` | 0 | 18,101 |
| `payment_method` | string | `VARCHAR` | 0 | 3 (`NEFT`: 6,689, `Bank transfer`: 6,151, `Direct settlement`: 6,019) |
| `payment_status` | string | `VARCHAR` | 0 | 2 (`Successful`: 18,388, `Pending`: 471) |

### 4.8 `synthetic_anomaly_ground_truth.csv` (530 rows × 6 cols)
| Column | Observed Type | Suggested SQL Type | Nulls | Unique Values |
|---|---|---|---:|---:|
| `anomaly_id` | integer | `BIGINT` | 0 | 530 |
| `claim_id` | integer | `BIGINT` | 0 | 526 |
| `anomaly_type` | string | `VARCHAR` | 0 | 6 |
| `anomaly_level` | string | `VARCHAR` | 0 | 2 |
| `injection_reason` | string | `VARCHAR` | 0 | 6 |
| `is_injected_anomaly` | integer | `VARCHAR` | 0 | 1 (all values are `1`) |

### 4.9 `data_dictionary.csv` (55 rows × 3 cols)
Columns: `table_name` (string, 8 unique), `column_name` (string, 46 unique), `suggested_sql_server_type` (string, 6 unique). All 55 data columns across the 8 data tables are documented.

---

## 5. Primary Keys and Foreign Keys

All primary key uniqueness and foreign key referential integrity checks were verified directly against the CSVs (confirming `validation_report.json`):

| Table | Primary Key | Alternate Unique Key(s) | Foreign Key(s) | Unmatched FKs |
|---|---|---|---|---:|
| `patients` | `patient_id` | `patient_code` | — | — |
| `providers` | `provider_id` | `provider_code`, `provider_name` | — | — |
| `services` | `service_id` | `service_code`, `service_name` | — | — |
| `diagnoses` | `diagnosis_id` | `diagnosis_code` | — | — |
| `claims` | `claim_id` | `claim_number` | `patient_id` → `patients.patient_id`<br>`provider_id` → `providers.provider_id`<br>`diagnosis_id` → `diagnoses.diagnosis_id` | 0<br>0<br>0 |
| `claim_lines` | `claim_line_id` | — | `claim_id` → `claims.claim_id`<br>`service_id` → `services.service_id` | 0<br>0 |
| `claim_payments` | `payment_id` | — | `claim_id` → `claims.claim_id` | 0 |
| `synthetic_anomaly_ground_truth` | `anomaly_id` | — *(Note: `claim_id` has 4 duplicates)* | `claim_id` → `claims.claim_id` | 0 |

---

## 6. Table Relationships

```text
patients (1) ──────────< (0..*) claims (1) ──────────< (1..*) claim_lines (*) >────────── (1) services
providers (1) ─────────< (1..*) claims (1) ──────────< (0..*) claim_payments
diagnoses (1) ─────────< (1..*) claims (1) ──────────< (0..2) synthetic_anomaly_ground_truth
```

**Observed Cardinalities & Behavioral Notes:**
- **Patients → Claims:** 4,606 of 5,000 patients have at least one claim; **394 patients (7.88%) have 0 claims** in 2025.
- **Providers → Claims:** All 100 providers appear in `claims.csv`.
- **Diagnoses → Claims:** All 15 diagnoses appear in `claims.csv`.
- **Claims → Claim Lines:** Every single claim has at least 1 claim line (`0` claims without lines; average `1.76` lines per claim).
- **Services → Claim Lines:** All 12 services appear in `claim_lines.csv`.
- **Claims → Claim Payments:** 16,073 claims have at least 1 payment row (2,786 claims have >1 payment row, e.g. split/partial or pending+successful rows), while **8,927 claims have 0 payment rows** (corresponding to `Approved` [4,380], `Submitted` [2,983], `Rejected` [2,035] minus any with `Pending` payment rows).
- **Claims → Ground Truth:** 526 unique claims appear in `synthetic_anomaly_ground_truth.csv`, with 4 claims appearing twice (see Section 8).

---

## 7. Data-Quality Findings

### 7.1 Confirmed Clean / Validated Checks
- **No unexpected missing values:** Only `claims.admission_date` and `claims.discharge_date` contain nulls (20,118 rows each, `80.47%`). Both columns are null/non-null in exact lockstep (`0` mismatches), indicating outpatient/non-inpatient claims (`4,882` inpatient claims with both dates).
- **Date consistency:**
  - `0` claims with `discharge_date < admission_date`.
  - `0` claims with `claim_date < admission_date`.
  - `0` claims with `claim_date < patient.enrollment_date` or `claim_date < patient.date_of_birth`.
- **Financial ordering (`0 <= paid_amount <= approved_amount <= submitted_amount`):**
  - `0` negative amounts, `0` zero `submitted_amount`, `0` cases where `approved_amount > submitted_amount`, and `0` cases where `paid_amount > approved_amount`.
  - Total submitted: `₹217,463,239.27` (mean `₹8,698.53`, range `₹78.09` – `₹936,286.87`).
  - Total approved: `₹151,713,588.82` (mean `₹6,068.54`, range `₹0.00` – `₹902,280.72`).
  - Total paid: `₹112,113,781.56` (mean `₹4,484.55`, range `₹0.00` – `₹280,655.07`).
- **Payment reconciliation:** `0` discrepancies between `claims.paid_amount` and the sum of `Successful` `claim_payments.payment_amount` per claim (`₹112,113,781.56` total). All 471 `Pending` payment rows have `payment_amount = 0.00`.
- **Claim status vs. financials:**
  - `Submitted` (2,983) and `Rejected` (2,035): `approved_amount = 0`, `paid_amount = 0` for 100% of rows.
  - `Approved` (4,380): `approved_amount > 0`, `paid_amount = 0` for 100% of rows.
  - `Partially Paid` (1,747): `0 < paid_amount < approved_amount` (total approved `₹15.68M`, total paid `₹7.57M`).
  - `Paid` (13,855): `paid_amount = approved_amount` (`₹104.55M`).

### 7.2 Minor Discrepancies & Schema Observations
1. **Floating-point / rounding differences of `₹0.01`:**
   - In `claim_lines.csv`, **21 rows** have `|quantity * unit_cost - line_amount| = 0.01`.
   - Between `claims.csv` and `claim_lines.csv`, **10 claims** have `|submitted_amount - sum(line_amount)| = 0.01`. All 10 belong to `synthetic_anomaly_ground_truth.csv` (5 `High claim amount`, 5 `Temporal expenditure spike`).
2. **`data_dictionary.csv` type mismatch:** `synthetic_anomaly_ground_truth.is_injected_anomaly` is documented as `VARCHAR` in `data_dictionary.csv`, whereas all 530 values in the CSV are integer `1`.
3. **Exact duplicate-like claims:** `0` claims share the exact 5-tuple `(patient_id, provider_id, diagnosis_id, claim_date, submitted_amount)` (confirming that injected "Duplicate-like claim pattern" records intentionally vary at least one field, such as `claim_date` or `submitted_amount`).

---

## 8. Anomaly-Label Assessment (`synthetic_anomaly_ground_truth.csv`)

- **Structure:** 530 rows across **526 unique `claim_id`s** (`2.10%` of the 25,000 claims).
- **Multi-label overlap:** 4 claims (`claim_id`s `9806`, `13708`, `16317`, `23648`) appear **twice** in the table, each combining `High claim frequency` with one other pattern (`Repeated service pattern` ×2, `Temporal expenditure spike` ×1, `Provider concentration pattern` ×1).
- **Positive-only registry:** `is_injected_anomaly` is `1` for every row in this file; normal claims are absent from this file.
- **Breakdown by `anomaly_type`, `anomaly_level`, and `injection_reason`:**

| `anomaly_type` | Count | `anomaly_level` | `injection_reason` |
|---|---:|---|---|
| `High claim frequency` | 120 | `Moderate` | Selected patients receive a concentrated share of generated claims |
| `High claim amount` | 100 | `High` | Service-line prices and submitted amount multiplied by a controlled factor |
| `Repeated service pattern` | 100 | `Moderate` | Multiple lines in selected claims repeat the same service |
| `Provider concentration pattern` | 80 | `Moderate` | Selected claims assigned to a patient's previously used provider |
| `Temporal expenditure spike` | 80 | `Moderate` | Selected claim service-line amounts increased by a controlled factor |
| `Duplicate-like claim pattern` | 50 | `Moderate` | Selected claims partially match earlier same-patient provider/date/service patterns |

**Assessment of Meaning & Limitations:**
- As explicitly stated in `README.txt`, these are **synthetic test patterns** (not real fraud), and `synthetic_anomaly_ground_truth.csv` is **evaluation-only**—it must **never** be joined as input features (target leakage).
- Notice that 4 of the 6 patterns (`High claim frequency`, `Provider concentration pattern`, `Temporal expenditure spike`, `Duplicate-like claim pattern`) are **relational/temporal/patient-history patterns** rather than single-row attributes. Detecting them requires patient-level, provider-level, and rolling-window aggregations.

---

## 9. Analytics & Machine Learning Opportunities

### 9.1 Analytics Opportunities
- **Claim-level:** Cost variance vs. `services.standard_cost`, approval/denial rate by `provider_tier` / `insurance_plan` / `diagnosis_category`, inpatient length-of-stay (`discharge_date - admission_date`), payment settlement lag (`payment_date - claim_date`), and pending/unpaid claim aging.
- **Patient-level:** Per-member-per-month (PMPM) utilization and spend, high-cost / high-frequency patient segmentation (including the 394 zero-claim enrollees), provider loyalty/concentration, and diagnosis/service comorbidity pathways.

### 9.2 Potential Machine Learning Targets & Suitability Assessment
1. **Unsupervised / Semi-Supervised Anomaly Detection (Recommended Primary Use of Ground Truth):**
   - *Goal:* Score claims (or patient-provider-time windows) for anomalous utilization/billing behavior (e.g., Isolation Forest, LOF, Autoencoders, plus rule/graph features) and **evaluate** precision@k, recall, and ROC-AUC/PR-AUC against `synthetic_anomaly_ground_truth.csv` (526 positive claims out of 25,000).
   - *Suitability:* **High.** Aligns directly with `README.txt`'s intended evaluation-only role for the ground-truth table.
2. **Supervised Anomaly Classification (Caution Required):**
   - *Target:* Binary `is_injected_anomaly` (526 positives / 24,474 negatives = `2.10%` positive rate) or multi-class `anomaly_type`.
   - *Suitability:* **Feasible for benchmarking, but requires strict leakage & split discipline.** Because 120 anomalies are patient-level (`High claim frequency`) and 80 are provider-concentration, a naive random claim split will leak patient/provider identities. **Group/patient-aware or time-based splits** are required, and because labels are synthetic injections, a supervised classifier learns synthetic injection artifacts rather than generalizable clinical fraud.
3. **Claim Approval / Rejection / Settlement Prediction (Supervised):**
   - *Targets:* `claim_status` (multi-class or binary `Rejected` vs. `Approved`/`Paid`), `approved_amount` / approval ratio (`approved_amount / submitted_amount`), or payment settlement lag.
   - *Suitability:* **Conditional — needs verification.** Before modeling, we should check whether `claim_status` and `approved_amount` have meaningful deterministic/probabilistic drivers in `claims`, `patients`, `providers`, `services`, and `diagnoses` rather than purely uniform random assignment.
4. **Patient High-Utilizer / Next-Period Cost Prediction (Supervised):**
   - *Target:* Patient-level total `submitted_amount` or claim count in H2 2025 using H1 2025 features.
   - *Suitability:* **Moderate to High**, depending on temporal autocorrelation in the synthetic generator.

---

## 10. Questions Requiring Clarification

1. **Primary ML Focus:** Should the ML module prioritize **unsupervised anomaly detection** (evaluated against `synthetic_anomaly_ground_truth.csv` per `README.txt`), **supervised claim-outcome/cost prediction** (e.g., rejection risk, approval ratio, high-cost utilization), or both?
2. **Grain of Anomaly Detection:** Since 4 claims have multiple anomaly labels and several anomaly types are patient- or provider-level (`High claim frequency`, `Provider concentration pattern`), should anomaly scoring be surfaced at the **claim level**, **patient-level**, or both in the FastAPI + React UI?
3. **RAG / Generative AI Scope:** What knowledge sources should the RAG pipeline index (e.g., `data_dictionary.csv`, `services.csv`, `diagnoses.csv`, generated analytics summaries, or external clinical/policy documents)?
4. **Python Environment Setup:** During this inspection, `python`/`py` in the current shell pointed to unconfigured Windows Store aliases. Should we initialize a dedicated Python virtual environment (`.venv`) and `requirements.txt` / `pyproject.toml` in the next stage?
