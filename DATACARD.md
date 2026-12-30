# Data Card: POLYVALA Open Specialty Polymer TDS Dataset (v1.2)

## 1. Dataset Summary
- **Publisher:** Shanghai Polyvala Plastics Co., Ltd. ([polyvala.com](https://polyvala.com))
- **Maintainer:** Bill Chen (ORCID: [0009-0007-4312-6681](https://orcid.org/0009-0007-4312-6681))
- **Version:** `v1.2` (2026-12-30)
- **Concept DOI (Always resolves to latest):** [`10.5281/zenodo.25660512`](https://doi.org/10.5281/zenodo.25660512)
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (Free for commercial, academic, and ML/AI use with attribution)
- **Scope:** **Website-Aligned Release (`v1.2`)**: All 515 specialty polymer grades from the POLYVALA online catalog, upgraded from `v1.1` with official TDS verification, normalized MFR test conditions, CAS numbers, Polymer SMILES (`repeat_unit_psmiles`), and deep-mined mechanical/thermal properties.

## 2. Quality & Provenance Summary
| Metric | Value |
| :--- | :--- |
| Total Grades | **515** rows × **44** standardized columns |
| Official TDS Verified (`TDS_Verified`) | **408** (79.2%) |
| Public Spec Verified (`Public_Spec_Verified`) | **60** (11.7%) |
| Catalog Only (`Catalog_Only`) | **47** (9.1%) |
| Commercial-Grade Verification Rate | **453/487 (93.0%)** |
| China Domestic Specialty Grades | **34** |
| CAS Registry Number Coverage | **508/515 (98.6%)** |
| Polymer SMILES (`repeat_unit_psmiles`) Coverage | **508/515 (98.6%)** |
| MFR Test Condition Coverage (among MFR rows) | **412/423 (97.4%)** |
| Mean Core-15 Field Completeness | **70.7%** |

## 3. Applicable-Family Coverage (Polymer Physics-Aware)
In specialty polymer datasheets, several physical properties are **physically conditional or mutually exclusive** (e.g., amorphous polymers such as PC, COC/COP, PEI, and PPSU have no crystalline melting point `tm_c`; PTFE is not melt-processable and has no MFR; oxygen barrier `otr_barrier` applies to EVOH; flexible tie-layers and extrusion-coating resins are specified by MFR/Tm/Vicat rather than flexural modulus):

- **`tm_c` (Semi-crystalline grades only):** 399/451 (**88.5%**)
- **`mfr_value_num` (Melt-processable non-PTFE grades):** 423/498 (**84.9%**)
- **`mfr_condition_norm` (Among grades with MFR):** 412/423 (**97.4%**)
- **`otr_barrier` (EVOH barrier grades only):** 17/22 (**77.3%**)

### Breakdown by Polymer Family
| Polymer Family | N | Density | MFR | Tm | Tg | Tensile | Elong | Flex Mod | Vicat/HDT |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| POE / OBC | 160 | 92.5% | 97.5% | 87.5% | 42.5% | 66.9% | 76.9% | 61.3% | 41.9% |
| Tie-Layer & Compatibilizers | 95 | 98.9% | 97.9% | 96.8% | 3.2% | 13.7% | 12.6% | 10.5% | 25.3% |
| Acrylic Copolymers (EAA/EMAA/EMA/EBA) | 63 | 96.8% | 95.2% | 96.8% | 0.0% | 46.0% | 44.4% | 31.7% | 54.0% |
| COC / COP | 48 | 77.1% | 66.7% | 2.1% | 85.4% | 52.1% | 56.2% | 25.0% | 41.7% |
| Specialty High-Temp (PEEK/PPS/PTFE/LCP/PEI/PPSU) | 44 | 77.3% | 18.2% | 47.7% | 65.9% | 77.3% | 54.5% | 77.3% | 63.6% |
| Ionomer | 30 | 93.3% | 93.3% | 93.3% | 0.0% | 36.7% | 36.7% | 26.7% | 80.0% |
| Engineering Plastics (PA/PC/PBT/POM) | 23 | 100.0% | 52.2% | 73.9% | 17.4% | 82.6% | 69.6% | 69.6% | 69.6% |
| EVOH Barrier | 22 | 100.0% | 100.0% | 100.0% | 54.5% | 36.4% | 36.4% | 36.4% | 36.4% |
| Fluoropolymers (PTFE/PVDF/PFA/FEP) | 17 | 94.1% | 0.0% | 76.5% | 0.0% | 41.2% | 41.2% | 0.0% | 0.0% |
| PP (Transparent / Specialty) | 8 | 62.5% | 87.5% | 0.0% | 0.0% | 12.5% | 12.5% | 12.5% | 75.0% |
| Functional Masterbatch | 5 | 100.0% | 100.0% | 100.0% | 0.0% | 0.0% | 0.0% | 0.0% | 20.0% |

## 4. Verification Hierarchy & Zero-Hallucination Policy
1. **`TDS_Verified`**: Directly extracted and cross-checked against an archived official manufacturer PDF datasheet or official manufacturer grade table.
2. **`Public_Spec_Verified`**: Verified against reputable engineering polymer databases (CAMPUS / MaterialDataCenter / LookPolymers / manufacturer technical bulletins).
3. **`Catalog_Only`**: Commercial grade listed on POLYVALA's catalog where an open public PDF is unavailable (e.g., NDA-gated domestic lines or discontinued grades). Missing physical values are strictly left **blank (`null`)** — never estimated or imputed.

## 5. Intended Use & Limitations
- **Intended for:** Polymer informatics, ML property prediction (using `repeat_unit_psmiles` + `mfr_condition_norm`), automated material screening, RAG / LLM grounding, and R&D grade comparison.
- **Not for:** Final structural safety certification without consulting the manufacturer's latest lot-specific Certificate of Analysis (CoA) and official TDS.
