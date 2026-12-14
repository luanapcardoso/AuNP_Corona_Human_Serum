# AuNP_Corona_Human_Serum

# Human Serum Protein Corona and Gold Nanoparticle–Cell Interactions: Computational Analysis

## Overview

This repository contains Jupyter notebooks developed to investigate how protein coronas formed from healthy human serum and serum from patients with breast cancer influence the physicochemical properties of gold nanoparticles (AuNPs) and their interactions with MCF-7 human breast cancer cells.

The analytical workflows combine image-derived morphological features, single-cell profiling, statistical analysis, machine learning, proteomics, hyperspectral imaging, and physicochemical characterization of gold nanoparticles.

The notebooks are organized into nine modules, covering data processing, feature extraction, classification, statistical analysis, and visualization.

## Experimental Design

The cellular profiling workflows distinguish four treatment groups:

- **Non-treated:** Negative control.
- **AuNP:** Gold nanoparticles without a preformed serum corona.
- **AuNP + Healthy Serum:** Gold nanoparticles coated with a protein corona derived from healthy human serum.
- **AuNP + Breast Cancer Serum:** Gold nanoparticles coated with a protein corona derived from the serum of patients with breast cancer.

The original serum identifiers are retained where available to distinguish the three healthy donors and three breast cancer donors.

Individual breast cancer serum samples represent HER2-positive, triple-negative, and hormone receptor-positive conditions. These individual samples do not constitute replicated breast cancer subtype groups.

The experimental design varies according to the analytical approach:

- **Cell Painting:** Morphological profiling and comparison between treatments.
- **Immunofluorescence:** Quantification of marker-associated cellular responses, including time-dependent measurements where applicable.
- **Hyperspectral microscopy:** Analysis of nanoparticle-associated spectral signatures following 1, 4, 8, and 24 h of exposure.
- **CPS/DCS:** Physicochemical characterization and protein corona thickness estimation.
- **Proteomics:** Comparative characterization of protein coronas derived from healthy and breast cancer serum.

## Computational Environment and Installation

The notebooks are designed for Python execution within a dedicated Conda environment named `aunp_analysis`.

The environment configuration, including package dependencies and versions, can be provided through the `environment.yml` file.

### Installation

To recreate the environment, clone this repository and execute:

```bash
conda env create -f environment.yml
conda activate aunp_analysis
```

### Running the Notebooks

Open JupyterLab:

```bash
jupyter lab
```

Select the `aunp_analysis` Python environment as the notebook kernel.

**Note:** Some dependencies may require platform-specific adjustments. Input and output paths must be configured according to the local organization of the experimental datasets.

## Repository Structure

### 01 — Single-Cell SQLite Retrieval

**Notebook:** `01_single_cell_sqlite_retrieval_human_serum.ipynb`

Retrieves and organizes single-cell measurements from SQLite databases generated during microscopy image analysis of MCF-7 cells.

**Main objectives:**

- Import cell-level measurements from CellProfiler SQLite databases.
- Retrieve measurements associated with different cellular compartments.
- Organize morphological, intensity, texture, granularity, and other image-derived features.
- Preserve cellular identifiers and experimental metadata.
- Prepare structured single-cell datasets for downstream analyses.

**Key output:**

`AuNP_human_serum_MCF7_SingleCells.csv`

### 02 — Well Aggregation, Annotation, and Normalization

**Notebook:** `02_well_aggregation_annotation_normalization_human_serum.ipynb`

Processes single-cell measurements to generate annotated and normalized datasets suitable for statistical analysis and phenotypic profiling.

**Main objectives:**

- Aggregate single-cell measurements at the well level.
- Associate measurements with experimental metadata.
- Organize samples according to treatments and experimental conditions.
- Preserve individual serum identifiers where available.
- Normalize quantitative features using negative-control-based median absolute deviation (MAD) normalization.
- Perform morphological feature selection.
- Remove redundant and unsuitable features.
- Prepare normalized morphological profiles for downstream multivariate and statistical analyses.

**Key output:**

`AuNP_human_serum_MCF7_normalized_negcon_feature_select.csv`

### 03 — Human Serum Morphological Profiling

**Notebook:** `03_human_serum_morphological_profiling_treatment_only.ipynb`

Applies multivariate statistical methods and unsupervised machine learning to investigate phenotypic differences between MCF-7 cells exposed to gold nanoparticles with different human serum protein coronas.

