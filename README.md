# scRNA-seq Clustering Analysis

Clustering and biomarker analysis of myeloid progenitor single-cell RNA-seq data for the **Statistical Learning** course (Small Project 2).

## Dataset

- **Paul et al. (2015)** — *Transcriptional heterogeneity and lineage commitment in myeloid progenitors*, *Cell*, 163(7), 1663–1677.

## Project Goals

1. Exploratory Data Analysis: compare gene distributions
2. Preprocessing: normalization, log1p, choose 10% most highly variable genes
3. Dimensionality reduction: less than 50 dimensions with PCA  
4. Clustering: Use two kinds of methods and comment on the differences  
k-Means or Gaussian Mixture Models
Community-based methods Louvain/Leiden on kNN graphs
5. Internal validation: Silhouette score and stability
6. External validation: ARI and NMI compared to labels in [Paul et. al. 2015]
7. Biomarkers: Find marker genes for each cluster
8. Visualization: UMAP, t-SNE, marker dot or matrix plots, etc. (scanpy plots)
