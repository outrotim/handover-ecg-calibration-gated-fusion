# Calibration-Gated Electro-Hemodynamic Fusion for Surgical Handover

Reproducible analysis code, locked hyperparameter/gating configurations, live single-thread CPU inference benchmarking scripts, dimensionality-dilution sensitivity sweeps (`k = 4–64`), and non-patient aggregate results accompanying:

> **Calibration-Gated Electro-Hemodynamic Fusion Prevents Embedding Dilution and Stratifies Normotensive Post-Handover Organ Injury**

## Repository Contents

- `scripts/01_build_clean_mimic_handover_cohort.py` — MIMIC-IV v3.1 + MIMIC-IV-ECG v1.0 open cardiac-surgery 24-h ICU handover cohort purification (`N = 5,617` unique patients; 44-code ICD-9 open allowlist + ICD-10-PCS `02*` open-approach `'0'`; strict `charttime <= T0` & `storetime <= T0`; strictly in-ICU `[intime, T0]` ECGs).
- `scripts/02_build_clean_vitaldb_handover_cohort.py` — VitalDB noncardiac emergence cohort purification (`N = 5,149` primary 500-Hz ECG / `5,167` all-comers; complete ESRD/dialysis/kidney-transplant exclusion across labs, `opname`, and `dx`; strict `opend - 1.0 s` Lead-II ECG truncation).
- `scripts/03_run_dual_cohort_handover_modeling.py` — Nested Stages 0–3, strictly hyperparameter-matched comparators (`Fair 64-PCA`, `Fair 8-PCA`, `Fair 64-PCA XGB-only`, `Ungated 8-PCA`), calibration-gated stacking (`gamma`), 2,000-replicate patient-cluster bootstraps, and 26-covariate Huber–White (HC0) normotensive stress testing.
- `scripts/10_run_ab_strengthening_audits.py` — Live 5-fold CPU bedside inference latency benchmark (`46.66 ms` median 1-thread CPU across 200 admission-matched raw WFDB pairs, zero GPU, zero exceptions), vasopressor-stratified normotension, and paired decision-curve net-benefit bootstraps.
- `scripts/17_run_b1_b2_revisions.py` — Hyperparameter-matched PCA dimensionality sweep (`k in {4, 8, 16, 32, 64}`) and out-of-train normotensive waveform strain physiological interpretability profiling.
- `scripts/05b_build_supp_fig_s2_r_layers.R` — Publication R visualization script for Supplementary Figure S2.
- `configs/locked_hyperparameters_and_gating.json` — Frozen hyperparameters, CV protocol, and calibration-gate coefficients.
- `aggregate_results/` — Non-patient aggregate tables and locked JSON metrics (zero individual-level clinical or waveform records).

## Data Access & Governance (No Patient Data Included)

In strict compliance with the PhysioNet Credentialed Health Data Use Agreement (DUA) and VitalDB terms of use, **no individual-level patient records or raw waveforms are distributed in this repository**:

1. **MIMIC-IV v3.1 & MIMIC-IV-ECG v1.0**: Credentialed researchers who have completed Collaborative Institutional Training Initiative (CITI) Human Research training and signed the PhysioNet DUA may obtain both datasets at <https://physionet.org>.
2. **VitalDB**: De-identified surgical biosignal and clinical tables (Seoul National University Hospital IRB H-1408-101-605) are publicly accessible at <https://vitaldb.net>.
3. **ECGFounder**: Frozen 1D-ResNet pretrained weights are obtained from the original authors (Li et al., *NEJM AI* 2025; doi:10.1056/aioa2401033).

## Reproduction Workflow

```bash
pip install -r requirements.txt

export STUDY_WORKDIR="./workdir"
export MIMIC_IV_DIR="/path/to/mimic-iv-3.1"
export MIMIC_IV_ECG_DIR="/path/to/mimic-iv-ecg-1.0"
export VITALDB_DATA_DIR="/path/to/vitaldb"

python3 scripts/01_build_clean_mimic_handover_cohort.py
python3 scripts/02_build_clean_vitaldb_handover_cohort.py
python3 scripts/03_run_dual_cohort_handover_modeling.py
python3 scripts/10_run_ab_strengthening_audits.py
python3 scripts/17_run_b1_b2_revisions.py
```

## Archival Release

Tagged release `v1.0.0` is prepared with `CITATION.cff` for archival DOI minting via Zenodo–GitHub integration.
