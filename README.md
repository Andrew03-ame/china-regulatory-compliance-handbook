# China Regulatory Compliance Handbook (2026 Edition)

**Practical Pre-Market Statutory Matrices for MEE Order No. 40 (Chemicals), NMPA CSAR (Cosmetics & NCI), and State Council Decree No. 677 (Pesticides)**

[![Edition](https://img.shields.io/badge/Edition-2026.12-0f4c81)](https://regulix.net)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-2ea44f)](https://creativecommons.org/licenses/by/4.0/)
[![Authority Scope](https://img.shields.io/badge/Scope-MEE%20%7C%20NMPA%20%7C%20MARA-1d3557)](https://regulix.net/about)

An open engineering and regulatory affairs reference maintained for global chemical manufacturers, cosmetic brands, specialty ingredient suppliers, and agrochemical exporters evaluating pre-market approval pathways in China.

---

## 1. Executive Regulatory Scope

China enforces strict pre-manufacture and pre-import statutory approvals across specialty chemicals, personal care products, and crop protection products. Determine the applicable inventory status, registration, or filing before import or domestic manufacture.

| Regulatory Regime | Competent Authority | Core Statutory Instrument | Overseas Applicant Requirement | Detailed Matrix in This Repo |
| :--- | :--- | :--- | :--- | :--- |
| **New Chemical Substances** | Ministry of Ecology and Environment (**MEE** / SCC-MEE) | **MEE Order No. 40** (*Measures on the Environmental Management Registration of New Chemical Substances*) | Eligible China-based producer or importer | [MEE Order No. 40 Matrix](./guides/mee-order-40-matrix.md) |
| **Cosmetics & New Cosmetic Ingredients (NCI)** | National Medical Products Administration (**NMPA** / NIFDC) | **CSAR** (*Cosmetics Supervision and Administration Regulation*, State Council Order No. 727) | Mandatory **Domestic Responsible Person (DRP)** in China | [NMPA CSAR & NCI Guide](./guides/nmpa-csar-cosmetics-nci.md) |
| **Agrochemicals & Pesticides** | Ministry of Agriculture and Rural Affairs (**MARA** / ICAMA) | **Regulations on Pesticide Administration** (Decree No. 677) & MARA Dossier Rules | Overseas producer applies to MARA under its registration rules | [MARA Pesticide Registration Guide](./guides/mara-pesticide-registration.md) |

---

## 2. Step-Zero Pre-Screening: Official Inventory Verification

Before commissioning GLP toxicology, ecotoxicology, or field efficacy studies, regulatory teams must verify whether each substance or ingredient is already listed on China's statutory inventories:

1. **Industrial & Specialty Chemicals — IECSC (*Inventory of Existing Chemical Substances in China*)**
   - Check identity and allowed uses against the current inventory and official updates.
   - A substance absent from IECSC may require registration before manufacture or import. Review scope under Articles 2–4 of [MEE Order No. 40](https://www.mee.gov.cn/gzk/gz/202610/t20261027_1184709.shtml).
   - **Free Public Lookup**: Run an instant CAS or chemical name check via the [China IECSC chemical inventory search](https://regulix.net/inventory-search) on Regulix.
   - *Note on Confidential IECSC Entries*: If a substance does not appear in the public IECSC database, an official formal inquiry can be submitted to SCC-MEE to verify whether it resides in the confidential section before initiating new substance testing.

2. **Cosmetic Formulations & Raw Materials — IECIC (*Inventory of Existing Cosmetic Ingredients in China*)**
   - Records ingredients with a history of use. Check the current inventory, applicable restrictions, and formula safety evidence against [NMPA’s IECIC announcement](https://english.nmpa.gov.cn/2025-07/21/c_1118073.htm).
   - Any functional or structural raw material absent from IECIC is regulated as a **New Cosmetic Ingredient (NCI)** requiring pre-market NMPA notification or registration.
   - **Free Public Lookup**: Screen INCI names, CAS numbers, and historical use concentrations using the [online IECIC cosmetic ingredient lookup](https://regulix.net/iecic-search).

---

## 3. Pre-Market Triage Decision Tree

```text
Product Entering China (Import or Domestic Production)
│
├── 1. Industrial / Specialty Chemical / Polymer / Intermediate?
│     ├── Listed on Public or Confidential IECSC?
│     │     ├── YES → Check "New Use Environmental Management" restrictions specified in the inventory
│     │     └── NO  → Regulated under MEE Order No. 40:
│     │               • < 1 t/yr ( or Polymer w/ ≤2% new monomer / PLC ) → Formal Registration
│     │               • 1 – <10 t/yr → Simplified Registration (Phys-Chem + Persistence/Bioaccum/Ecotox)
│     │               • ≥ 10 t/yr    → Regular Registration (Tiered Toxicology + Ecotoxicology + ERA)
│
├── 2. Finished Cosmetic Product or Cosmetic Raw Material?
│     ├── Raw Material NOT in IECIC?
│     │     └── Regulated as New Cosmetic Ingredient (NCI) → High-risk Registration vs. General Notification + 3-Year Monitoring
│     └── Finished Formula (All ingredients in IECIC & compliant with STSC)?
│           ├── Whitening, Anti-hair loss, Sunscreen, Hair dye, Perm? → NMPA Special Cosmetic Registration
│           └── General Skincare, Makeup, Haircare, Body wash?       → NMPA General Cosmetic Filing (via DRP)
│
└── 3. Technical Pesticide (TC/TK) or Formulated Crop/Public-Health Product?
      └── Regulated under MARA / ICAMA:
            • New Active Ingredient / New Formulation / New Use Scope → Full New Pesticide Registration
            • Me-Too / Equivalent Technical Material (TC)             → Chemical Equivalence + Reduced Tiered Dossier
```

---

## 4. Detailed Domain Reference Guides

- [`guides/mee-order-40-matrix.md`](./guides/mee-order-40-matrix.md) — Tonnage thresholds, formal registration for eligible polymers, basic dossier requirements, and applicant eligibility under MEE Order No. 40.
- [`guides/nmpa-csar-cosmetics-nci.md`](./guides/nmpa-csar-cosmetics-nci.md) — Imported general cosmetic filing vs. special cosmetic registration, NMPA Ingredient Submission Codes (Annex 14), Full-Version Cosmetic Safety Assessment, and NCI 3-year post-approval safety monitoring obligations.
- [`guides/mara-pesticide-registration.md`](./guides/mara-pesticide-registration.md) — Overseas agrochemical manufacturer registration pathways, product chemistry, study planning, and registration trial requirements.

---

## 5. Regulatory Practice & CBI Independence Note

When assigning regulatory and commercial responsibilities, confirm the eligible applicant or responsible entity for the specific regime. Document who can access confidential composition, impurity profiles, and supplier information.

For case-specific pathway feasibility audits, confidential IECSC verification, or GLP laboratory study coordination, visit the regulatory practice desks at [Regulix](https://regulix.net):

- [MEE Order No. 40 New Chemical Substance Registration](https://regulix.net/new-chemical-registration)
- [NMPA Cosmetic Filing & New Ingredient Registration](https://regulix.net/cosmetic-filing)
- [MARA / ICAMA China Pesticide Registration](https://regulix.net/pesticide-registration)

---

## Maintainer & Attribution

Maintained by the Regulatory Affairs & Toxicology Practice at **Regulix** (**Shenzhen Zhuangwei Technology Co., Ltd.** — Shenzhen HQ · Shanghai & Beijing Technical Coordination Desks).

- **Official Global Portal (EN)**: https://regulix.net
- **Official China Portal (ZH)**: https://regulix.cn
- **Technical Inquiries**: info@regulix.net

*Disclaimer: This repository provides structured technical summaries of publicly promulgated PRC regulations as of December 2026 for compliance planning purposes and does not constitute formal legal determinations by MEE, NMPA, or MARA.*
