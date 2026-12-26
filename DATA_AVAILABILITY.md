# Data availability and reproducibility

This document describes the data and code accompanying the study *Molecular Responses of Polymer-Associated Organic Matter to Aqueous Chlorination: From Chemical Composition to Chlorinated Transformation Products*. The repository is currently access-controlled. Public release, persistent data identifiers and reuse terms have not yet been finalized. Access to third-party data remains subject to the terms of the original providers.

## Experimental data deposited in this repository

| Dataset | Location | Description |
| --- | --- | --- |
| LC–HRMS/MS raw exports | [Mzml_Files/](Mzml_Files/) | 69 mzML files: 60 polymer-treatment files (10 materials, two treatments, three run files per treatment) and nine control files (three chlorination controls, three hydrolysis controls and three filter blanks). |
| Merged MS/MS spectra | [Mgf_Files/](Mgf_Files/) | Ten polymer-specific MGF files, containing the spectra used for feature-level analysis. |
| Quantitative feature exports | [Quantitative_feature_tables/](Quantitative_feature_tables/) | Ten polymer-specific quantitative feature CSVs. |
| SIRIUS annotations | [Sirius/](Sirius/) | Final annotation CSVs for ten polymers, including molecular formula assignments. |
| Spectral library matches | [Database_match/](Database_match/) | Seven polymer-specific library exports and historical scan reference file `ALL_SCAN_IDS.csv`. |
| Derived chemical evidence | [RESULTS/](RESULTS/) | Feature inventory, response classifications, molecular descriptors, ML outputs, library screening and linkage, control evidence, candidate prioritization, raw spectral comparisons and figure files. |
| Toxicity workflow | [TOXICITY/](TOXICITY/) | Curated datasets, partitions, spectral feature arrays, model checkpoint, selection and evaluation records, polymer-level feature predictions, analysis tables and figures. |

The run and export inventory is not a certification of experimental replicate independence. The integrated input audit checks data identity, coordinates and source linkage; it is not an independent reprocessing or validation of chromatographic peak areas. Sample preparation, acquisition and upstream feature extraction settings should be taken from the accompanying manuscript and Supporting Information. The repository analysis begins with the deposited mzML, MGF and quantitative exports.

## External data sources

The source versions below are those **recorded by the study** in [TOXICITY/CODE_06_01_SOURCE_MANIFEST.json](TOXICITY/CODE_06_01_SOURCE_MANIFEST.json). The links identify provenance, not a guarantee that every historical input can be recreated by downloading the current public files.