**Main objectives:**

- Explore high-dimensional cellular profiling data.
- Perform principal component analysis (PCA).
- Apply Linear Discriminant Analysis (LDA) to evaluate group separation.
- Use K-means clustering to identify phenotypic patterns.
- Evaluate clustering performance using the elbow method and silhouette scores.
- Assess morphological profile retrieval using mean average precision (mAP).
- Identify morphological features contributing to treatment discrimination.
- Visualize phenotypic relationships between experimental conditions.

### 04 — Morphological Feature Statistics

**Notebook:** `04_morphological_feature_statistics_human_serum_extended.ipynb`

Performs statistical comparisons of morphological and image-derived cellular features across experimental conditions.

The workflow investigates the magnitude, direction, specificity, and consistency of morphological alterations associated with different human serum protein coronas.

**Main objectives:**

- Analyze quantitative morphological measurements.
- Compare feature distributions between treatments.
- Perform exploratory ANOVA and Tukey's multiple-comparison tests.
- Investigate morphological alterations across feature categories.
- Compare responses associated with different cellular compartments.
- Evaluate fluorescence channel-specific morphological changes.
- Generate statistical summaries and publication-oriented visualizations.

**Extended morphological analyses:**

- **Morphological perturbation score:** Quantifies the magnitude and extent of morphological alterations.
- **Morphological fingerprint:** Characterizes the direction and magnitude of phenotypic changes across morphological features.
- **Differential feature analysis:** Identifies differentially altered morphological features using volcano plots and multiple-testing correction.
- **Morphological profile similarity:** Evaluates similarities and differences between treatment-associated morphological profiles.
- **Donor-specific morphological profiling:** Investigates the consistency and variability of cellular responses associated with individual serum samples.
- **Shared and specific morphological alterations:** Identifies shared and differential alterations associated with healthy and breast cancer serum coronas.
- **Hierarchical clustering:** Investigates coordinated morphological responses across experimental conditions.

The workflow distinguishes donor-level comparisons from exploratory well-level analyses to reduce the risk of pseudoreplication.

Differences between normalized morphological feature values are used instead of conventional log fold changes.

### 05 — Reusable Immunofluorescence Quantification

**Notebook:** `05_immunofluorescence_quantification_human_serum.ipynb`

Provides a reusable workflow for quantitative analysis of immunofluorescence microscopy measurements obtained from MCF-7 cells.

**Main objectives:**

- Organize fluorescence intensity measurements.
- Associate image-derived measurements with experimental metadata.
- Quantify marker-associated cellular responses.
- Aggregate fluorescence measurements at the well level.
- Normalize fluorescence measurements relative to the negative control.
- Compare experimental groups.
- Generate graphical and statistical summaries.
- Export processed datasets for downstream analysis.

**Biological markers supported by the workflow include:**

| Marker | Biological process |
|---|---|
| Ki-67 | Cellular proliferation |
| Cleaved Caspase-3 | Apoptosis-associated signaling |
| NF-κB p65 | Inflammatory signaling |
| γ-H2AX | DNA damage response |
| EEA1 | Early endosomal compartments |
| LAMP1 | Lysosomal compartments |

The workflow can be adapted to different antibody panels, fluorescence channels, cellular compartments, and experimental conditions.

For time-resolved immunofluorescence experiments, individual exposure times can be processed separately. Dedicated kinetic comparisons require additional analysis.

### 06 — CPS Protein Corona Thickness Estimation

**Notebook:** `06_cps_protein_corona_thickness_human_serum.ipynb`

Investigates protein corona thickness using centrifugal particle sedimentation (CPS), also known as differential centrifugal sedimentation (DCS), measurements.

Protein adsorption can alter both the physical diameter and effective density of nanoparticles, influencing their sedimentation behavior.

The workflow compares gold nanoparticles without a preformed serum corona and nanoparticles coated with protein coronas derived from healthy and breast cancer human serum.

**Main objectives:**

- Analyze CPS-derived apparent particle diameters.
- Incorporate experimentally determined gold nanoparticle core diameters.
- Apply a core–shell model to investigate nanoparticle–protein complexes.
- Estimate physical particle diameter and protein corona thickness under defined density assumptions.
- Estimate effective nanoparticle density.
- Examine how changes in effective density influence sedimentation-based measurements.
- Investigate candidate mathematical solutions for protein corona thickness.
- Generate graphical representations of nanoparticle core and protein corona dimensions.

