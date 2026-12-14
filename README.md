# AuNP_Corona_Human_Serum
Human Serum Protein Corona and Gold Nanoparticle–Cell Interactions: Computational Analysis
Overview
This repository contains Jupyter notebooks developed to investigate how protein coronas formed from healthy human serum and serum from patients with breast cancer influence the physicochemical properties of gold nanoparticles (AuNPs) and their interactions with MCF-7 human breast cancer cells.

The analytical workflows combine image-derived morphological features, single-cell profiling, statistical analysis, machine learning, proteomics, and physicochemical characterization of gold nanoparticles (AuNPs).

The notebooks are organized into nine modules, covering data processing, feature extraction, classification, statistical analysis, and visualization.
Experimental Design
The cellular profiling workflows distinguish four treatment groups:
- Non-treated (negative control)
- AuNP (without a preformed serum corona)
- AuNP + Healthy Serum
- AuNP + Breast Cancer Serum
The original serum identifiers are retained where available to distinguish the three healthy donors and three breast cancer donors. Individual cancer serum samples represent HER2-positive, triple-negative, and hormone receptor-positive conditions; these individual samples do not constitute replicated subtype groups.

Cell Painting analyses compare treatments without a time or concentration factor. Hyperspectral experiments include 1, 4, 8, and 24 h exposure times. Immunofluorescence is marker- and experiment-specific, with time-resolved experiments where applicable. CPS/DCS and corona proteomics characterize nanoparticle preparations rather than cellular exposure times.
Computational Environment and Installation
The notebooks are designed for Python execution within a dedicated Conda environment named aunp_analysis.

Use the repository’s environment.yml file, when available, to recreate the package dependencies. Verify that the environment includes the dependencies required by each notebook.
Installation
To recreate the environment, clone this repository and execute:
conda env create -f environment.yml
conda activate aunp_analysis
Running the Notebooks
Open JupyterLab:
jupyter lab
Select the aunp_analysis Python environment as the notebook kernel.

Note: Some dependencies may require platform-specific adjustments.
Repository Structure
01 — Single-Cell SQLite Retrieval
Notebook: 01_single_cell_sqlite_retrieval_human_serum.ipynb

Retrieves and organizes single-cell measurements from SQLite databases generated during microscopy image analysis.

Main objectives:
- Import cell-level measurements from SQLite databases.
- Retrieve measurements associated with different cellular compartments.
- Organize morphological, intensity, texture, and other image-derived features.
- Prepare structured datasets for downstream analyses.
02 — Well Aggregation, Annotation, and Normalization
Notebook: 02_well_aggregation_annotation_normalization_human_serum.ipynb

Processes single-cell measurements to generate annotated and normalized datasets suitable for statistical analysis and phenotypic profiling.

Main objectives:
- Aggregate single-cell measurements at the well level.
- Associate measurements with experimental metadata.
- Organize samples according to treatments and experimental conditions.
- Normalize features within each plate using negative-control-based MAD normalization.
- Select morphological features and retain treatment, plate, and available serum identifiers.
- Export AuNP_human_serum_MCF7_normalized_negcon_feature_select.csv for downstream analysis.
03 — Human Serum Morphological Profiling
Notebook: 03_human_serum_morphological_profiling_treatment_only.ipynb

Applies multivariate statistical methods and unsupervised machine learning to investigate phenotypic differences between experimental groups.

Main objectives:
- Explore high-dimensional cellular profiling data using principal component analysis (PCA).
- Evaluate morphological profile retrieval using mean average precision (mAP).
- Apply Linear Discriminant Analysis (LDA) to evaluate group separation.
- Use K-means clustering to identify patterns within the dataset.
- Visualize phenotypic relationships between experimental conditions.
- Evaluate clustering using elbow and silhouette scores and rank features by absolute LDA coefficients.
04 — Morphological Feature Statistics
Notebook: 04_morphological_feature_statistics_human_serum_extended.ipynb

Performs statistical comparisons of morphological and image-derived cellular features across experimental conditions.

