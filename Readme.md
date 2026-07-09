# Alzheimer's Disease Transcriptomic Analysis

## Overview

This project investigates transcriptomic changes associated with Alzheimer's disease using publicly available microarray gene expression data.

The objective is to identify disease-associated molecular signatures through differential gene expression analysis, visualization, and biological pathway enrichment.

---

## Dataset

- Platform: Microarray Gene Expression
- Samples:
  - Alzheimer's Disease: 7
  - Healthy Controls: 7
- Gene Features:
  - 13,147 genes after preprocessing

---

## Workflow

### Data Preprocessing

- Loaded microarray expression data
- Removed metadata columns
- Converted expression values to numeric
- Filtered low-expression genes
- Applied Log₂ transformation
- Standardized expression values

---

## Exploratory Data Analysis

Performed:

- Principal Component Analysis (PCA)
- Expression distribution assessment

PCA was used to explore transcriptomic variation between Alzheimer's and control samples.

---

## Differential Expression Analysis

Implemented:

- Welch's t-test
- Benjamini–Hochberg False Discovery Rate correction

Although no genes passed stringent adjusted significance thresholds due to the limited sample size, genes were ranked by statistical significance for downstream biological interpretation.

---

## Visualization

Generated:

- PCA plot
- Volcano plot
- Heatmap of top-ranked differentially expressed genes

---

## Functional Enrichment Analysis

Selected the top 300 ranked genes for enrichment analysis using **GSEApy (Enrichr)**.

Performed:

- GO Biological Process enrichment
- KEGG pathway enrichment

### Top Enriched KEGG Pathways

- Alzheimer's disease
- Huntington disease
- Prion disease

These pathways are strongly associated with neurodegenerative disorders, supporting the biological relevance of the ranked gene list.

---

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- GSEApy

---

## Key Findings

- Successfully processed and analyzed transcriptomic data from Alzheimer's disease samples.
- Applied statistical methods for differential gene expression analysis.
- Identified biologically relevant neurodegenerative pathways through enrichment analysis.
- Demonstrated an end-to-end bioinformatics workflow from preprocessing to pathway interpretation.

---

## Future Improvements

- Increase sample size using GEO datasets.
- Integrate multiple Alzheimer's cohorts.
- Apply machine learning for disease classification.
- Perform Gene Set Enrichment Analysis (GSEA).
- Validate biomarkers using external datasets.
