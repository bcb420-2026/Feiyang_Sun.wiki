# 8.1. Fetching .gmt file

For the non-thresholded gene set enrichment analysis (GSEA), we selected the newest released .gmt file Human_GO_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt” from BaderLab Gene Sets ([Lab, 2026](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-BaderLab_GeneSets)).

> Note: Firstly, I attempted to use the current release version (Mar. 02, 2026); however, errors occurred when loading the GMT file in the GSEA application due to duplicate gene set names. Therefore, an alternative gene set collection without duplicate pathway names was used for the subsequent analysis.

This file contains all Gene Ontology (GO) pathways across biological processes, molecular functions, and cellular components, represented by gene symbols. We specifically chose the version without parent–child overlap correction (noPFOCR) to retain the full hierarchical structure of GO terms, and without IEA (Inferred from Electronic Annotation) evidence to ensure high-confidence annotations. This selection balances comprehensive coverage of relevant GO pathways with reliable, experimentally supported gene annotations, enhancing the interpretability of the enrichment results.

```{r}
if(!requireNamespace("RCurl", quietly = TRUE)) {
  install.packages("RCurl")
}
library(RCurl)

# select current release - Sept.01
gmt_file_name <- "Human_GO_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt"

# URL for download
gmt_url <- paste0("http://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/", gmt_file_name)

# download GMT file if not already present
if(!file.exists(dest_gmt_file)){
  message("Downloading GMT file to: ", dest_gmt_file)
  download.file(gmt_url, destfile = dest_gmt_file, mode = "wb")
} else {
  message("GMT file already exists: ", dest_gmt_file)
}
```

# 8.2. Generating .rnk file

We generated a .rnk file containing all genes from the differential expression analysis in Assignment 1. Each gene was assigned a ranking score calculated as the sign of the log2 fold-change multiplied by the negative log10 of the p value corrected using FDR:

$$rank=sign(logFC)×−log10(FDR adjusted pValue)$$

```{r}
results_DEA <- read.csv("data/DEA_result.csv", stringsAsFactors = FALSE)

ranked_genes <- results_DEA %>%
  mutate(rank = sign(logFC) * (-log10(FDR))) %>%
  # keep only two required columns
  dplyr::select(gene_name, rank) %>%
  arrange(desc(rank))
```

Positive values indicate genes `up-regulated` in the condition of interest, whereas negative values indicate `down-regulated` genes.

This ranking strategy was chosen to capture both the direction and statistical significance of differential expression, ensuring that genes with small but highly significant changes contribute appropriately to enrichment analysis. Using this approach allows non-thresholded GSEA to leverage information from all measured genes, rather than only those passing arbitrary significance cutoffs, increasing the sensitivity and interpretability of pathway-level results.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/ranking.png" width="800">

# 8.3. GSEA process

Our analysis workflow was adapted from the CBW Pathway Workshop framework ([Isserlin, 2024](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Isserlin2024)), with several adjustments and customizations applied to suit the specific needs of this study. The process was performed using the GSEA desktop software.

## 1. Parameters

* GSEA desktop version: **v4.4.0**

* Geneset database: Human_GO_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt

* Number of permutations: **2000**

* Ranked DEGs: pre_GSEA_rank.rnk

* Collapse/Remap to gene symbols: No_Collapse

* Max size: 500

* Min size: 15

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/GSEA_parameters.png" width="800">

> **Figure 2. Screenshot of the parameter settings used for the GSEA analysis.** The interface displays key configuration options including the number of permutations, selection of the ranked gene list file, and the option to disable gene symbol remapping since the ranked list already contains gene symbols. Additional settings shown include the specification of an analysis name to label the output directory, adjustment of gene set size filters to exclude excessively large or small pathways, and selection of the output directory where GSEA saves the analysis results.

## 2. Results

In this gene set enrichment analysis (GSEA), genes were ranked such that positive values indicate up-regulation in the condition of interest (e.g., `UPF3B-KO`), while negative values indicate down-regulation. Accordingly, GSEA reports enrichment separately for the positive and negative ends of the ranked list.

The `na_pos` category represents gene sets that are significantly enriched among genes up-regulated in UPF3B-KO, reflecting pathways more active in the experimental condition. In contrast, the `na_neg` category represents gene sets enriched among genes down-regulated in UPF3B-KO (or relatively active in the Ctrl condition). 

