# 4.1. Bookdown and render the book
1. Bookdown notebook from course repo.
```{r}
git remote add external_exercise2 https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git subtree add --prefix=in_class_exercises/id_mapping external_exercise2 main --squash
```
2. Change into that new directory.
3. Open the bookdown with docker. For detailed instructions running docker, see [Week 1 Docker exercise](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-1:-Course-Setup#docker-exercise).
4. To render the book just run:
```{r}
bookdown::render_book(".")
```

# 4.2. Download target dataset from GEO
The bulk mRNA-seq dataset was on the Gene Expression Omnibus (GEO) with accession **GSE263406**, and could be accessed through R using the GEOquery package ([Davis & Meltzer, 2007](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-geoquery_2007)). Genes with no expression across all samples are removed.

## 1. Pulling data from GEO using `GEOquery`
```{r}
# Load relevant libraries
library("readr")
library("rmarkdown")
library("knitr")
library("GEOquery")

# Retrieve data from GEO
gseid <- "GSE263406"
if(!file.exists("GSE263406/GSE263406_rawcounts.txt.gz")) {
  getGEOSuppFiles(gseid, makeDirectory = TRUE)
}
```

## 2. Read in data using `read.table()`
```{r}
raw_counts <- read.table("GSE263406/GSE263406_rawcounts.txt.gz",
                         header = TRUE)
# dim(raw_counts) # 61551    18
```

## 3. Remove genes with no expression across all samples
```{r}
raw_counts_filtered <- raw_counts[rowSums(raw_counts[, 7:18]) != 0, ]
# dim(raw_counts_filtered) # 43884    18
```

# 4.3. Mapping ids using `biomaRt`

In the GEO dataset, genes are annotated using Ensembl gene IDs, so I will map these Ensembl gene IDs to the corresponding HGNC symbols whenever such mappings exist. Package biomaRt ([Durinck et al., 2005](https://bcb420-2026.github.io/Feiyang_Sun/A1/A1_FeiyangSun.html#ref-biomaRt)) is applied in this step. One gene was associated with two HGNC symbols; only the first mapping was retained.

## 1. Define cache file

Sets a filename `(id_conversion.rds)` to store previously retrieved gene ID mappings
```{r}
library(biomaRt)
library(dplyr)

# Save the cache file
cache_file <- "id_conversion.rds"
```

## 2. Connect to Ensembl database

Use `useMart("ensembl")`

Select human dataset `(hsapiens_gene_ensembl)`

```{r}
# Link to Ensembl
ensembl <- useMart("ensembl")
ensembl <- useDataset("hsapiens_gene_ensembl", mart = ensembl)
```

## 3. Query gene ID mapping

Use `getBM()` to retrieve:
* `ensembl_gene_id`
* corresponding `hgnc_symbol` (gene names)

```{r}
# First time mapping ENSG to HUGO
ensembl_ids <- unique(counts$Geneid)
id_mapping <- getBM(
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  filters = "ensembl_gene_id",
  values = ensembl_ids,
  mart = ensembl
  )
saveRDS(id_mapping, cache_file)  # Save the cache file
```

## 4. Merge back into the original dataset
```{r}
# Only keep unique mapping
id_mapping_unique <- id_mapping %>%
  group_by(ensembl_gene_id) %>%
  slice(1) %>%
  ungroup()

# Merge id_mapping with the original counts dataset
counts_with_hugo <- counts %>%
  left_join(id_mapping_unique, by = c("Geneid" = "ensembl_gene_id")) %>%
  dplyr::select(Geneid, hgnc_symbol, everything())
```

# Week 4 reading materials
[EdgeR_DESeq_Nature_Protocol](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week4/Reading/EdgeR_DESeq_Nature_Protocol.pdf)

This paper provides a clear and systematic introduction to count-based differential expression analysis for RNA-seq data using R and Bioconductor. I found it particularly helpful in explaining the statistical foundations behind methods like normalization and dispersion estimation, which are often treated as “black boxes” in practice. The emphasis on modeling count data with appropriate distributions (such as the negative binomial) deepened my understanding of why these methods are preferred over simpler approaches. Overall, the paper not only serves as a practical guide but also strengthens conceptual insight into RNA-seq analysis workflows, making it highly valuable for both beginners and more experienced users.

[edgeR_updateJan2024](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week4/Reading/edgeR_updateJan2024.pdf)

This paper highlights the substantial improvements introduced in edgeR 4.0, particularly its enhanced ability to handle small counts and large-scale datasets. I found it especially valuable in demonstrating how methodological refinements can directly improve robustness and flexibility in real-world RNA-seq analyses. The updated framework provides more reliable inference in low-count scenarios, which is a common challenge in practice.

[normalization_methods_Rnaseq](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week4/Reading/normalization_methods_Rnaseq.pdf)

This paper offers a thoughtful comparison of between-sample normalization methods by focusing on their underlying assumptions rather than just their performance. I found this perspective particularly insightful, as it emphasizes that no single method is universally optimal -- each approach depends on the data structure and biological context. The discussion helped me better understand when commonly used methods (like TMM or RLE) are appropriate and when they may introduce bias. Overall, the paper strengthened my awareness that careful method selection is critical for reliable downstream differential expression analysis.

[tmm_normalization](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week4/Reading/tmm_normalization.pdf)

This paper introduces the TMM (Trimmed Mean of M-values) normalization method, which I found both intuitive and practically impactful for RNA-seq analysis. It clearly explains how compositional differences between samples can bias differential expression results and proposes a robust way to correct for this. I especially appreciated how the method accounts for extreme expression values by trimming, making it more stable in real datasets. Overall, the paper deepened my understanding of normalization as a critical step and highlighted why TMM has become a standard approach in tools like edgeR.