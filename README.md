# Colorectal Cancer Transcriptomic Biomarker Discovery

## Project Overview

This project investigates transcriptomic differences between colorectal cancer tissues and adjacent normal tissues using publicly available gene expression data from the NCBI Gene Expression Omnibus (GEO).

The objective is to identify potential diagnostic biomarker candidates and develop a machine-learning classification model using Random Forest.

## Objectives

- Retrieve and preprocess colorectal cancer transcriptomic data.
- Identify differentially expressed genes.
- Apply statistical feature selection.
- Develop a Random Forest classification model.
- Evaluate classification performance.
- Identify potential biomarker candidates based on feature importance.

## Dataset

- GEO Accession: GSE44076
- Organism: Homo sapiens
- Platform: GPL13667 – Affymetrix Human Genome U219 Array
- Tumour samples: 98
- Adjacent normal samples: 98
- Healthy samples: 50 (excluded from initial binary classification)

Source: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE44076

## Methodology

1. GEO data retrieval using GEOparse.
2. Expression matrix extraction and preprocessing.
3. Sample annotation and classification.
4. Differential expression analysis using Welch's t-test.
5. Multiple-testing correction using Benjamini-Hochberg.
6. Patient-group-aware training and testing split.
7. Feature selection using SelectKBest.
8. Random Forest classification using Scikit-learn.
9. Model evaluation using accuracy, precision, recall, F1-score and ROC-AUC.
10. Identification of candidate biomarkers using feature importance.

## Technologies

Python | Google Colab | GEOparse | Pandas | NumPy | SciPy | Scikit-learn | Matplotlib | Seaborn

## Repository Structure

- notebooks/: Complete analysis notebook.
- results/: Differential expression results, model predictions, candidate biomarkers and visualizations.

## Reproducibility

The analysis uses publicly available GEO data. The notebook contains the data retrieval and analysis workflow.

## Limitations

The model is developed using one microarray dataset. Independent external validation, additional biological interpretation and clinical evaluation are required before considering the identified genes as clinically useful diagnostic biomarkers.

## Author
Harini 

## Data Availability

NCBI GEO: GSE44076