Main objectives:
- Analyze quantitative morphological measurements.
- Compare feature distributions between treatments.
- Identify features associated with cellular phenotypic changes.
- Generate statistical summaries and publication-oriented visualizations.
- Perform exploratory ANOVA/Tukey comparisons and category-level Welch test summaries.
- Calculate plate-balanced morphological perturbation scores and morphological fingerprints.
- Generate differential-feature volcano plots with Benjamini–Hochberg FDR correction.
- Assess profile similarity, donor-specific responses, shared and differential corona alterations, and hierarchical clustering.
The extended workflow distinguishes donor-level comparisons from exploratory well-level analyses and uses differences in normalized feature values rather than log fold changes.
05 — Reusable Immunofluorescence Quantification
Notebook: 05_immunofluorescence_quantification_human_serum.ipynb

Provides a reusable workflow for quantitative analysis of immunofluorescence microscopy measurements.

Main objectives:
- Organize fluorescence intensity measurements.
- Quantify marker-associated cellular responses.
- Compare experimental groups.
- Generate graphical and statistical summaries of immunofluorescence data.
- Aggregate measurements by well and cellular compartment, normalize against the negative control using Z-scores, and export Prism-ready tables.
- Support marker-specific analyses, including Ki-67, cleaved caspase-3, NF-κB p65, γ-H2AX, EEA1, and LAMP1, subject to available measurements.
For time-resolved immunofluorescence experiments, process each exposure time separately; this notebook does not implement a dedicated kinetic comparison.
06 — CPS Protein Corona Thickness Estimation
Notebook: 06_cps_protein_corona_thickness_human_serum.ipynb

Investigates protein corona thickness using centrifugal particle sedimentation (CPS), also known as differential centrifugal sedimentation (DCS), measurements.

Protein adsorption can alter both the physical diameter and effective density of nanoparticles, influencing their sedimentation behavior.

Main objectives:
- Analyze CPS-derived apparent particle diameters for bare AuNPs and both human serum coronas.
- Configure experimental TEM and CPS/DCS measurements for the human study before running the model.
- Apply a core–shell model to investigate nanoparticle–protein complexes.
- Estimate physical particle diameter and corona thickness under defined density assumptions.
- Examine how changes in effective density influence sedimentation-based measurements.
- Report candidate thickness solutions rather than assuming a unique physical solution.
Important consideration: Corona thickness estimates depend on the assumptions used for particle geometry, core size, shell density, medium density, and instrument settings. CPS-derived diameters should not be interpreted directly as physical corona thickness.
07 — AuNP Protein Corona Proteomics
Notebook: 07_aunp_protein_corona_proteomics_human_serum.ipynb

Supports the analysis of protein composition associated with gold nanoparticles following exposure to biological fluids.

Main objectives:
- Organize protein identification and abundance datasets.
- Compare protein corona compositions across experimental conditions.
- Investigate differences in protein enrichment and relative abundance.
- Support biological interpretation of nanoparticle protein corona composition.
- Consolidate technical injections and corona preparations at the donor level for differential abundance testing.
- Apply Welch’s t-test and Benjamini–Hochberg FDR correction; retain configurable fold-change and significance thresholds.
- Generate PCA, heatmaps, volcano plots, tornado plots, relative-abundance plots, and detection-overlap summaries.
- Examine candidate proteins associated with stealth and cellular recognition, including CLU, APOA1, APOA2, APOA4, ALB, and C1QC.
Protein abundance alone does not establish a mechanism of cellular uptake or stealth.
08 — Gold Pixel Reference Spectral Library
Notebook: 08_gold_pixel_reference_spectral_library_human_serum.ipynb

Processes reference hyperspectral spectra to characterize spectral signatures associated with gold nanoparticles.

Main objectives:
- Import reference spectral library data.
- Identify peak wavelengths from individual reference spectra.
- Organize spectral identifiers and corresponding peak wavelengths.
- Generate a reference table for subsequent hyperspectral image analysis.
- Support single-library and treatment-specific library inputs, peak intensity extraction, and descriptive spectral distributions.
Key output:

reference_library_peak_wavelengths.csv

This reference table provides the spectral information used in Notebook 09.
09 — AuNP Hyperspectral Distribution
Notebook: 09_aunp_spectral_distribution_human_serum.ipynb

Analyzes hyperspectral image classification reports to investigate the distribution of gold nanoparticle-associated spectral signatures across experimental conditions.

