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
The bulk mRNA-seq dataset was on the Gene Expression Omnibus (GEO) with accession GSE263406, and could be accessed through R using the `GEOquery` package. Genes with no expression across all samples are removed.

## 2.2. Assessing
The full dataset (after simple filtering) contains 43884 genes and 12 samples: six control replicates (Ctrl_1-6) and six UPF3B knockout replicates (UPF3B.KO_1-6).

## 2.3. Visualizing library sizes across samples

## 2.4. Mapping to HUGO ids


# 3. Normalization

# 4. Differential expression analysis