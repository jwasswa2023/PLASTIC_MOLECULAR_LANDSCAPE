# Plastic Molecular Landscape

**Molecular Responses of Polymer-Associated Organic Matter to Aqueous Chlorination: From Chemical Composition to Chlorinated Transformation Products**

This repository contains the experimental LC–HRMS/MS data, processed feature tables, analysis notebooks and results supporting a study of the molecular composition and chlorination responses of plastic-associated dissolved organic compounds. The ten materials are ester-based, ether-based and hardened thermoplastic polyurethanes (TPU_Ester, TPU_Ether and TPU_Hard), PET, PCL, PA6, PS, PE (LDPE), PP and PVC.

The workflow compares hydrolysis and aqueous chlorination treatments, evaluates molecular response classification using machine learning, predicts potential toxicological hazard from experimental MS/MS spectra, annotates polymer-associated chemical constituents through spectral library searches, and investigates putative chlorinated transformation products using raw isotope and fragmentation evidence. The final workflow does not use ChloroFinder, CANOPUS chemical classes or homologous-series screening.

## Repository organization

| Path | Contents |
| --- | --- |
| [Mzml_Files/](Mzml_Files/) | 69 experimental mzML files: 60 polymer-treatment runs and nine control/blank runs. |
| [Mgf_Files/](Mgf_Files/) | Ten current polymer-specific merged MS/MS exports. |
| [Quantitative_feature_tables/](Quantitative_feature_tables/) | Ten quantitative feature tables, corresponding to the current MGF exports. |
| [Sirius/](Sirius/) | Ten final SIRIUS annotation tables, including molecular formula information. |
| [Database_match/](Database_match/) | GNPS/GNPS2 spectral library exports for seven polymers and the historical `ALL_SCAN_IDS.csv` reference. |
| [RESULTS/](RESULTS/) | Molecular analysis, library linkage, chlorine-evidence tables, audit manifests and figures. |
| [TOXICITY/](TOXICITY/) | Curated toxicity datasets, partitions, spectral representations, model checkpoint, predictions, analysis tables and figures. |
| [TRANSFER_MANIFEST_SHA256.csv](TRANSFER_MANIFEST_SHA256.csv) | SHA-256 inventory of the original transferred files. |
| [requirements.txt](requirements.txt) | Python dependencies based on the final notebooks and recorded run environments. |
| [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md) | Data provenance, external source versions, reproduction instructions and limitations. |

## Getting started

The repository uses Git LFS for large experimental and derived files. Install Git and Git LFS, authenticate with an account that has repository access, then run:

```bash
git lfs install
git clone https://github.com/jwasswa2023/PLASTIC_MOLECULAR_LANDSCAPE.git
cd PLASTIC_MOLECULAR_LANDSCAPE
git lfs pull
python -m pip install -r requirements.txt
```

Ensure there is sufficient storage and LFS download allowance (the original transferred data occupied approximately 4.20 GiB, including 3.68 GiB stored through LFS). Check that large files contain their actual data rather than LFS pointer text. Do not commit credentials.

The notebooks were developed in Google Colab and use the following project root:

```text
/content/drive/MyDrive/Colab Notebooks/PLASTIC_MOLECULAR_LANDSCAPE
```

For Colab, place a complete working copy at that path, mount Drive and install the requirements in a compatible runtime:

```python
from google.colab import drive
drive.mount("/content/drive")
```

```python
%pip install -r "/content/drive/MyDrive/Colab Notebooks/PLASTIC_MOLECULAR_LANDSCAPE/requirements.txt"
```

Restart the runtime if required. The notebooks contain path-specific checks and some historical source locations. To run elsewhere, review the root configuration and existing manifest paths in each cell (use the root options where supported). Simply cloning into a different directory does not guarantee a portable run. Preserve the original data and saved results; use a separate working copy for regeneration.

## Execution order

Run the five numbered analysis notebooks in the order below. Code identifiers are retained from the study workflow for traceability; gaps in numbering are intentional. Do not run superseded analyses just to fill those gaps.

