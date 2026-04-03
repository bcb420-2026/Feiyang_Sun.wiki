# 6.1. Bookdown and render the book
1. Bookdown notebook from course repo.
```{r}
git remote add external_exercise4 https://github.com/bcb420-2026/Exercise_differential_expression.git
git subtree add --prefix=in_class_exercises/differential_expression external_exercise4 main --squash
```
2. Change into that new directory.
3. Open the bookdown with docker. For detailed instructions running docker, see [Week 1 Docker exercise](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-1:-Course-Setup#docker-exercise).
4. To render the book just run:
```{r}
bookdown::render_book(".")
```

# 6.2. Multidimensional scaling
To evaluate sample similarity and variability, multidimensional scaling (MDS) ([Chen et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-edgeR)) was performed on TMM-normalized log2 CPM values. This projects high-dimensional gene expression data into two dimensions, allowing visualization of replicate clustering and separation between experimental conditions, and enabling assessment of normalization effectiveness and data quality for downstream analyses.

```{r}
library(edgeR)
library(ggplot2)
library(ggrepel)

groups <- factor(c(rep("Ctrl", 6), rep("UPF3B_KO", 6)))

mds <- plotMDS(log2_norm_cpm, plot=FALSE)

mds_df <- data.frame(
  Sample = colnames(log2_norm_cpm),
  MDS1 = mds$x,
  MDS2 = mds$y,
  Condition = groups
)
```

Figure 7 illustrates that samples segregate mainly by treatment, with Ctrl and UPF3B_KO replicates forming tight clusters. This suggests that the knockout condition is the dominant source of expression variation, and thus will serve as the primary factor in the design matrix for differential expression analysis.

```{r}
# ggplot2 visualization
ggplot(mds_df, aes(x = MDS1, y = MDS2, color = Condition)) +
  geom_point(size = 4) +
  geom_text_repel(aes(label=Sample), 
                  size=2,
                  segment.size = 0) +
  scale_color_manual(values=c("Ctrl"="blue", "UPF3B_KO"="red")) +
  theme_classic() +
  labs(title="MDS plot of TMM-normalized RNA-seq samples",
       x="MDS Dimension 1",
       y="MDS Dimension 2")
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week6/Figure/MDS.png" width="800">

# 6.3. Biological coefficient of variation plot
Differential expression analysis was performed using the edgeR package ([Chen et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-edgeR)). edgeR was selected because it models RNA-seq count data using a negative binomial framework and incorporates TMM normalization to account for library size and compositional differences between samples. Given the moderate number of biological replicates per group (Ctrl vs UPF3B_KO), edgeR’s dispersion estimation and quasi-likelihood framework provide robust control of false positives while maintaining statistical power.

```{r}
library(edgeR)

# Create design matrix
group <- factor(dge_norm$samples$group)
design <- model.matrix(~ group)

dge_norm <- estimateDisp(dge_norm, design)

# Plotting BCV
edgeR::plotBCV(dge_norm, main = "Biological Coefficient of Variation")
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week6/Figure/BCV.png" width="800">

# 6.4. Calculating p-values & multiple hypothesis testing
Differential expression analysis was performed using the quasi-likelihood F-test in edgeR. P-values were calculated for each gene to assess the significance of expression differences between Ctrl and UPF3B_KO samples.

To account for multiple hypothesis testing across thousands of genes, the p-values were adjusted using the Benjamini-Hochberg (BH) method ([Benjamini & Hochberg, 1995](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-benjamini1995)), which controls the false discovery rate (FDR) while maintaining statistical power. Genes with FDR < 0.05 were considered significantly differentially expressed, resulting in X genes. An additional filter of |log2 fold change| > 1 was applied to identify high-confidence changes, yielding Y genes. These thresholds were chosen to balance statistical significance and biological relevance.

```{r}
library(dplyr)

fit <- glmQLFit(dge_norm, design)
qlf <- glmQLFTest(fit, coef = 2)

qlf_table <- topTags(qlf, n = Inf)$table

# Pass FDR
FDR <- sum(qlf_table$FDR < 0.05)
# Pass FDR + fold change
FDR_FC <- sum(qlf_table$FDR < 0.05 & abs(qlf_table$logFC) > 1)
```

```{r}
## Number of genes passing FDR < 0.05: 9429 
## Number of genes passing FDR < 0.05 and |log2FC| > 1: 1209
```

# 6.5. Volcano plot

```{r}
# Plot
ggplot(volcano_df, aes(x = logFC, y = -log10(FDR))) +
  geom_point(aes(color = direction), alpha = 0.7, size = 1.5) +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed", color = "steelblue") +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "steelblue") +
  geom_text_repel(aes(label = label),
                  na.rm = TRUE,
                  box.padding = 0.3,
                  point.padding = 0.2,
                  max.overlaps = 10) + 
  scale_color_manual(values = c("Up" = "red", "Down" = "blue", "Not sig" = "grey70")) +
  theme_minimal(base_size = 14) +
  labs(
    title = "Volcano Plot: Ctrl vs UPF3B_KO",
    x = "log2 Fold Change",
    y = "-log10(FDR)",
    color = "Expression"
  )
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week6/Figure/volcano_plot.png" width="800">

```{r}
## Up-regulated genes: 482 
## Down-regulated genes: 727 
## Not significant genes: 17988
```

# 6.6. Top hits - Heatmap

```{r}
# Heatmap plotting
Heatmap(
  hm_z,
  name = "log2 CPM (z-score)",
  col = color_function,
  top_annotation = annot,
  show_row_names = TRUE,
  show_column_names = TRUE,
  cluster_rows = TRUE,
  cluster_columns = TRUE,
  row_title = "Top 30 significant genes (edgeR: UPF3B_KO vs Ctrl)",
  column_title = "Samples"
)
```

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week6/Figure/heatmap.png" width="800">