| Source | Recorded version / location | Use |
| --- | --- | --- |
| MS2Tox | [Repository snapshot at commit 4cc84c5bbec05afa4fc46e46ba6f52084941d868](https://github.com/kruvelab/MS2Tox/tree/4cc84c5bbec05afa4fc46e46ba6f52084941d868) | Experimental acute aquatic toxicity records; fish static and fish flow-through LC50 source tables in `ModelsData/FinalModelData/`. |
| MLinvitroTox | [Zenodo record 13323297](https://zenodo.org/records/13323297), version 0.3.5 | Historical chemical/assay membership, identifiers and resources used to define the biological activity dataset. |
| U.S. EPA invitroDB | [Version 4.1](https://doi.org/10.23645/epacomptox.6062623.v11), `varmat_invitrodb_v4_1_08APR2024.xlsx` | Experimental assay activity labels; curated from `mc_hitc` and `sc_hitc` sheets. |
| MassBank | [Recorded release 2026.11](https://doi.org/10.5281/zenodo.24082491), `MassBank-data-2026.11.zip` | Experimental reference MS/MS spectra for toxicity model development. |
| GNPS / GNPS2 | [GNPS](https://gnps.ucsd.edu/) and [GNPS2](https://gnps2.org/) | Exported reference library search results in `Database_match/`; current feature linkage and provenance are recorded separately from historical scan-supported matches. |
| SIRIUS | [SIRIUS project](https://bio.informatik.uni-jena.de/software/sirius/) | Deposited molecular formula assignments from historical and updated annotation exports. Identical software versions/settings across all historical and updated exports are not independently established. |

Exact source roles, filenames, original relative paths, SHA-256 hashes and verification labels for the toxicity source files are in the Code 06.01 manifest. The historical study location expected by early toxicity recovery code is:

```text
/content/drive/MyDrive/Colab Notebooks/NEW PLASTIC STUDY
```

Some archived source files and intermediate metadata/peak caches exist outside this repository, including `SHARED_EXPERIMENTAL_MS2_METADATA.csv` and `SHARED_EXPERIMENTAL_MS2_PEAKS.npz`. They are needed to reproduce the upstream toxicity recovery and curation stages exactly. Some source hashes were recorded during recovery rather than independently verified against an earlier historical snapshot. The historical `PYPI_RELEASE_METADATA.json` is reported missing in the source inventory. The manifest records these qualifications. Historical source access may require the study authors' archived copies. Do not substitute unverified files silently.

The [previous study-code snapshot](https://github.com/jwasswa2023/Molecular_Responses_of_Polymer_to_Chlorination/tree/7469a684f65fb3475a3b7b994faa39a589b96810) is recorded for provenance, not as the execution workflow for this repository.

## Reproducing the analyses

Follow the notebook order in [README.md](README.md), using the deposited inputs and keeping their original directory names. Large data and model artifacts require Git LFS. The [requirements file](requirements.txt) records the direct dependencies and available package versions from the study's run environments; it is not a complete transitive lockfile. The notebooks were developed for Google Colab and use absolute paths. A clean installation and full fresh end-to-end run have not been tested as part of repository documentation.

- **Molecular analysis:** Codes 00.03–02.03 use current feature/spectral/annotation exports and intermediate audit tables. All raw source-locator checks must remain enabled. Two unresolved PA6 annotation mappings are not treated as verified formula matches.
- **Library annotation:** Codes 03.01–03.04 V2 use the deposited library exports, archived control-library records and historical scan reference. Code 03.02 can also look for historical raw files in the old study location; keep its provenance checks and explicit missing-data or review states. Different historical and current feature identifiers are not interchangeable. Figure 5 provides candidate-name evidence, not proof of chromatographic blank absence or confirmed identity.
- **Transformation product analyses:** Codes 05.02–05.07 V2 and 04.01–05.17 (the retained sequence in the README) use raw audits, isotope patterns, MS/MS, control evidence and response relationships. Figure 6 includes putative mono- and dichlorinated products; Figure 7 highlights six PA6-associated precursor–product comparisons based on spectral evidence. The [Figure 6 summary](RESULTS/CODE_05_07_V2_RUN_SUMMARY.json) records three supported and five review relationships, and the [Figure 7 summary](RESULTS/CODE_05_17_RUN_SUMMARY.json) records one high-priority replicated raw-evidence pair and five raw-evidence pairs with review. Formula/adduct conflicts, competing precursors, control signals and limited spectral reproducibility are reported rather than erased. Candidate assignments and transformation pathways remain tentative.
- **Toxicity model development:** Codes 06.01–06.06 require appropriate upstream source snapshots for full reconstruction. The deposited processed spectral features and partitions, together with [CODE_06_07_MODEL_CHECKPOINT.sqlite](TOXICITY/CODE_06_07_MODEL_CHECKPOINT.sqlite), support checkpoint-based downstream execution subject to exact configuration, environment and artifact-hash validation. RDKit was unavailable during the archived Code 06.04 spectral matching run; installing it earlier may change diagnostic behavior, so verify outputs against the recorded manifests. The retained models are applied by Code 06.08; the saved predictions feed Codes 06.09 and 06.09B. Do not bypass checkpoint compatibility checks or assume new training will be identical to the archived run.

### Toxicity snapshot and interpretation

The current run retained two regression models (fish flow-through and fish static LC50) and 265 biological-activity classifiers using validation-only selection. It generated predictions for 17,495 of 17,496 retained features (one feature excluded for insufficient valid spectral peaks). The polymer-balanced treatment comparison showed increases in predicted active feature fractions for 220 assays and decreases for 45. See [Code 06.07](TOXICITY/CODE_06_07_SUMMARY.json), [Code 06.08](TOXICITY/CODE_06_08_SUMMARY.json) and [Code 06.09](TOXICITY/CODE_06_09_SUMMARY.json) summaries.

The regression outputs use the original, independently unverified source scale. Physical LC50 units, concentration ratios and percentage reductions should not be inferred without confirming the source units. The primary treatment comparison is compositional: a feature detected in both treatments receives the same prediction from its merged spectrum. Models are not independently calibrated for individual polymer spectra, nor has an applicability domain been certified for these predictions. The feature-level predictions are not experimental toxicity measurements, concentration-weighted mixture estimates or risk assessments. Reported IQRs describe feature dispersion, not model prediction uncertainty.

## File integrity and release

The original upload was verified by fully downloading the remote repository and checking the 464 original files against [TRANSFER_MANIFEST_SHA256.csv](TRANSFER_MANIFEST_SHA256.csv). Its original snapshot is [commit 07e0e47b3a3598eba1c60ee2f7166dec3f74c9ea](https://github.com/jwasswa2023/PLASTIC_MOLECULAR_LANDSCAPE/tree/07e0e47b3a3598eba1c60ee2f7166dec3f74c9ea). The five analysis notebooks were subsequently cleaned and consolidated; their original transfer hashes are intentionally different in the current version. The transfer manifest remains an inventory of that original snapshot, not an assertion that later edited notebooks have their original hashes.

Preserve archived manifests and matching upstream outputs. Rerunning analytical stages may update outputs and checksums; rerun dependent stages where necessary. Record the commit SHA, package environment, source versions and final output manifests for any future release. Before public release, review permissions for redistribution of third-party data and model artifacts, determine how to make missing historical source snapshots accessible, and confirm the experimental and model source metadata. No new license or public access authorization is implied by this document.
