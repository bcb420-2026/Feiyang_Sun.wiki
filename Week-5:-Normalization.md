# 5.1. Bookdown and render the book
1. Bookdown notebook from course repo.
```{r}
git remote add external_exercise3 https://github.com/bcb420-2026/Exercise_data_normalization.git
git subtree add --prefix=in_class_exercises/normalization external_exercise3 main --squash
```
2. Change into that new directory.
3. Open the bookdown with docker. For detailed instructions running docker, see [Week 1 Docker exercise](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-1:-Course-Setup#docker-exercise).
4. To render the book just run:
```{r}
bookdown::render_book(".")
```

# 5.2. Create expression matrix
The raw count data were first cleaned by removing duplicate or non-informative entries. The hgnc_symbol column was then set as the row names to uniquely identify each gene. The cleaned data frame was subsequently converted into a numeric matrix suitable for downstream analysis, such as log2 transformation, normalization, and visualization.

```{r}
library(reshape2)

clean_counts <- counts_hugo_unique
rownames(clean_counts) <- clean_counts$hgnc_symbol
clean_counts <- clean_counts[, !(names(clean_counts) %in% c("hgnc_symbol", "Geneid"))]

# Matrix transform
counts_mat <- as.matrix(clean_counts)

# Log2 transform
log2_counts <- log2(counts_mat + 1)
```

# 5.3. Visualizing raw counts distribution
Boxplots show the distribution of expression values for each sample, allowing detection of differences in library size or potential outlier samples. Density plots provide an overview of the global distribution of gene expression, illustrating the consistency across biological replicates and the general similarity between the two experimental conditions.

## 1. Raw data visualization
```{r}
library(ggplot2)

# Long form
df_long <- melt(log2_counts)
colnames(df_long) <- c("Gene","Sample","Expression")

# Add conditions
df_long$Condition <- rep(c(rep("Ctrl", 6), rep("UPF3B_KO", 6)),
                          each = nrow(log2_counts))

# Create boxplot
ggplot(df_long, aes(x = Sample, y = Expression, fill = Condition)) +
  geom_boxplot() +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1)) +
  scale_fill_manual(values = c("skyblue", "salmon")) +
  labs(title = "Expression distribution per sample (Raw)",
       x = "Sample",
       y = "log2(Counts + 1)")
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Figures/box_raw.png" width="800">

```{r}
library(reshape2)
library(ggplot2)

# Set colors for each sample
sample_colors <- c(
  colorRampPalette(c("skyblue","blue"))(6),
  colorRampPalette(c("salmon","red"))(6)
)

names(sample_colors) <- colnames(log2_counts)

# Create density plot
ggplot(df_long, aes(x = Expression, color = Sample)) +
  geom_density(size = 0.5, alpha = 0.5) +
  theme_classic() +
  labs(title = "Density distribution per sample (Raw)",
       x = "log2(Counts + 1)",
       y = "Density") +
  scale_color_manual(values = sample_colors)
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Figures/density_raw.png" width="800">

## 2. Filtering low expressions

To focus on informative genes, lowly expressed genes were filtered using edgeR’s `filterByExpr()`, which removes genes with minimal read counts across samples ([Chen et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-edgeR)). After filtering, 19197 genes remained for analysis, while 12085 lowly expressed genes were excluded from the 12-sample dataset.

```{r}
library(edgeR)

groups <- factor(c(rep("Ctrl", 6), rep("UPF3B_KO", 6)))

# Create a DGEList object
dge <- edgeR::DGEList(counts = counts_mat,
                      group = groups)

# Filter out lowly expressed genes
keep <- filterByExpr(dge, group = groups)
counts_remove_low <- counts_mat[keep, ]
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Figures/density_FL.png" width="800">


## 3. TMM transformation
TMM (Trimmed Mean of M-values) normalization ([Robinson & Oshlack, 2010](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-robinson_scaling_2010)) is applied because the dataset consists of bulk RNA-seq data comparing control and UPF3B-KO human neural progenitor cells (NPCs). TMM is particularly suitable here as it adjusts for differences in library size and sequencing depth across samples, while assuming that the majority of genes are not differentially expressed—a reasonable assumption in this context since only a subset of mRNAs are expected to be sensitive to NMD.

```{r}
library(edgeR)

groups <- factor(c(rep("Ctrl", 6), rep("UPF3B_KO", 6)))

# Create DGEList object
dge_norm <- edgeR::DGEList(counts = counts_remove_low, group = groups)

# TMM normalization
dge_norm <- calcNormFactors(dge_norm, method = "TMM")

# normalized CPM (counts per million)
norm_cpm <- cpm(dge_norm, normalized.lib.sizes = TRUE)
norm_cpm_df <- as.data.frame(norm_cpm)
norm_cpm_df <- norm_cpm_df[order(rownames(norm_cpm_df)), ]
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Figures/box_TMM.png" width="800">

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Figures/density_TMM.png" width="800">

# Week 5 reading materials

[Geistlinger_ORA_gold_standards](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Reading/Geistlinger_ORA_gold_standards.pdf)

This paper addresses a critical gap in gene set enrichment analysis (GSEA) by proposing a more standardized and rigorous benchmarking framework. I found it particularly valuable in highlighting how differences in datasets, evaluation metrics, and assumptions can lead to inconsistent conclusions about method performance. The emphasis on reproducibility and fair comparison made me more aware of the limitations of simply choosing “popular” tools without understanding their context.

[Reimand_Nature_Annotation_decay](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week5/Reading/Reimand_Nature_Annotation_decay.pdf)

This paper highlights an often overlooked but important issue in pathway enrichment analysis—the impact of outdated gene annotations. I found it particularly insightful in demonstrating how using obsolete annotations can lead to missing or misleading biological interpretations, even when the analytical methods themselves are sound. The study emphasizes that data quality and annotation currency are just as critical as the choice of statistical tools.