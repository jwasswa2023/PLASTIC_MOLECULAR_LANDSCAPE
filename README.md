# Plastic Molecular Landscape

**Molecular Responses of Polymer-Associated Organic Matter to Aqueous Chlorination: From Chemical Composition to Chlorinated Transformation Products**

This public repository contains the experimental LC–HRMS/MS data, processed feature tables, analysis notebooks and results supporting a study of the molecular composition and chlorination responses of plastic-associated dissolved organic compounds. The ten materials are ester-based, ether-based and hardened thermoplastic polyurethanes (TPU_Ester, TPU_Ether and TPU_Hard), PET, PCL, PA6, PS, PE (LDPE), PP and PVC.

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
| [TRANSFER_MANIFEST_SHA256.csv](TRANSFER_MANIFEST_SHA256.csv) | SHA-256 inventory of the original transferred snapshot (historical). |
| [REPO_SYNC_G01_MANIFEST.json](REPO_SYNC_G01_MANIFEST.json) | Selective revised-notebook and analytical-output synchronization inventory, including source and published-content hashes. |
| [requirements.txt](requirements.txt) | Python dependencies based on the final notebooks and recorded run environments. |
| [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md) | Data provenance, external source versions, reproduction instructions and limitations. |

## Getting started

The repository is publicly accessible at https://github.com/jwasswa2023/PLASTIC_MOLECULAR_LANDSCAPE. Install Git and Git LFS to retrieve the notebooks, experimental datasets and large analytical artifacts, then run:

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

Use the following five analysis notebooks. Run the complete named code cells in the order below, not every cell indiscriminately. Blank cells and short intermediate inspection snippets are not workflow stages. Code identifiers retain their historical numbering; gaps are intentional.

| Manuscript section and notebook | Current code sequence | Purpose |
| --- | --- | --- |
| 3.1–3.2 — [SECTION 3.1 and 3.2.ipynb](SECTION%203.1%20and%203.2.ipynb) | 00.01C (optional historical comparison) → 00.03C → 00.04 → 01.02 | Verify formula linkage, characterize feature occurrence and molecular properties; compute revised conditional chlorination responses (Figures 1–2). Requires the preserved integrated input audit. |
| 3.3 — [Section 3.3.ipynb](Section%203.3.ipynb) | 02.01 → 02.02 → 02.03 | Rebuild representations, train and evaluate nested random forests using revised response classes, and plot Figure 3. |
| 3.4 — [Section 3.4 .ipynb](Section%203.4%20.ipynb) | 06.01 V2 → 06.02 → 06.03 → 06.04 → 06.05 → 06.06 → 06.07; then revised 06.08 → 06.09 | Recover and curate toxicity sources, construct chemical-grouped partitions and spectral features, train/evaluate or reuse the verified frozen models; apply to revised response classes and plot Figure 4. |
| 3.5 — [Section 3.5.ipynb](Section%203.5.ipynb) | 03.01 V2 → 03.02 V2 → 03.03 V2 → 03.04 V2 → 05.02 → 05.03 → 05.04 V2 (intermediate plot) → 05.05 → 05.06 → revised 05.07 | Library linkage, background and control checks, Figure 5, raw spectral evidence for reference-related chlorinated candidates and final Figure 6 plus supplementary plots; revised 05.07 overlays Code 01.02 responses. |
| 3.6 — [Section 3.6.ipynb](Section%203.6.ipynb) | revised 04.01 → 04.02 → 05.11 → 05.14 → 05.15 → enhanced 05.16 → 05.17 | Prioritize chlorination evidence across polymers; screen all revised induced PA6 features; audit raw precursor–candidate relationships and produce the final Figure 7. |

**Execution notes and prerequisites**

