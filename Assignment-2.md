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

## 2.1 Importing dataset from A1

It was realized that some datasets required from Assignment 1 had not been exported or saved in a reusable file format. To address this, I revisited the original A1 R Markdown file and added a few lines of code to export the processed dataset to a separate file. This step ensured that the dataset could be consistently imported into the current analysis workflow without re-running all previous preprocessing steps, facilitating reproducibility and saving computation time.

## 2.2. ORA methods and process

> Question: Which method did you choose and why?

Our analysis workflow was adapted from the CBW Pathway Workshop framework ([Isserlin, 2024](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Isserlin2024)), with several adjustments and customizations applied to suit the specific needs of this study.

### 2.2.1. Parameters

> Question: What annotation data did you use and why? What version of the annotation are you using?

**Data source selection**: GO-BP (Biological Process); GO-CC (Cellular Component); KEGG to map genes onto classical signaling and metabolic pathways; and REAC (Reactome) to include curated human pathways relevant to mRNA decay and neurodevelopmental processes.

**Organism**: Specify the analysis for human genes.

**Correction method**: Control for multiple testing using false discovery rate (or Benjamini-Hochberg method) ([Benjamini & Hochberg, 1995](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-benjamini1995)).

**Other parameters**: <br>
`ordered_query = FALSE:` perform strict thresholded ORA without considering gene ranking. <br>
`significant = TRUE:` return only statistically significant enriched terms. <br>
`exclude_iea = TRUE:` exclude automatic electronic annotations to focus on high-confidence terms.

### 2.2.2 Visualization using Manhattan plots

[Figure 1.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#visualization-using-manhattan-plots)

## 2.3 Extract results

### 2.3.1. Filtering results according to thresholds

> Question: How many genesets were returned with what thresholds?

Gene sets with fewer than 5 or more than 500 genes were excluded, and only terms with an intersection size of at least 2 genes with the query list were retained. After applying these criteria, 73 significantly enriched pathways were identified for the up-regulated gene set and 388 for the down-regulated gene set.

### 2.3.2 Top 10 up-regulated pathways & Top 10 down-regulated pathways

[Table 1. & Table 2.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#top-10-up-regulated-pathways)

## 2.4. Interpretation of results

### 2.4.1. Summary of ORA Results

ORA was performed separately for up-regulated and down-regulated genes in UPF3B knockout vs. control, identifying 73 significantly enriched pathways among up-regulated genes and 388 among down-regulated genes, indicating a stronger overall effect on gene repression.

Down-regulated pathways were mainly related to extracellular matrix (ECM) and vascular processes, including extracellular matrix organization, collagen-containing ECM, and blood vessel development.

Additionally, several neural development pathways (e.g., neuron projection and dopaminergic neuron differentiation) were suppressed, while up-regulated pathways were enriched for neurotransmitter receptor complexes and synaptic signaling, suggesting selective transcript accumulation following UPF3B knockout.

[Table 3. & Table 4.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#summary-of-ora-results)

### 2.4.2. Neural Pathway Dysregulation

Focusing on neuro-developmental processes, down-regulated gene sets were enriched for neuron projection terminus, neuronal cell body, dopaminergic neuron differentiation, and regulation of neuro-genesis, reflecting suppression of neural development and differentiation pathways ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015)).

### 2.4.3 Integration with Published Evidence

> Question: Do the over-representation results support conclusions or mechanism discussed in the original paper?
Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results.

UPF3B mutations have been associated with neuro-developmental disorders ([Jolly et al., 2013](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Jolly2013)), cognitive impairments ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015)), and synaptic dysfunction, supporting the observed down-regulation of neuronal differentiation pathways in our analysis.

ECM and vascular-related transcript regulation has also been reported in contexts where NMD influences structural gene expression ([Chamieh et al., 2008](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Chamieh2008)), further supporting the broader biological relevance of our ORA results.

# 3. Non-thresholded gene set enrichment analysis (GSEA)

> Question: What method did you use? What genesets did you use? Make sure to specify versions and cite your methods.

Our analysis workflow was adapted from the CBW Pathway Workshop framework ([Isserlin, 2024](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Isserlin2024)), with several adjustments and customizations applied to suit the specific needs of this study. The process was performed using the GSEA desktop software.

## 3.1 Fetching .gmt file

For the non-thresholded gene set enrichment analysis (GSEA), we selected the newest released .gmt file Human_GO_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt” from BaderLab Gene Sets ([Lab, 2026](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-BaderLab_GeneSets)).

## 3.2 Generating .rnk file

We generated a .rnk file containing all genes from the differential expression analysis in Assignment 1. Each gene was assigned a ranking score calculated as the sign of the log2 fold-change multiplied by the negative log10 of the p value corrected using FDR:

$$rank=sign(logFC)×−log10(FDR adjusted pValue)$$

## 3.3. GSEA process

### 3.3.1 Parameters
`GSEA desktop version:` v4.4.0

`Geneset database:` Human_GO_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt

`Number of permutations:` 2000

`Ranked DEGs:` pre_GSEA_rank.rnk

`Collapse/Remap to gene symbols:` No_Collapse

`Max size:` 500

`Min size:` 15

[Figure 2.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#gsea-process)

### 3.3.2. Results

[Figure 3. & Figure 4. & Figure 5.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#results)

## 3.4 Interpretation of results

> Question: Summarize your enrichment results. How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?

### 3.4.1 Comparison to Thresholded Analysis (ORA)

ORA (threshold-based) focuses only on genes passing specific significance cutoffs, whereas GSEA evaluates the entire ranked gene list, allowing even modest but coordinated changes to contribute to pathway enrichment.

### 3.4.2 Qualitative similarities

Both analyses point to strong down-regulation of extracellular matrix (ECM) and neural differentiation pathways, and up-regulation of synaptic signaling and neurotransmitter receptor complexes in UPF3B knockout samples.

### 3.4.3. Qualitative Differences and Interpretation Challenges


# 4. Visualize gene set enrichment analysis in Cytoscape

> Question: Create an enrichment map - how many nodes and how many edges in the resulting map? What thresholds were used to create this map? Make sure to record all thresholds. Include a screenshot of your network prior to manual layout.

## 4.1 Creating the Enrichment Map

The network contains 412 nodes and 1078 edges, showing moderately connected gene sets with distinct functional clusters. [Figure 6.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#creating-the-enrichment-map)

## 4.2 Finding clusters with Annotation

### 4.2.1 Generate an annotation set using AutoAnnotate

**Cluster creation:**

Perform clustering via `clusterMaker2 app` <br>
cluster algorithm: `MCL algorithm` <br>
edge weight column: `similarity coefficient` <br>
create singleton clusters: `No` <br>
layout network to minimize cluster overlap: `No` <br>

**Label creation:**

Generate node labels using `WordCloud app` (most frequent word in cluster and adjacent words) <br>
label column: `GS_DESCR` <br>
maximum words per label of `3 (default)` <br>
minimum word occurrence of `1 (default)` <br>
adjacent word bonus of `8 (default)`

[Figure 7.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#generate-an-annotation-set-using-autoannotate)

### 4.2.2 AutoAnnotate display - after layout

[Figure 8. & Figure 9.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#autoannotate-display---after-layout)

## 4.3 Results summary and interpretations

[See details in html.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#results-summary-and-interpretations)

## 4.4 Supporting Evidence from Literature

[See details in html.](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#supporting-evidence-from-literature)