The workflow combines classified pixel counts with peak wavelengths obtained from the reference spectral library.

Main objectives:
- Read CytoViva classification reports, including text files without extensions.
- Identify treatments, letter subgroups, and image identifiers from filenames.
- Preserve treatment–subgroup combinations in the classified-pixel distributions.
- Match classified spectral regions with the corresponding reference spectra.
- Apply quality-control criteria based on the number of classified regions.
- Exclude files with inconsistent region counts relative to their group.
- Quantify the distribution of classified pixels across peak wavelengths.
- Aggregate spectral distributions by experimental condition.
- Generate graphical representations, including violin plots and wavelength distribution plots.
- Calculate weighted image-level spectral summaries and descriptive treatment-level summaries.
Key outputs include:
- image_classification_qc_all_files.csv
- image_peak_wavelength_counts_labeled.csv
- group_peak_wavelength_counts_long.csv
- peak_wavelength_counts_by_group.csv
- peak_wavelength_observations_by_group.csv
- per_image_spectral_summary.csv
- treatment_spectral_summary.csv
The analysis provides a framework for investigating changes in hyperspectral signatures associated with different nanoparticle treatments.

Exposure-time handling: The human experiment includes 1, 4, 8, and 24 h exposures. The current notebook preserves letter subgroups but does not automatically assign them to exposure times. Confirm the filename-to-time mapping and library correspondence before analysis. Treatment-only summaries pool subgroups and must not be interpreted as time-specific results. For kinetic comparisons or spectral shifts, stratify by exposure time and use the bare AuNP reference at the same time point.

Spectral shifts may reflect changes in aggregation or the local dielectric environment; they are not definitive evidence of aggregation. Classified pixels are descriptive observations, not independent biological replicates.
General Analysis Workflow
The repository contains complementary analytical modules rather than a single mandatory sequential pipeline.

Cellular image analysis:
Microscopy measurements
         |
         v
01 — Single-cell data retrieval
         |
         v
02 — Well aggregation and normalization
         |
         +----------------------------+
         |                            |
         v                            v
03 — LDA / K-means         04 — Morphological statistics
         |
         v
Phenotypic characterization

Complementary characterization:
05 — Immunofluorescence quantification

06 — CPS / protein corona thickness estimation

07 — Protein corona proteomics

Hyperspectral analysis:
Reference spectral library
         |
         v
08 — Peak wavelength extraction
         |
         v
Reference peak wavelength table
         |
         +---- CytoViva classification reports
                         |
                         v
              09 — Spectral distribution
                         |
                         v
             QC, aggregation and plots

Computational Environment
The notebooks are designed for execution in Python-based Jupyter environments.

Depending on the analytical workflow, commonly used libraries include:
- pandas — Data manipulation and organization
- numpy — Numerical computation
- matplotlib — Scientific visualization
- seaborn — Statistical visualization
- scipy — Scientific and statistical calculations
- scikit-learn — Machine learning and multivariate analysis
- statsmodels — Statistical analysis and multiple-comparison procedures
Additional workflow-specific dependencies may include pycytominer and local profile-processing utilities for CellProfiler data. Package requirements may vary between notebooks.
Data Availability and Reproducibility
Some workflows require experimental data generated using microscopy, hyperspectral imaging, CPS/DCS, or mass spectrometry.

Raw experimental datasets may not be included in this repository because of file size, storage requirements, or data-sharing restrictions.

Users should configure local input and output directories, plate maps, donor identifiers, proteomics sample annotations, experimental CPS/DCS measurements, and spectral library mappings before executing the relevant notebooks.

The adapted notebooks require validation with the actual human experimental datasets. No rat-study measurements should be substituted for missing human-study inputs.

The analyses should be interpreted according to the experimental design, including the distinction between biological replicates, technical replicates, single-cell measurements, and individual classified pixels.
Research Applications
These computational workflows support research into:
- Gold nanoparticle interactions with MCF-7 human breast cancer cells
- Comparative characterization of healthy and breast cancer human serum coronas
- Biomolecular and protein corona formation
- Nanoparticle physicochemical characterization
- High-content cellular phenotyping
- Quantitative immunofluorescence
- Proteomic characterization
- Hyperspectral microscopy
- Multivariate statistical analysis