**Important consideration:** Corona thickness estimates depend on the assumptions used for particle geometry, core size, shell density, medium density, and instrument settings.

CPS-derived apparent diameters should not be interpreted directly as physical particle diameters or protein corona thickness.

Experimental TEM and CPS/DCS measurements corresponding to the human serum study must be provided before executing the model.

### 07 — AuNP Protein Corona Proteomics

**Notebook:** `07_aunp_protein_corona_proteomics_human_serum.ipynb`

Supports the comparative analysis of protein coronas formed on gold nanoparticles following exposure to healthy human serum and serum from patients with breast cancer.

**Main objectives:**

- Organize protein identification and abundance datasets.
- Associate proteomic measurements with experimental metadata.
- Consolidate technical injections and corona preparations at the donor level.
- Compare protein corona compositions across experimental conditions.
- Investigate differences in protein enrichment and relative abundance.
- Identify differentially abundant proteins.
- Apply multiple-testing correction using the Benjamini–Hochberg procedure.
- Investigate shared and exclusively detected proteins.
- Support biological interpretation of nanoparticle protein corona composition.

**Visualization and statistical approaches include:**

- Principal component analysis (PCA).
- Hierarchical clustering and heatmaps.
- Volcano plots.
- Tornado plots of differentially abundant proteins.
- Relative abundance plots.
- Bubble plots.
- Protein detection overlap analysis.
- Welch's t-test and false discovery rate (FDR) correction.

**Biologically relevant protein groups:**

The workflow includes targeted analyses of proteins potentially associated with nanoparticle stealth properties, cellular recognition, and nanoparticle–cell interactions.

Proteins of interest include:

| Gene | Protein |
|---|---|
| CLU | Clusterin |
| APOA1 | Apolipoprotein A-I |
| APOA2 | Apolipoprotein A-II |
| APOA4 | Apolipoprotein A-IV |
| ALB | Albumin |
| C1QC | Complement C1q subcomponent C |

These analyses support the investigation of potential associations between protein corona composition and nanoparticle–cell interactions.

Protein abundance alone does not establish a mechanism of cellular uptake, receptor-mediated recognition, or nanoparticle stealth.

### 08 — Gold Pixel Reference Spectral Library

**Notebook:** `08_gold_pixel_reference_spectral_library_human_serum.ipynb`

Processes reference hyperspectral spectra to characterize spectral signatures associated with gold nanoparticles.

The workflow supports the characterization of reference spectral libraries associated with nanoparticles without a preformed serum corona and nanoparticles coated with different human serum protein coronas.

**Main objectives:**

- Import reference spectral library data.
- Identify peak wavelengths (λmax) from individual reference spectra.
- Extract maximum spectral intensities.
- Organize spectral identifiers and corresponding peak wavelengths.
- Identify invalid or unsuitable reference spectra.
- Visualize reference spectral signatures.
- Investigate descriptive distributions of peak wavelengths.
- Compare treatment-specific spectral libraries where available.
- Generate a reference table for subsequent hyperspectral image analysis.

**Key output:**

`reference_library_peak_wavelengths.csv`

This reference table provides the spectral information used in Notebook 09.

### 09 — AuNP Hyperspectral Distribution

**Notebook:** `09_aunp_spectral_distribution_human_serum.ipynb`

Analyzes hyperspectral image classification reports to investigate the distribution of gold nanoparticle-associated spectral signatures in MCF-7 cells exposed to nanoparticles with different human serum protein coronas.

The workflow combines classified pixel counts with peak wavelengths obtained from the reference spectral library.

The hyperspectral experimental design includes four exposure times:

- 1 h
- 4 h
- 8 h
- 24 h

The experimental treatments include:

- AuNP
- AuNP + Healthy Serum
- AuNP + Breast Cancer Serum

**Main objectives:**

- Read CytoViva classification reports, including text files without extensions.
- Identify experimental treatments, subgroups, and image identifiers from filenames.
- Match classified spectral regions with the corresponding reference spectra.
- Apply quality-control criteria based on the number of classified regions.
- Exclude files with inconsistent region counts relative to their group.
- Quantify the distribution of classified pixels across peak wavelengths.
- Aggregate spectral distributions by experimental condition.
- Preserve treatment and subgroup information.
- Generate violin plots and wavelength distribution plots.
- Calculate weighted mean and median peak wavelengths at the image level.
- Investigate spectral shifts associated with different nanoparticle treatments.

