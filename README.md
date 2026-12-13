# Muscle Multi-omics Analysis – GENE-SWitCH Project

## 1. Project Overview

This repository documents the multi-omics analysis of porcine skeletal muscle development conducted within the GENE-SWitCH project.

The main objective is to investigate the molecular mechanisms underlying muscle development by integrating transcriptomic, microRNA and chromatin accessibility data across three developmental stages.

## 2. Dataset Description

The muscle dataset includes 12 biological samples:

- 3 developmental stages:
  - Early organogenesis
  - Late organogenesis
  - Newborn
- 4 biological replicates per developmental stage.

Three complementary omics datasets were investigated:

- **mRNA-seq:** gene expression profiles.
- **miRNA-seq:** microRNA expression profiles.
- **ATAC-seq:** chromatin accessibility profiles.

## 3. Analytical Workflow

### 3.1. Data preprocessing and quality control

Initial data exploration, quality assessment, normalization and sample-level analysis were performed to evaluate data structure and variability.

### 3.2. Differential expression analysis

Differential expression analyses were performed using DESeq2.

Genes and microRNAs were investigated to identify molecular changes associated with developmental stages.

### 3.3. ATAC-seq analysis

Chromatin accessibility data were analysed to identify genomic regions potentially involved in transcriptional regulation during muscle development.

ATAC-seq peaks were annotated and linked to genomic features and genes.

### 3.4. Developmental stage-specific analysis

Developmental stage-associated features were investigated using normalized expression values.

### 3.5. Multi-omics integration using DIABLO

DIABLO (Data Integration Analysis for Biomarker discovery using Latent variable approaches), implemented in the mixOmics R package, was used to integrate mRNA-seq, miRNA-seq and ATAC-seq datasets.

The objective was to identify coordinated molecular features associated with muscle developmental stages.

A block.sPLS-DA approach was used to select informative features across the different omics datasets.

### 3.6. Correlation network analysis

Pearson correlation analysis was used to explore relationships between selected molecular features and investigate potential regulatory associations.

## 4. Software and R Packages

The analyses were performed using R and RStudio.

Main R packages include:

- DESeq2
- mixOmics
- ggplot2
- dplyr
- tidyr

## 5. Repository Contents

This repository is intended to contain:

- R scripts for data preprocessing and quality control.
- Differential expression analysis scripts.
- ATAC-seq analysis scripts.
- DIABLO multi-omics integration scripts.
- Data visualization and correlation network analyses.

## 6. Data Availability

Raw sequencing data and restricted project datasets are not included in this repository.

## 7. Reproducibility

The analytical scripts are provided to document the computational workflow. Reproducing the analyses requires access to the corresponding input datasets and the appropriate R packages.

## 8. Author

Didja Léon MADIALA
