# POLYVALA Open Specialty Polymer TDS Dataset (`v1.2`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25660512.svg)](https://doi.org/10.5281/zenodo.25660512)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Machine-readable, condition-normalized Technical Datasheet (TDS) dataset for **515 commercial specialty & engineering polymer grades**, curated by **[POLYVALA](https://polyvala.com)** (Shanghai Polyvala Plastics Co., Ltd.).

> **Website-Aligned Release (`v1.2`)**: All 515 specialty polymer grades from the POLYVALA online catalog, upgraded from `v1.1` with official TDS verification, normalized MFR test conditions, CAS numbers, Polymer SMILES (`repeat_unit_psmiles`), and deep-mined mechanical/thermal properties.

## Why This Dataset Exists
Most polymer property data is trapped inside unstructured PDF datasheets with inconsistent units (°F vs °C, psi vs MPa) and missing test conditions (an MFR value without temperature/load is unusable for ML or engineering comparison). This dataset provides:
- **Explicit MFR/MVR Test Conditions:** **412/423 (97.4%)** normalized into `mfr_temp_c`, `mfr_load_kg`, `mfr_condition_norm`, and `mfr_standard`.
- **ML-Ready Chemical Identifiers:** **508/515 (98.6%)** `cas_number` and **508/515 (98.6%)** canonical Polymer SMILES (`repeat_unit_psmiles`).
- **Strict Provenance & Zero Imputation:** **453/487 (93.0%)** commercial-grade verification rate (`TDS_Verified` + `Public_Spec_Verified`), with zero fabricated values and full SI unit normalization.

## Files Included
| File | Format | Best For |
| :--- | :--- | :--- |
| `data/polyvala_specialty_polymer_tds_v1.2.csv` | UTF-8 CSV | Excel, R, Pandas, quick inspection |
| `data/polyvala_specialty_polymer_tds_v1.2.parquet` | Apache Parquet | Data science & ML pipelines (strongly typed numeric columns) |
| `data/polyvala_specialty_polymer_tds_v1.2.jsonl` | JSON Lines | LLM / RAG indexing, API ingestion |
| `schema/frictionless_schema.json` | Frictionless Table Schema | Automated validation & schema governance |
| `DATACARD.md` | Markdown | Full per-family coverage metrics, methodology & limitations |
| `CITATION.cff` | CFF 1.2.0 | Academic citation metadata |

## Quick Start (Python)
```python
import pandas as pd

# Read typed Parquet (recommended) or CSV
df = pd.read_parquet("data/polyvala_specialty_polymer_tds_v1.2.parquet")

# Example: Filter verified grades tested at 190 °C / 2.16 kg with MFR 1-5 g/10 min
subset = df[
    (df["verification_level"] == "TDS_Verified") &
    (df["mfr_condition_norm"] == "190 °C / 2.16 kg") &
    (df["mfr_value_num"].between(1.0, 5.0))
]
print(subset[["producer", "grade", "polymer_family", "density_g_cm3", "mfr_value_num", "tm_c"]].head(10))
```

## Changelog (`v1.2`)
- Upgraded from `v1.1` (basic catalog table) to a **44-column machine-readable schema**.
- Added explicit **MFR test conditions** (`mfr_temp_c`, `mfr_load_kg`, `mfr_condition_norm`, `mfr_standard`) — **97.4% coverage** across MFR rows.
- Added **CAS numbers (98.6%+)** and **Polymer SMILES (`repeat_unit_psmiles`, 98.6%+)** for ML/cheminformatics pipelines.
- Deep-mined mechanical (`tensile_strength_mpa`, `elongation_at_break_pct`, `flexural_modulus_mpa`) and thermal (`tm_c`, `tg_c`, `vicat_c`, `hdt_c`) values from archived official manufacturer PDFs; fixed legacy Fahrenheit/amorphous `tm_c` anomalies.
- Added typed **Apache Parquet**, **JSONL**, **Frictionless Table Schema**, **DATACARD.md**, and **CITATION.cff**.

## Sourcing & Technical Support
Need samples, official CoA/TDS documents, or China/global supply for any grade in this dataset?
- Website & Live Catalog: [https://polyvala.com](https://polyvala.com)
- Open Data Portal: [https://polyvala.com/data/](https://polyvala.com/data/)
- Contact: `sales@polyvala.com`