| Manuscript section and notebook | Code sequence | Purpose |
| --- | --- | --- |
| 3.1–3.2 — [SECTION 3.1 and 3.2.ipynb](SECTION%203.1%20and%203.2.ipynb) | 00.03 → 00.03C → 00.04 → 01.01 | Verify integrated data and annotations; characterize feature occurrence, molecular properties and chlorination responses (Figures 1–2). |
| 3.3 — [Section 3.3.ipynb](Section%203.3.ipynb) | 02.01 → 02.02 → 02.03 | Build molecular representations; train nested random-forest response classifiers with grouped random and leave-one-polymer-out validation; plot Figure 3. |
| 3.4 — [Section 3.4 .ipynb](Section%203.4%20.ipynb) | 06.01 V2 → 06.02 → 06.03 → 06.04 → 06.05 → 06.06 → 06.07 → 06.08 → 06.09 → 06.09B | Recover and curate toxicity sources; match experimental spectra; construct chemical-grouped partitions and spectral features; train and evaluate LightGBM models; apply frozen models; analyze and plot predicted hazard. |
| 3.5 — [Section 3.5.ipynb](Section%203.5.ipynb) | 03.01 → 03.02 → 03.03 → 03.04 V2 → 05.02 → 05.03 → 05.05 → 05.06 → 05.07 V2 | Screen spectral library matches, link current features and historical scan evidence, evaluate controls, reproduce Figure 5, and investigate chlorinated products potentially related to identified constituents (Figure 6). |
| 3.6 — [Section 3.6.ipynb](Section%203.6.ipynb) | 04.01 → 04.02 → 05.11 → 05.14 V2 → 05.15 → 05.16 → 05.17 | Assign Tier 1A/1B evidence and integrate SIRIUS chlorine formulas; screen all induced PA6 features; rank product evidence; examine precursor–product and oligomer-related fragmentation; produce final Figure 7. |

**Execution notes**

- Code 03.03 is a supplemental control/blank diagnostic; its strict blank screen is not the selection gate for the historical scan-supported Figure 5 in Code 03.04 V2.
- Code 05.14 V2 produces ranking evidence required by the subsequent PA6 analysis; its product-only plot is intermediate, not the final Figure 7.
- Early toxicity source-recovery and curation steps require the historical source snapshots described in [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md). The deposited curated inputs and model checkpoint support downstream reproduction without recovering every original source, subject to the notebook's input and environment checks. Code 06.09B plots the saved Code 06.09 analysis.
- Keep the audit and manifest tables in `RESULTS/` and `TOXICITY/`. Rerunning a stage can change its output hashes; regenerate the affected downstream stages when needed, rather than disabling verification. Previously generated exploratory outputs remain in the repository for traceability.

## Analytical workflow

**Molecular composition and response.** Retain features with positive quantitative intensities in at least two of three treatment replicates in either treatment. Compute the response as R = mean(log2(C + epsilon)) − mean(log2(H + epsilon)), where C and H are chlorination and hydrolysis replicate intensities and epsilon is half the smallest positive intensity in the corresponding polymer's quantitative input. The response classification evaluates the 729 ordered triplicate resample pairs exactly, using depleted (R below −1), persistent (−1 to +1), and induced (R above +1) bands. The most-supported class is selected with the implemented tie ordering and detection gain/loss overrides. Consult Code 01.01 for the complete logic; resampling support is not a calibrated probability.

**Response prediction.** Compare MS1 molecular descriptors, MS/MS fragment and precursor–fragment difference representations, molecular signatures, and integrated representations. Nested evaluation uses chemical-grouped random splits and leave-one-polymer-out validation to distinguish within-cohort prediction from transfer to unseen polymers.

**Toxicological hazard prediction.** LightGBM models use a 3,047-dimensional MS/MS-derived representation: three precursor/ionization-mode features, 1,500 binned fragment-intensity features, 1,500 binned precursor–fragment mass-difference features and 44 spectral descriptors. Chemical-grouped 70:15:15 training, validation and test partitions and validation-only model/threshold selection precede locked test evaluation. Frozen retained models are applied without structure assignment or refitting to the polymer feature spectra.

