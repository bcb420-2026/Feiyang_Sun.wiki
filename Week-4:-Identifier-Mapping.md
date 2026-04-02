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