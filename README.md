# scRNA-seq Clustering Analysis

Clustering and biomarker analysis of myeloid progenitor single-cell RNA-seq data for the **Statistical Learning** course (Small Project 2).

## Dataset

- **Paul et al. (2015)** — *Transcriptional heterogeneity and lineage commitment in myeloid progenitors*, *Cell*, 163(7), 1663–1677.
- Accessed via `scanpy.datasets.paul15()`.

## Project Goals

1. **Exploratory Data Analysis**: Compare gene expression distributions across cells and genes.
2. **Preprocessing**: Normalization, `log1p` transformation, and selection of the top 10% most highly variable genes.
3. **Dimensionality Reduction**: PCA with fewer than 50 principal components.
4. **Clustering**: Apply and compare two distinct clustering paradigms:
   - Partitioning / model-based methods (`k`-Means or Gaussian Mixture Models)
   - Community detection methods (Louvain / Leiden on kNN graphs)
5. **Internal Validation**: Silhouette score and clustering stability analysis.
6. **External Validation**: Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI) against the reference labels from Paul et al. (2015).
7. **Biomarkers**: Identify differentially expressed marker genes for each cluster.
8. **Visualization**: UMAP, t-SNE, and Scanpy marker dot/matrix plots.

## Directory Structure

```text
.
├── data/
│   └── raw/            # Cached dataset downloaded by Scanpy (git-ignored)
├── docs/
│   └── Small Project 2.pdf
├── figures/            # Exported plots and figures
├── notebooks/
│   └── analysis.ipynb  # Main analysis notebook
├── requirements.txt    # Python dependencies
└── README.md
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