- This is a checkpoint-based reproduction workflow. Preserve the deposited integrated input audit ([Code 00.03 summary](RESULTS/CODE_00_03_09_FINAL_SUMMARY.json), [replicate mapping](RESULTS/CODE_00_03_04_REPLICATE_AUDIT.csv)) and annotation audit. Code 00.01C requires the archived `NEW PLASTIC STUDY` for an optional old/new spectral comparison and does not replace Code 00.03. The current notebook does not include the full original Code 00.03 generator.
- Code 01.02 independently recomputes responses and checks the deposited historical [Figure 2 response](RESULTS/FIGURE_2_FEATURE_LEVEL_RESPONSE.csv), [historical summary](RESULTS/FIGURE_2_RUN_SUMMARY.json), and [Code 01.01B sensitivity audit](RESULTS/CODE_01_01B_RUN_SUMMARY.json). Those baseline files are retained for provenance and downstream checks, not to be regenerated by running obsolete cells. The original generation scripts 01.01 and 01.01B are not in the current five notebooks.
- Use [FIGURE_2_ALT_FEATURE_LEVEL_RESPONSE.csv](RESULTS/FIGURE_2_ALT_FEATURE_LEVEL_RESPONSE.csv) for the revised response analysis. Do not substitute the earlier Figure 2 response file for the revised table. Code 02.02 has its own revised-label checkpoint; do not reuse legacy response-model checkpoints.
- Begin Section 3.4 at the complete 06.01 script for source recovery or at the complete revised 06.08 script when using the deposited verified frozen toxicity artifacts. The small initial cell referencing `ROOT` and `main` is not an independent initialization step. The early recovery steps require the historical inputs in [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md); unchanged 06.07 models are not retrained for the revised application. Revised 06.09 directly produces the compact Figure 4.
- Code 03.03 is a supplemental background diagnostic; the historical scan-supported Figure 5 follows Code 03.04 V2. Code 05.04 V2 is an intermediate display, not the final Figure 6. Code 05.07 retains the frozen 05.06 spectral identities and review states and uses the revised response table for annotations only.
- Revised 05.11 screens all induced PA6 features, including those outside the Tier 1/SIRIUS union. Code 05.14 exports ranking evidence; no intermediate product-only plot is required. Enhanced 05.16 and 05.17 consume the frozen revised caches and audit files rather than re-extracting raw spectra or relaxing selection rules.
- Keep upstream manifests and their matching outputs in `RESULTS/` and `TOXICITY/`. Run dependent stages together if an upstream file changes, rather than disabling hash checks. Historical and intermediate plot versions remain in the repository; use the final output links below. A fresh full execution from raw exports alone has not been demonstrated.

## Analytical workflow

**Molecular composition and response.** Retain a feature when positive intensities occur in at least two of three replicates in either treatment; exclude QC samples from response calculations. When both treatments meet that occurrence rule, calculate conditional R as the mean log2(C + epsilon) minus the mean log2(H + epsilon), using only the positive replicate intensities in each treatment (two or three). The polymer-specific epsilon remains half the lowest positive intensity in the full quantitative input. For features meeting the occurrence rule only under chlorination or only under hydrolysis, assign detection Gain (induced) or Loss (depleted), respectively; numerical R and bootstrap probabilities are not estimable, rather than padded with zeros. Exact independent n-of-n bootstrap enumeration uses 16, 108, or 729 ordered pairs depending on the positive replicate counts. Response bands are depleted (R below −1), persistent (−1 to +1), and induced (R above +1); class selection follows the implemented maximum support and tie ordering. Detection-rule confidence is a deterministic flag, not a calibrated probability. Class counts include detection gains/losses; median R uses comparable finite-R features only. Formula-level analysis assigns a categorical state by a strict majority of feature classes for each polymer/formula identity, with no majority marked unresolved. Enrichment and formula-change relationships use resolved identities; response-supported pairs have a depleted/persistent source and an induced target. See [Code 01.02 summary](RESULTS/CODE_01_02_RUN_SUMMARY.json).

**Response prediction.** Compare six molecular representations using MS1 descriptors, binned MS/MS fragments and precursor–fragment differences, interpretable signatures and integrated representations. The revised nested random-forest evaluation uses five grouped random folds and ten held-out polymers with molecule-group purging (three inner folds). No legacy trained response model or checkpoint is used. Grouped interventional permutation Shapley estimates describe model contributions, not chemical mechanisms; the reliability analysis uses pooled held-out LOPO predictions. The task is retrospective classification using observed, potentially treatment-merged spectra, not prospective prediction from hydrolysis-only spectra.

**Toxicological hazard prediction.** LightGBM models use a 3,047-dimensional MS/MS-derived representation consisting of three precursor/ionization-mode features, 1,500 binned fragment-intensity features, 1,500 binned precursor–fragment mass-difference features and 44 spectral descriptors. Chemical-grouped 70:15:15 training, validation and test partitions and validation-only model/threshold selection precede locked independent test evaluation. The frozen retained models are reused with the revised feature classes; numerical R need not be estimable for prediction. No refitting or model reselection was performed for this revision.