**Key outputs include:**

- `image_classification_qc_all_files.csv`
- `image_peak_wavelength_counts_labeled.csv`
- `group_peak_wavelength_counts_long.csv`
- `peak_wavelength_counts_by_group.csv`
- `peak_wavelength_observations_by_group.csv`
- `per_image_spectral_summary.csv`
- `treatment_spectral_summary.csv`

**Exposure-time considerations:**

The experimental design includes 1, 4, 8, and 24 h of exposure. The current workflow preserves subgroup identifiers extracted from filenames, but the correspondence between these identifiers and exposure times must be verified before performing time-dependent comparisons.

Treatment-level summaries that pool different exposure times should not be interpreted as time-specific results.

For time-dependent spectral shift analyses, comparisons should be performed relative to AuNPs without a preformed serum corona at the corresponding exposure time.

**Important consideration:** Spectral shifts may reflect changes in nanoparticle aggregation, interparticle interactions, or the local dielectric environment. Hyperspectral shifts alone should not be interpreted as definitive evidence of nanoparticle aggregation.

Individual classified pixels should not be considered independent biological replicates.

## General Analysis Workflow

The repository contains complementary analytical modules rather than a single mandatory sequential pipeline.

### Cellular Image Analysis

```text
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
03 — Morphological profiling    04 — Morphological statistics
         |                            |
         +----------------------------+
                      |
                      v
           Phenotypic characterization
```

### Complementary Characterization

```text
05 — Immunofluorescence quantification
         |
         v
Marker-associated cellular responses


06 — CPS / protein corona thickness estimation
         |
         v
Physicochemical characterization


07 — Protein corona proteomics
         |
         v
Protein corona composition
```

### Hyperspectral Analysis

```text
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
                         |
                         v
             Spectral characterization
```

## Computational Environment

The notebooks are designed for execution in Python-based Jupyter environments.

Depending on the analytical workflow, commonly used libraries include:

| Library | Application |
|---|---|
| `pandas` | Data manipulation and organization |
| `numpy` | Numerical computation |
| `matplotlib` | Scientific visualization |
| `seaborn` | Statistical visualization |
| `scipy` | Scientific and statistical calculations |
| `scikit-learn` | Machine learning and multivariate analysis |
| `statsmodels` | Statistical analysis and multiple-comparison procedures |
| `pycytominer` | Morphological profiling and feature processing |

Additional workflow-specific dependencies and local profile-processing utilities may be required.

Package requirements may vary between notebooks.

## Data Availability and Reproducibility

The computational workflows require experimental data generated using high-content microscopy, immunofluorescence, hyperspectral imaging, centrifugal particle sedimentation, and mass spectrometry.

Raw experimental datasets may not be included directly in this repository because of file size, storage requirements, or data-sharing restrictions.

Users should configure local input and output directories before executing the notebooks.

Depending on the analytical workflow, additional information may be required, including:

- Experimental plate maps.
- Treatment annotations.
- Individual serum donor identifiers.
- Biological and technical replicate identifiers.
- Immunofluorescence marker information.
- Experimental TEM and CPS/DCS measurements.
- Proteomics sample annotations.
- Reference spectral libraries.
- Hyperspectral image classification reports.
- Exposure-time information.

The adapted notebooks require validation using the corresponding human experimental datasets. Measurements from other experimental models should not be substituted for missing human-study inputs.

The analyses should be interpreted according to the experimental design, including the distinction between biological replicates, technical replicates, individual serum donors, single-cell measurements, and classified hyperspectral pixels.

## Research Applications

These computational workflows support research into:

- Gold nanoparticle interactions with human breast cancer cells.
- Human serum protein corona formation.
- Comparative characterization of healthy and breast cancer-associated protein coronas.
- Nanoparticle biological identity.
- Nanoparticle physicochemical characterization.
- High-content cellular phenotyping.
- Morphological profiling and cellular responses.
- Quantitative immunofluorescence.
- Proteomic characterization of nanoparticle-associated proteins.
- Hyperspectral microscopy.
- Time-dependent nanoparticle–cell interactions.
- Multivariate statistical analysis and machine learning.
- Reproducible computational workflows in nanobiotechnology.