**Constituent annotation and transformation products.** Library matches are screened and linked to feature and source-scan evidence, with historical and current provenance kept separate. Tier 1A/1B screening combines chlorination response, transformation relationships, chlorine evidence and MS/MS support; SIRIUS chlorine-containing formula assignments provide a complementary prioritization route. Raw MS1 isotope patterns, raw MS/MS, replicate evidence and controls are used to investigate putative chlorinated products. The expanded PA6 search also considers candidates beyond the initial tier/formula union. Formula/adduct uncertainties and control or precursor-linkage review flags are retained; spectral correspondence does not establish an exact structure or a unique transformation pathway.

## Current analysis snapshot

The saved final analysis includes 17,496 retained polymer features, of which 6,870 are chlorination-induced. Tier 1A/1B prioritization identifies 146 features, 110 of which also have SIRIUS chlorine-containing formula assignments. The union of these approaches contains 107 induced PA6 features; the expanded PA6 analysis starts from all 712 induced PA6 features.

The historical scan-supported Figure 5 recovers 33 prioritized candidate names, 29 of which have at least one strict library-QC pass. The remaining candidates retain review qualifications. Figure 6 shows eight proposed relationships (three supported under the defined screen, five with review flags); Figure 7 shows six PA6-associated relationships (one high-priority replicated raw-evidence pair, five with review flags). These categories are preserved in the underlying audits even where panels have uniform styling.

The current toxicity workflow retains **two regression models and 265 biological-activity classification models**. Predictions are available for **17,495 of 17,496** retained polymer features. With equal polymer weighting, the fraction of features predicted active is higher after chlorination for **220 of 265 assays** (45 lower). The fish flow-through LC50 model is the primary regression endpoint; the fish static LC50 model is also retained. LC50 predictions remain on their original source scale because physical units have not been independently confirmed. These are model-based, feature-level hazard indicators, not measured toxicity, mixture toxicity or environmental risk estimates.

See the recorded [model application summary](TOXICITY/CODE_06_08_SUMMARY.json), [toxicity analysis summary](TOXICITY/CODE_06_09_SUMMARY.json) and [tier integration summary](RESULTS/CODE_04_02_RUN_SUMMARY.json) for the current numerical results.

## Final output figures

| Figure / analysis | PDF |
| --- | --- |
| Figure 1 — Molecular landscape | [View](RESULTS/FIGURE_1_MOLECULAR_LANDSCAPE.pdf) |
| Figure 2 — Molecular chlorination response | [View](RESULTS/FIGURE_2_MOLECULAR_CHLORINATION_RESPONSE.pdf) |
| Figure 3 — Machine learning of response classes | [View](RESULTS/FIGURE_3_MOLECULAR_RESPONSE_ML.pdf) |
| Section 3.4 — Predicted toxicological hazard | [View](TOXICITY/CODE_06_09_TOXICITY_FIGURE_COMPACT.pdf) |
| Figure 5 — Prioritized library-supported candidate names | [View](RESULTS/FIGURE_5_HISTORICAL_SCAN_SUPPORTED.pdf) |
| Figure 6 — Putative mono- and dichlorinated products associated with 4-(phenylamino)phenol | [View](RESULTS/FIGURE_6_FINAL_MONO_DICHLORINATED_PRODUCTS_V2.pdf) |
| Figure 7 — Putative PA6-associated precursor–product relationships | [View](RESULTS/CODE_05_17_FIGURE7_PA6_SPECTRAL_EVIDENCE.pdf) |

## Reproducibility and data access

See [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md) for the deposited data, external sources and limitations. The original transfer was verified by a complete remote re-download and per-file SHA-256 comparison; notebook cleanup subsequently changed the five notebook files. That transfer validation is distinct from a complete fresh end-to-end execution of the analysis. No such fresh end-to-end execution is asserted here.

