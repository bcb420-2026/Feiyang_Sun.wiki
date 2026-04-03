Here, we perform over-representation analysis (ORA) ([Khatri et al., 2012](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-khatri2012ORA)) using package `gprofiler2` on the significant genes identified in A1, focusing on biologically relevant gene sets.

# 7.1. Getting started (Importing dataset from A1)

In the A1 analysis file, additional code was added to identify significant genes using an FDR cutoff of 0.05 and an additional threshold of |log2FC| > 1. These filtered genes were then exported as a CSV file to the A2/data directory, making them readily available for subsequent analyses in the code chunk below. Subsets for up-regulated and down-regulated genes are also stored here.

```{r}
library(dplyr)

# read in significant genes list exported from Assignment 1
sig_genes_A1 <- read.csv("data/sig_genes.csv", stringsAsFactors = FALSE)

# summary message
cat("All significant genes:", length(all_genes_names),
    "\nUp regulated genes:", length(up_genes_names),
    "\nDown regulated genes:", length(down_genes_names))
```
```{r}
## All significant genes: 1209 
## Up regulated genes: 482 
## Down regulated genes: 727
```

# 7.2. ORA methods and process
Our analysis workflow was adapted from the CBW Pathway Workshop framework ([Isserlin, 2024](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Isserlin2024)), with several adjustments and customizations applied to suit the specific needs of this study.

## 1. Parameters
Data source selection: For the over-representation analysis (ORA) of UPF3B-related significant genes, we selected the following databases as sources:

* **GO-BP** (Biological Process) to capture the biological processes influenced by UPF3B, including RNA metabolism and neural development; 

* **GO-CC** (Cellular Component) to identify subcellular localization patterns of the affected proteins; 

* **KEGG** to map genes onto classical signaling and metabolic pathways;

* **REAC** (Reactome) to include curated human pathways relevant to mRNA decay and neurodevelopmental processes.

```{r}
# ensure the package is installed and attached
if(!requireNamespace("gprofiler2", quietly = TRUE)) {
  install.packages("gprofiler2")
}
library(gprofiler2)

sources_lst <- c("GO:BP",    # Gene Ontology - Biological Process
                 "GO:CC",    # Gene Ontology – Cellular Component
                 "KEGG",     # Kyoto Encyclopedia of Genes and Genomes
                 "REAC"      # Reactome Pathways
                 )

upreg_lst <- list("Up-regulated Genes" = up_genes_names)
downreg_lst <- list("Down-regulated Genes" = down_genes_names)
```

Organism: Specify the analysis for `human` genes according to course requirements.

Correction method: Control for multiple testing using `false discovery rate` (or Benjamini-Hochberg method) ([Benjamini & Hochberg, 1995](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-benjamini1995)).

> Other parameters: \
ordered_query = FALSE: perform strict thresholded ORA without considering gene ranking. \
significant = TRUE: return only statistically significant enriched terms.\
exclude_iea = TRUE: exclude automatic electronic annotations to focus on high-confidence terms.

```{r}
# Thresholded ORA on up-regulated genes
upreg_ora <- gost(
  query = upreg_lst,        # focus on upregulated genes
  sources = sources_lst,    # restricted to these sources
  organism = "hsapiens",    # focus on pathways in human
  correction_method = "fdr",# False Discovery Rate (Benjamini-Hochberg Method)
  ordered_query = FALSE,    # put FALSE for strict thresholded ORA
  significant = TRUE,       # statistically significant pathways
  exclude_iea = TRUE        # focus on high-confidence annotations
  )

# Thresholded ORA on down-regulated genes
downreg_ora <- gost(
  query = downreg_lst,
  sources = sources_lst,
  organism = "hsapiens",
  correction_method = "fdr",
  ordered_query = FALSE,
  significant = TRUE,
  exclude_iea = TRUE
  )
```

## 2. Visualization using Manhattan plots
Here we visualize the functional enrichment results of up- and down-regulated genes using Manhattan plots. Each point represents a significantly enriched term from GO-BP, GO-CC, KEGG, or REAC (Reactome), with the y-axis showing -log10(FDR). The patchwork package ([Pedersen, 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-patchwork)) is used to arrange the up- and down-regulated plots stacked for easy comparison.

