# Link to assignment
[RNotebook](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/A1/A1_FeiyangSun.Rmd)

[HTML file](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html)

# 1. Dataset selection
In this assignment, I selected the RNA-seq dataset (GEO accession: GSE263406) from a study investigating how nonsense-mediated RNA decay (NMD) is regulated in a cell type-specific manner during human neural development. Overall, the dataset consists of bulk RNA-seq data from NPCs differentiated from hESCs, comparing control and UPF3B knockout (KO) groups to identify UPF3B-dependent NMD target transcripts.

Tan, K., Sebat, J., & Wilkinson, M. F. (2025). Cell type- and factor-specific nonsense-mediated RNA decay. Nucleic Acids Res, 53(9), gkaf395.
[Paper](https://doi.org/10.1093/nar/gkaf395)

## 1.1. Why is the dataset of interest to you?
I am particularly interested in the physiological mechanisms underlying neurodevelopmental disorders. This dataset allows me to investigate the role of UPF3B, a key factor in the nonsense-mediated mRNA decay (NMD) pathway, in human neural progenitor cells. Comparing UPF3B knockout and control cells enables identification of genes affected by UPF3B loss and provides insights into cell type-specific regulation relevant to neurodevelopment.

## 1.2. What are the control and test conditions of the dataset?
The control condition consists of neural progenitor cells (NPCs) derived from human embryonic stem cells with intact UPF3B expression (Ctrl). The test condition consists of NPCs in which UPF3B has been knocked out (UPF3B_KO). Comparing these two conditions allows the assessment of how UPF3B loss affects gene expression and NMD sensitivity in NPCs.

## 1.3. How many samples in each of the conditions of your dataset?
There are six biological replicates for each condition in this dataset, with six Ctrl samples and six UPF3B_KO samples, providing sufficient replication to assess differential gene expression reliably.

# 2. Dataset assessing, cleaning and mapping
## 2.1. Downloading
The bulk mRNA-seq dataset was on the Gene Expression Omnibus (GEO) with accession GSE263406, and could be accessed through R using the `GEOquery` package. Genes with no expression across all samples are removed. [Table 1](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#downloading-data-from-geo)

## 2.2. Assessing
The full dataset (after simple filtering) contains 43884 genes and 12 samples: six control replicates (Ctrl_1-6) and six UPF3B knockout replicates (UPF3B.KO_1-6). [Table 2](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#assessing-data)

## 2.3. Visualizing library sizes across samples
See [Figure 1](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#visualizing-library-sizes-across-samples) in the html file.

## 2.4. Mapping to HUGO ids
In the GEO dataset, genes are annotated using Ensembl gene IDs, so I will map these Ensembl gene IDs to the corresponding HGNC symbols whenever such mappings exist. Package `biomaRt`  is applied in this step. 

> Of the 43,884 original genes, 31,282 were successfully mapped to HGNC symbols.
[Table 3](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#mapping-to-hugo-ids)


# 3. Normalization
## 3.1. Visualizing raw counts distribution
To assess the overall expression distribution across samples prior to normalization, log2-transformed cleaned raw counts were visualized using both boxplots ([Wickham, 2016](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-ggplot2)) and density plots. Boxplots show the distribution of expression values for each sample, allowing detection of differences in library size or potential outlier samples. Density plots provide an overview of the global distribution of gene expression, illustrating the consistency across biological replicates and the general similarity between the two experimental conditions. 
[Figure 2](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#visualizing-raw-counts-distribution)
[Figure 3](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#visualizing-raw-counts-distribution)

## 3.2. Filtering low expressions
To focus on informative genes, lowly expressed genes were filtered using `edgeR`’s *filterByExpr()*, which removes genes with minimal read counts across samples ([Chen et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-edgeR)). 

> After filtering, 19197 genes remained for analysis, while 12085 lowly expressed genes were excluded from the 12-sample dataset.
[Figure 4](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#filtering-low-expressions)

## 3.3. Perform TMM normalization

TMM (Trimmed Mean of M-values) normalization is applied because the dataset consists of bulk RNA-seq data comparing control and UPF3B-KO human neural progenitor cells (NPCs). TMM is particularly suitable here as it adjusts for differences in library size and sequencing depth across samples, while assuming that the majority of genes are not differentially expressed—a reasonable assumption in this context since only a subset of mRNAs are expected to be sensitive to NMD. [Table 4](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#tmm-normalization)

## 3.4. Comparing distribution plots before and after normalization
See [Figure 5](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#tmm-normalization)
and [Figure 6](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#tmm-normalization).


# 4. Differential expression analysis
## 4.1. Multidimensional scaling
To evaluate sample similarity and variability, multidimensional scaling (MDS) ([Chen et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-edgeR)) was performed on TMM-normalized log2 CPM values. This projects high-dimensional gene expression data into two dimensions, allowing visualization of replicate clustering and separation between experimental conditions, and enabling assessment of normalization effectiveness and data quality for downstream analyses. [Figure 7](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#multidimensional-scaling)

## 4.2. Biological coefficient of variation plot

The BCV plot showed the expected inverse relationship between dispersion and expression level, with higher variability observed among lowly expressed genes. Most genes closely followed the trended dispersion curve, and BCV values were largely within the range of 0.1-0.4. The estimated common dispersion was approximately 0.1, indicating relatively low biological variability among replicates and stable variance estimation. [Figure 8](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#biological-coefficient-of-variation-plot)

## 4.3. Calculating p-values & multiple hypothesis testing

See [Table 5](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#calculating-p-values-multiple-hypothesis-testing).

## 4.4. Volcano plot

In human neural progenitor cells (NPCs), UPF3B knockout leads to a greater number of down-regulated genes (n = 727) compared with up-regulated genes (n = 482), indicating that loss of UPF3B probably reduces target gene expression in this cell type. This pattern contrasts with observations in human embryonic stem cells (ESCs), where UPF3B disruption has been reported to produce a more balanced or even opposite effect on gene expression. These results suggest that UPF3B’s regulatory impact is highly context-dependent and may vary across developmental stages. [Figure 9](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#volcano-plot)

## 4.5. Top hits - Heatmap
Each row represents a gene (z-score scaled log2 CPM) and each column represents a sample. Red indicates higher relative expression and blue indicates lower relative expression. Genes cluster into two major groups, showing complementary expression patterns: genes up-regulated in UPF3B_KO are generally down-regulated in Ctrl, and vice versa. Samples cluster clearly by treatment condition, with all Ctrl samples grouping together and all UPF3B_KO samples grouping together. [Figure 10](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#top-hits---heatmap)