In the current analysis, 2,488 gene sets were up-regulated in `na_pos`, with 162 reaching FDR < 25% and 157 reaching nominal p-value < 1%, whereas 5,269 gene sets were up-regulated in `na_neg`, with 1,718 reaching FDR < 25% and 835 reaching nominal p-value < 1%. These results indicate that a substantial number of pathways are either activated or repressed in UPF3B-KO, providing insights into the biological processes associated with the experimental condition.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/GSEA_res.png" width="800">

> **Figure 3. Screenshot of GSEA result overview.** The top part (na_pos) denote up-regulation in UPF3B-KO samples, while the bottom part (na_neg) denote down-regulation in UPF3B-KOsamples. A snapshot of the enrichment results provides an overview, while detailed results are available in both HTML and tab-delimited (TSV) formats. These results allow for further interpretation of the biological pathways and processes associated with the na_neg phenotype.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/up_reg.png" width="800">

> **Figure 4. Top 20 up-regulated pathways.** These up-regulated gene sets (in UPF3B-KO) are primarily associated with mitochondrial function and energy metabolism, including pathways for mitochondrial translation, respiratory chain assembly, oxidative phosphorylation, and aerobic respiration. Some pathways also involve glycolysis, fatty acid catabolism, and cellular transport, indicating coordinated up-regulation of both mitochondrial and cytosolic metabolic processes. Overall, these results suggest enhanced cellular bio-energetics and metabolic activity in the condition of interest.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/down_reg.png" width="800">

> **Figure 5. Top 20 down-regulated pathways.** The top 20 down-regulated gene sets (in UPF3B-KO) are primarily associated with extracellular matrix structure, organization, and cell adhesion, including collagen fibril organization, cadherin signaling, and integrin-mediated pathways. Several pathways also involve Wnt and SMAD signaling, which regulate cell proliferation, differentiation, and tissue morphogenesis. Overall, these results suggest that the condition of interest (UPF3B-KO) is linked to reduced extra-cellular matrix activity and altered developmental signaling.

# 8.4. Interpretation of results
## 1. Comparison to Thresholded Analysis (ORA)
ORA (threshold-based) focuses only on genes passing specific significance cutoffs, whereas GSEA evaluates the entire ranked gene list, allowing even modest but coordinated changes to contribute to pathway enrichment. As a result, GSEA identified substantially more significant gene sets than ORA, with 363 and 1,483 gene sets reaching FDR < 5% in the na_pos (up-regulated in UPF3B-KO) and na_neg (down-regulated in UPF3B-KO) directions, far exceeding the number of significant pathways detected by ORA (73 up-regulated and 388 down-regulated pathways). This illustrates that GSEA is more sensitive to subtle but coordinated transcriptional changes, whereas ORA emphasizes pathways driven by strong, threshold-passing gene expression differences.

## 2. Qualitative similarities
Despite methodological differences, GSEA and ORA highlight consistent biological themes. Both analyses point to strong down-regulation of extracellular matrix (ECM) and neural differentiation pathways, and up-regulation of synaptic signaling and neurotransmitter receptor complexes in UPF3B knockout samples. The convergence of these findings reinforces the conclusion that UPF3B selectively impacts neural transcript stability and ECM-related processes, supporting observations from previous studies ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015); [Chamieh et al., 2008](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Chamieh2008)).

## 3. Qualitative Differences and Interpretation Challenges
Direct, quantitative comparison between ORA and GSEA is not straightforward due to their different underlying principles. ORA relies on a predefined significance cutoff, potentially overlooking pathways influenced by moderate but coordinated gene expression changes.

GSEA, in contrast, uses rank-based enrichment scores, capturing cumulative effects across the gene list and revealing additional pathways with smaller individual gene effects. As a result, GSEA often reports more extensive pathway enrichment, providing a broader perspective on transcriptional changes that may be missed in threshold-based ORA. Comparisons between the two methods are therefore qualitative, focusing on convergent biological patterns rather than exact overlaps in pathway lists.

# Link to `Cytoscape` journal

[Cytoscape pipeline notes](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-9:-Cytoscape)

# Week 8 reading materials
[GSEA_original_pub](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Reading/GSEA_original_pub.pdf)

This seminal paper introduces gene set enrichment analysis (GSEA) as a knowledge-driven approach for interpreting genome-wide expression data. I found it particularly impactful in showing how considering predefined gene sets, rather than individual genes, can reveal subtle but coordinated changes in biological pathways. The method elegantly addresses the multiple-testing problem and improves interpretability, especially in complex datasets.