```{r}
if(!requireNamespace("patchwork", quietly = TRUE)) {
  install.packages("patchwork")
}
library(gprofiler2)
library(patchwork)

# Interactive plot (zoomable, hover for gene info)
p_up <- gostplot(
  upreg_ora,
  capped = TRUE,
  interactive = FALSE
)
p_down <- gostplot(
  downreg_ora,
  capped = TRUE,
  interactive = FALSE
)

p_up / p_down
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week7/Figure/manhattan.png" width="800">

# 7.3. Extract results

## 1. Filtering results according to thresholds

To improve the robustness of enrichment results, pathway terms were filtered using predefined thresholds. Gene sets with fewer than 5 or more than 500 genes were excluded, and only terms with an intersection size of at least 2 genes with the query list were retained. After applying these criteria, 73 significantly enriched pathways were identified for the up-regulated gene set and 388 for the down-regulated gene set.

```{r}
## Significant up-regulated pathways: 73 
## Significant down-regulated pathways: 388
```

## 2. Top 10 up-regulated pathways

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week7/Figure/top10_up.png" width="800">

## 3. Top 10 down-regulated pathways

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week7/Figure/top10_down.png" width="800">

# 7.4 Interprertation of results

Here in this assignment, up-regulated genes refer to those with higher expression in the UPF3B-KO (knockout) group compared with the Ctrl (control) group, while down-regulated genes have lower expression in the UPF3B-KO group.

## 1. Summary of ORA Results
ORA was conducted separately for up-regulated and down-regulated genes in the UPF3B knockout versus control samples, with terms filtered by gene set size (5-500 genes) and a minimum intersection size of 2 genes. Using these criteria, 73 pathways were found to be significantly enriched among up-regulated genes, whereas 388 pathways were significantly enriched among down-regulated genes, reflecting a broader and more pronounced effect on gene repression than activation.

Notably, the down-regulated pathways included a substantial number of extra-cellular matrix (ECM) and vascular-related processes (as shown in Table 2.), such as extra-cellular matrix organization, collagen-containing ECM, blood vessel development, and circulatory system processes.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week7/Figure/neuro_up.png" width="800">

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week7/Figure/neuro_down.png" width="800">

In addition, neural-related pathways, including neuron projection, dopaminergic neuron differentiation, and regulation of neurogenesis, were significantly down-regulated (as shown in Table 4.). Up-regulated pathways were enriched for neurotransmitter receptor complexes and synaptic signaling, suggesting selective transcript accumulation. Overall, these results indicate that UPF3B knockout affects diverse biological processes in a pathway-specific manner, with particularly strong effects on both neural and extra-cellular matrix-related functions.

## 2. Neural Pathway Dysregulation
Focusing on neuro-developmental processes, down-regulated gene sets were enriched for neuron projection terminus, neuronal cell body, dopaminergic neuron differentiation, and regulation of neuro-genesis, reflecting suppression of neural development and differentiation pathways ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015)).

Up-regulated gene sets, by contrast, were enriched for neurotransmitter receptor complexes, neuroactive ligand-receptor interactions, and post-synaptic signal transmission, suggesting that specific synaptic components may accumulate due to reduced NMD activity. This bidirectional pattern highlights that UPF3B knockout selectively impacts neural transcript stability, consistent with the notion that NMD targets are factor- and cell type-specific ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)), rather than globally suppressed.

## 3. Integration with Published Evidence
Independent studies further validate these findings. UPF3B mutations have been associated with neuro-developmental disorders ([Jolly et al., 2013](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Jolly2013)), cognitive impairments ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015)), and synaptic dysfunction, supporting the observed down-regulation of neuronal differentiation pathways in our analysis.

Additionally, NMD has been shown to regulate synaptic receptor composition and post-synaptic signaling, aligning with the up-regulated neurotransmitter receptor complexes detected in our analysis. ECM and vascular-related transcript regulation has also been reported in contexts where NMD influences structural gene expression ([Chamieh et al., 2008](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Chamieh2008)), further supporting the broader biological relevance of our ORA results. Together, these findings highlight the pathway-specific, pleiotropic effects of UPF3B knockout.
