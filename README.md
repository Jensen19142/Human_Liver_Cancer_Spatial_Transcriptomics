# Spatial Transcriptomics of Human Liver Cancer

### A Personal Bioinformatics Project

## Overview

This personal project explores the intersection of computer science, molecular biology, and biomedical data analysis through spatial transcriptomics.

Motivated by my personal interest in computational biology, I analyzed publicly available human liver cancer data generated using the 10x Genomics Xenium In Situ platform.

The project investigates how selected gene-expression patterns vary across tissue regions and how these molecular measurements relate to histological architecture.

## Research Objectives

- Reconstruct and examine a spatial gene-expression matrix.
- Perform quality control on gene-expression and cell-morphology measurements.
- Visualize the spatial distributions of biologically relevant marker genes.
- Quantify regional variation in marker-positive cell prevalence.
- Integrate spatial gene-expression measurements with H&E histology.

## Dataset

**Source:** [10x Genomics — Human Liver Xenium Dataset](https://www.10xgenomics.com/datasets/human-liver-data-xenium-human-multi-tissue-and-cancer-panel-1-standard)

The dataset contains:

- 162,628 segmented cells
- 474 biological gene targets
- Spatial cell coordinates and morphology measurements
- A corresponding H&E histological image

The original data files are not included due to their size.

## Methods and Technologies

**Programming:** Python, Jupyter Notebook

**Libraries:** NumPy, pandas, SciPy, Matplotlib, Zarr, tifffile

**Analytical methods:**

- Sparse gene-expression matrix reconstruction
- Gene-level quality control
- Spatial gene-expression visualization
- Spatial binning and marker-positive prevalence analysis
- Bin-size sensitivity analysis
- Histological image registration and ROI analysis

## Key Findings

**Spatial expression heterogeneity:** KRT7-positive cells exhibited relatively sparse and localized expression, whereas ACTA2-positive cells showed substantial regional variation.

**Sensitivity analysis:** Broad spatial prevalence patterns remained visually consistent across bin sizes of 150 µm, 250 µm, and 400 µm.

**Histological integration:** An exploratory tissue region showed higher ACTA2 and PECAM1 detection prevalence than the remaining tissue section. These patterns were compatible with possible contractile and endothelial-associated tissue organization.

The findings are descriptive and do not establish definitive cell identities or causal biological mechanisms.

## Limitations

This analysis uses a single tissue specimen and a targeted gene-expression panel. The spatial analyses are exploratory, and local uncertainty remains in the alignment between molecular measurements and histological imagery.

## Reproducibility

The Jupyter Notebook contains the analysis code, explanations, saved outputs, and figures.

Re-execution requires downloading the original public dataset from 10x Genomics and installing the Python dependencies.

## Learning Outcomes

Through this project, I gained practical experience in handling large biological datasets, working with sparse matrices, performing scientific quality control, visualizing spatial data, and integrating molecular measurements with histological images.

The analysis was developed with AI-assisted programming and methodological guidance, with results interpreted and checked against the available data.