**Constituent annotation and transformation products.** Library matches are linked to feature and source-scan evidence while retaining historical provenance and review flags. Figure 6 compares putative chlorinated derivatives with reference spectra, rather than asserting consumption of a known precursor. A fixed unassigned m/z 91.907 window was removed from scoring arrays for the targeted 4-(phenylamino)phenol sensitivity comparison; the original spectral gate and identities are preserved. Tier 1A/1B screening and SIRIUS chlorine formulas provide complementary prioritization routes. The PA6 search starts from the full revised induced cohort; it uses mass-change hypotheses, raw MS1 isotope evidence, MS/MS comparisons, controls, and hydrolysis-reproducible depleted/persistent sources. Oligomer-compatible exact masses and adducts, replicate/precursor confidence, competing precursors and isotope apex/local-trace diagnostics are audited separately. The full theoretical nominal envelope is distinct from the measured chlorine-specific centroid; the enhanced isotope model is descriptive and does not alter screening or ranking. All structural/adduct and transformation hypotheses remain tentative.

## Current analysis snapshot

The saved revised analysis includes **17,496 retained polymer features**: **3,396 depleted, 7,559 persistent and 6,541 induced**. Conditional R is estimable for 12,248 features; 5,248 use detection Gain/Loss rules. Compared with the historical classification, 1,664 class assignments changed. The revised Figure 2 analysis includes 1,873 response-supported elemental formula pairs. See [Code 01.02](RESULTS/CODE_01_02_RUN_SUMMARY.json). The Figure 3 shared modeling cohort consists of 11,241 features with 65 outer model fits and the verified grouped/purged splits described in the [training summary](RESULTS/FIGURE_3_ALT_TRAINING_SUMMARY.json).

The revised Tier 1A/1B inventory includes 154 features (35 Tier 1A and 119 Tier 1B), of which 116 also have SIRIUS chlorine-containing formula assignments. The union contains 107 induced PA6 features, while the expanded PA6 raw screen evaluates all 759 induced features (631 eligible, 214 with isotope support). The precursor–candidate screening records 310 mass-window relationships, 44 ranked raw-supported pairs covering 30 product features. These are evidence-screening counts, not verified identities. See [Code 04.02](RESULTS/CODE_04_02_ALT_RUN_SUMMARY.json), [Code 05.11](RESULTS/CODE_05_11_ALT_RUN_SUMMARY.json) and [Code 05.15](RESULTS/CODE_05_15_ALT_RUN_SUMMARY.json).

Figure 5 retains the historical scan-supported 33 prioritized candidate names (29 with at least one strict library-QC pass). Figure 6 displays four putative chlorinated 4-(phenylamino)phenol derivatives in the main figure and four in the SI; across these eight, three meet the original defined screen and five carry review flags. The revised response overlay does not establish a depleted-to-induced pathway for the reference/candidate comparisons. Figure 7 displays six **review-qualified** PA6-associated relationships with depleted proposed precursors and detection-gain candidates. All six have mass-compatible cyclic oligomer/adduct hypotheses; four are compatible with monochlorination and two with dichlorination. Two panels share proposed precursor feature 1344. These six relationships have raw evidence with review, not high-priority confirmed identities; the enhanced audit preserves the original evidence categories and reports limitations. See [Figure 6 summary](RESULTS/CODE_05_07_ALT_GAIN_RUN_SUMMARY.json) and [Figure 7 panel audit](RESULTS/CODE_05_17_ENHANCED_FIGURE7_PANEL_AUDIT.csv).

The toxicity workflow retains **two regression models and 265 biological-activity classification models**. Predictions cover **17,495 of 17,496** retained features (one excluded for insufficient valid peaks); treatment membership remains based on reproducible occurrence. With equal polymer weighting the predicted active fraction increases after chlorination for **220 of 265 assays** (45 decrease); the mean difference is 0.88 percentage points. Revised class-level mean active-assay fractions are 26.4% (depleted), 32.9% (persistent) and 30.8% (induced). Fish flow-through LC50 is the primary regression endpoint; fish static LC50 is retained for exploratory evaluation. Regression predictions remain on the original unverified source scale. These are model-based, feature-level hazard indicators, not measured toxicity, mixture toxicity or environmental risk.

See the revised [model application summary](TOXICITY/CODE_06_08_ALT_SUMMARY.json), [toxicity analysis summary](TOXICITY/CODE_06_09_ALT_SUMMARY.json) and [enhanced Figure 7 summary](RESULTS/CODE_05_17_ENHANCED_RUN_SUMMARY.json).

## Final output figures

The following links identify the intended manuscript outputs. Earlier versions have been retained for provenance and comparison; the revised output names are intentional.

