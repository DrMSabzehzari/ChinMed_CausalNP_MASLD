# Reproducibility Guide: ChinMed_CausalNP_MASLD
Metabolic dysfunction-associated steatotic liver disease (MASLD) affects ~30.05% of adults globally and progresses to fibrosis (F3–F4), yet lacks broadly effective multi-target therapies. The Chinese medicine herb pair Astragalus membranaceus and Glycyrrhiza uralensis treats liver fibrosis, but conventional pharmacology rarely links plant biosynthetic pathways and drug-likeness to debiased causal human targets. This study integrates biosynthetic pathway and physicochemical ADME profiling of plant metabolites with a S-IPTW causal network pharmacology framework, expression-matched permutation controls, and cross-cohort liver transcriptomics to overcome hub-degree bias and prioritize reproducible therapeutic targets for MASLD and liver fibrosis.

## 1. Cross-Platform Directory Routing
All scripts use `pathlib.Path` via `00_config/config.py` (`get_project_root()`):
- Environment override: set `PLANT_OMICS_DIR=/path/to/ChinMed_CausalNP_MASLD`
- Google Colab auto-detection: `/content/drive/MyDrive/ChinMed_CausalNP_MASLD`
- Local fallback: `~/ChinMed_CausalNP_MASLD`


## 2. Pipeline Execution Order
1. `03_scripts/01_acquire_geo_and_compounds.py`: Downloads NCBI GEO cohorts (`GSE135251` n=216, `GSE126848` n=57, `GSE85871`), PubChem properties (`herb_compounds_pubchem.csv`), and ChEMBL human protein bioactivity records (`herb_targets_chembl.csv`).
2. `03_scripts/02_qc_deg_masld.py`: Normalizes counts to log2-CPM and computes Welch's t-tests with Benjamini-Hochberg FDR (`Table1`, `Table1b`).
3. `03_scripts/03_causal_np_synergy_and_validation.py`: Computes stabilized IPTW causal scores (`Table2`), 1,000x expression-matched permutations, 5-fold CV & zero-shot external validation (`Table3`), and 300 DPI NPG-palette figures (`Fig1`–`Fig3`).
4. `06_notebooks/Colab_Execution.ipynb`: End-to-end Google Colab notebook wrapper.


## 3. Data Provenance
- Discovery Cohort: NCBI GEO `GSE135251` (216 human liver biopsies, F0–F4)
- External Validation Cohort: NCBI GEO `GSE126848` (57 human liver biopsies)
- Perturbation Reference: NCBI GEO `GSE85871` (102 TCM compounds in MCF7)
- Cheminformatics: PubChem (10 curated metabolites) & ChEMBL (573 raw records -> 357 human protein records -> 150 unique human targets -> 27 Ensembl-matched in `GSE135251`)
