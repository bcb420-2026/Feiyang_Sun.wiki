# Link to assignment

[RNotebook](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/A2/A2_FeiyangSun.Rmd)

[HTML file](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html)

# 1. Introduction and Review of A1

[Graphical abstract](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/A2/figure/article.png)

## 1.1. Dataset info

The dataset used in this analysis is GEO accession: GSE263406, a publicly available RNA sequencing dataset generated from Homo sapiens cells and released on May 21, 2025. This study ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)) investigates the role of nonsense-mediated RNA decay (NMD), a conserved RNA quality-control pathway that regulates the stability and turnover of messenger RNAs.

Specifically, bulk RNA-seq was performed on neural progenitor cells (NPCs) differentiated from human embryonic stem cells (hESCs). The experimental design compares two groups: a control (Ctrl) group and a UPF3B knockout (**UPF3B-KO**) group.

## 1.2. Dataset processing

After id mapping and simple filtering, **19,197** genes were left for downstream analysis.

Normalization was performed using the TMM (Trimmed Mean of M-values) method ([Robinson & Oshlack, 2010](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-robinson_scaling_2010)) to adjust for differences in library size and sequencing depth, assuming most genes are not differentially expressed.

## 1.3. Differential Expression Analysis

Using an FDR cutoff of `0.05` and applying an additional threshold of `|log2FC| > 1` yielded **1209** high-confidence genes. UPF3B knockout led to more down-regulated genes (n = 727) than up-regulated (n = 482), suggesting a primarily positive regulatory role in NPCs and highlighting its cell type-specific effects.

# 2. Over-representation analysis (ORA)

# 3. Non-thresholded gene set enrichment analysis (GSEA)

# 4. Visualize gene set enrichment analysis in Cytoscape