| Figure / analysis | PDF |
| --- | --- |
| Figure 1 — Molecular landscape | [View](RESULTS/FIGURE_1_MOLECULAR_LANDSCAPE.pdf) |
| Figure 2 — Revised molecular chlorination response | [View](RESULTS/FIGURE_2_ALT_MOLECULAR_CHLORINATION_RESPONSE.pdf) |
| Figure 3 — Revised machine learning of response classes | [View](RESULTS/FIGURE_3_ALT_MOLECULAR_RESPONSE_ML.pdf) |
| Figure 4 — Predicted toxicological hazard | [View](TOXICITY/CODE_06_09_ALT_TOXICITY_FIGURE_COMPACT.pdf) |
| Figure 5 — Prioritized library-supported candidate names | [View](RESULTS/FIGURE_5_HISTORICAL_SCAN_SUPPORTED.pdf) |
| Figure 6 — Putative mono- and dichlorinated derivatives of 4-(phenylamino)phenol | [View](RESULTS/FIGURE_6_ALT_GAIN_MAIN_2x2_CHLORINATED_4HDPA.pdf) |
| Figure 6 supporting comparisons | [View](RESULTS/FIGURE_S_ALT_GAIN_SUPPORTING_CHLORINATED_4HDPA.pdf) |
| Additional review spectra | [View](RESULTS/FIGURE_S_ALT_GAIN_ADDITIONAL_REVIEW_SPECTRA.pdf) |
| Figure 7 — Putative PA6 oligomer-associated precursor–candidate relationships | [View](RESULTS/CODE_05_17_ENHANCED_FIGURE7_PA6_RESCREENED_FINAL.pdf) |

### Evidence and reproducibility audits

- [Response sensitivity audit](RESULTS/CODE_01_01B_RUN_SUMMARY.json), [revised Figure 2 summary](RESULTS/CODE_01_02_RUN_SUMMARY.json), and [feature-class transitions](RESULTS/FIGURE_2_ALT_FEATURE_CLASS_TRANSITIONS.csv).
- [Revised Figure 3 representation manifest](RESULTS/FIGURE_3_ALT_REPRESENTATION_MANIFEST.json) and [training summary](RESULTS/FIGURE_3_ALT_TRAINING_SUMMARY.json).
- [Figure 6 panel audit](RESULTS/CODE_05_07_ALT_GAIN_FIGURE6_PANEL_AUDIT.csv) and [fragment audit](RESULTS/CODE_05_07_ALT_GAIN_FIGURE6_FRAGMENT_AUDIT.csv).
- [Enhanced PA6 evidence audit](RESULTS/CODE_05_16_ENHANCED_RUN_SUMMARY.json), [Figure 7 selection audit](RESULTS/CODE_05_17_ENHANCED_FIGURE7_SELECTION_AUDIT.csv), [parent mass hypotheses](RESULTS/CODE_05_17_ENHANCED_FIGURE7_PAIR_FORMULA_ISOTOPE_HYPOTHESES.csv), [isotope apex versus local trace](RESULTS/CODE_05_17_ENHANCED_FIGURE7_ISOTOPE_APEX_VS_TRACE_AUDIT.csv), [isotope across-runs summary](RESULTS/CODE_05_17_ENHANCED_FIGURE7_ISOTOPE_ACROSS_RUNS_SUMMARY.csv), [response confidence and replicate audit](RESULTS/CODE_05_17_ENHANCED_FIGURE7_RESPONSE_CONFIDENCE_AND_REPLICATE_AUDIT.csv), [adduct correspondence](RESULTS/CODE_05_17_ENHANCED_FIGURE7_ADDUCT_CHROMATOGRAPHIC_CORRESPONDENCE.csv), and [common precursor families](RESULTS/CODE_05_17_ENHANCED_FIGURE7_SHARED_PRECURSOR_FAMILIES.csv).

## Reproducibility and data access

The deposited data, notebooks and analytical artifacts are publicly accessible. See [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md) for data provenance, external sources, preserved historical prerequisites, reuse qualifications and reproducibility limitations. Some archived upstream sources and intermediate caches are not included in the public repository and are needed for exact reconstruction of certain earlier stages. For a version-specific citation, record the exact repository commit SHA. The original transfer was verified by complete remote re-download and per-file SHA-256 comparison. The subsequent selective G01 synchronization recorded five revised notebooks and 264 new analytical outputs, preserved the experimental input and frozen model-development files, and verified the staged Git blobs and LFS pointer identities; see [G01 manifest](REPO_SYNC_G01_MANIFEST.json). No full LFS re-download or fresh end-to-end scientific execution was performed during this revision. The deposited run manifests and explicit prerequisite checks are distinct from independent verification of the scientific conclusions.
