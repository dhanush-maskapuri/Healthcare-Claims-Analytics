CLAIMS & UTILIZATION ANALYTICS — SYNTHETIC DATASET
=================================================
Version: 1.0 | Seed: 20261213 | Currency: INR (₹)
Claim period: 2025-01-01 through 2025-12-31

RECORD COUNTS
Patients: 5,000
Providers: 100
Services: 12
Diagnoses: 15
Claims: 25,000
Claim lines: 43,906
Payment transactions: 18,859
Ground-truth anomaly labels: 530

FILES
patients.csv, providers.csv, services.csv, diagnoses.csv, claims.csv,
claim_lines.csv, claim_payments.csv, synthetic_anomaly_ground_truth.csv,
data_dictionary.csv, dataset_summary.json, validation_report.json.

RELATIONSHIPS
patients.patient_id -> claims.patient_id
providers.provider_id -> claims.provider_id
diagnoses.diagnosis_id -> claims.diagnosis_id
claims.claim_id -> claim_lines.claim_id
services.service_id -> claim_lines.service_id
claims.claim_id -> claim_payments.claim_id
claims.claim_id -> synthetic_anomaly_ground_truth.claim_id

IMPORTANT
All records are synthetic. They do not represent real patients, providers,
healthcare prices, diagnoses, insurance transactions, or Indian industry
statistics. Not for clinical, insurance, fraud, or payment decisions.
The ground-truth anomaly table is evaluation-only. Never use anomaly labels
as model input features (target leakage).
Injected patterns include high amounts, concentrated claim frequency,
repeated service lines, provider concentration, temporal spikes, and
duplicate-like records. These are synthetic test patterns, not proof of fraud.

FINANCIAL LOGIC
For each claim: 0 <= paid_amount <= approved_amount <= submitted_amount.
Successful payment transactions sum to claims.paid_amount.
Pending payment rows have zero payment amount.
The sum of claim lines should reconcile to submitted_amount; inspect the
injected high-amount and temporal cases as part of anomaly/reconciliation work.

LOAD ORDER
patients, providers, services, diagnoses, claims, claim_lines,
claim_payments, synthetic_anomaly_ground_truth.
Use DECIMAL(12,2) for monetary columns in SQL Server.
