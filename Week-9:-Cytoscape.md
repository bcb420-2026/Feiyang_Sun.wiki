# Link to `GSEA` journal
[GSEA pipeline notes](https://github.com/bcb420-2026/Feiyang_Sun/wiki/Week-8:-GSEA)

To interpret and explore the results of gene set enrichment analysis (GSEA), we used Cytoscape ([Shannon et al., 2003](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Shannon2003)), a network-based visualization platform. Within Cytoscape, the EnrichmentMap app ([Merico et al., 2010](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Merico2010)) was used to construct a network representation of the enriched pathways. Each node in the network represents a gene set, while edges indicate gene overlap between sets.

# 9.1. Creating the Enrichment Map
Parameters:

* FDR adjusted p-Value (i.e., q-Value) Cutoff: 0.1.

* Edge Cutoff: 0.375.

The EnrichmentMap network (shown in Figure 6.) consists of 412 nodes and 1078 edges, with an average of ~7 neighbors per node, indicating relatively high connectivity among gene sets. A clustering coefficient of 0.575 reflects pronounced modularity or functional clustering, while a network density of 0.097 indicates overall sparse connectivity. The network contains 114 connected components, highlighting multiple independent functional modules. Overall, this EnrichmentMap depicts a complex, moderately connected network with distinct clusters of enriched gene sets.

The majority of nodes in the EnrichmentMap are colored blue, indicating that most gene sets are down-regulated. This suggests that the observed biological processes are predominantly repressed under the experimental conditions (UPF3B-KO samples). Such a bias toward down-regulation may highlight key pathways that are suppressed and warrant further investigation.

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/up_down_pathways_UPF3BKO_raw.png" width="800">

> **Figure 6. EnrichmentMap visualization of gene set enrichment results.** The network contains 412 nodes and 1078 edges, showing moderately connected gene sets with distinct functional clusters. High clustering highlights modular organization, while multiple connected components reflect independent biological processes. Red nodes indicate up-regulated gene sets (in UPF3B-KO samples), while blue nodes indicate down-regulated gene sets. The color intensity typically reflects the magnitude or significance of the enrichment.

# 9.2. Finding clusters with Annotation

## 1. Generate an annotation set using `AutoAnnotate`
Cluster creation:

* Perform clustering via `clusterMaker2` app

* cluster algorithm: `MCL algorithm`

* edge weight column: `similarity coefficient`

* `create singleton clusters`: No

* `layout network to minimize cluster overlap`: No

Label creation:

* Generate node labels using `WordCloud` app (most frequent word in cluster and adjacent words)

* label column: `GS_DESCR`

* maximum words per label of `3` (default)

* minimum word occurrence of `1` (default)

* adjacent word bonus of `8` (default)

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week8/Figure/up_down_pathways_UPF3BKO_ann.png" width="800">

> **Figure 7. Functional clustering of enriched gene sets using AutoAnnotate in Cytoscape.** Gene sets were grouped into functional clusters using the clusterMaker2 app with the MCL clustering algorithm, based on the similarity coefficient between gene sets. Cluster labels were automatically generated using the WordCloud app from the GS_DESCR column, highlighting the most frequently occurring terms within each cluster. The resulting clusters were displayed using the AutoAnnotate grid layout to minimize overlap and improve visualization of functional modules within the enrichment network.

## 2. `AutoAnnotate` display - after layout

<img src="https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week9/Figure/pathways.png" width="800">

> **Figure 8. Functional clustering of enriched gene sets after layout.** Application of a network layout improved the spatial separation and organization of clusters, facilitating clearer visualization of functional themes and relationships among enriched gene sets.

# 9.3. Results summary and interpretations
## 1. Up-regulated pathways/genesets (for UPF3B-KO samples)
The GSEA results for UPF3B knockout samples broadly support the conclusions reported by ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)). Specifically, up-regulated pathways in the knockout samples were enriched for mitochondrial function and oxidative-reduction/respiration processes, suggesting enhanced cellular energy metabolism or compensatory mitochondrial activity. Although ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)) focused on NMD-mediated transcript regulation and neural development, mitochondrial and metabolic processes are consistent with the reported role of NMD in maintaining neuronal homeostasis and synaptic function. For example, neuronal activity and differentiation require tightly regulated energy production (@ [Karousis et al., 2016](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-karousis_nonsense-mediated_2016)), and the up-regulation of these metabolic pathways may reflect indirect effects of UPF3B loss on neuronal cell physiology.

## 2. Down-regulated pathways/genesets (for UPF3B-KO samples)
In contrast, down-regulated pathways were more numerous and enriched for cardiac, neural, and extracellular matrix (ECM) development. This pattern aligns with ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)) observations that NMD disruption selectively suppresses transcripts involved in neural differentiation and extracellular structural components. Notably, pathways such as Wnt signaling and GDNF/RET signaling – while not strictly annotated under neural development in the database – play crucial roles in neuron differentiation, axon guidance, and synapse formation, providing mechanistic support for impaired neurodevelopment in UPF3B knockout contexts. Similarly, down-regulation of ECM-related processes echoes previous reports that NMD regulates structural gene expression, potentially influencing tissue organization and vascular development.


## 3. Comparison to Thresholded Methods (ORA)
Compared to thresholded methods like ORA, GSEA provides a more comprehensive, non-binary view of pathway regulation. Whereas ORA identified a smaller subset of significant pathways (e.g., 73 up-regulated vs 388 down-regulated), GSEA highlighted thousands of gene sets with subtle but coordinated enrichment patterns. This is particularly useful for detecting mitochondrial and metabolic pathways that may not meet strict fold-change cutoffs but are consistently altered across many genes. Therefore, while the qualitative trends – stronger down-regulation in neural/ECM pathways – are consistent between ORA and GSEA, GSEA captures additional pathways that ORA may miss due to arbitrary thresholding, making the comparison informative but not straightforward.

## 4. Supporting Evidence from Literature
Multiple studies provide independent support for these findings. GDNF and RET signaling are well-known to regulate dopaminergic neuron survival, differentiation, and axon guidance ([Chamieh et al., 2008](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Chamieh2008)), supporting the down-regulation observed in our analysis. Similarly, Wnt signaling is implicated in both skeletal and neural development, including neuron proliferation and axon outgrowth ([Alrahbeni et al., 2015](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-Alrahbeni2015)). Mitochondrial and oxidative phosphorylation pathways, up-regulated in UPF3B knockout samples, are critical for neuronal energy supply and synaptic function, consistent with studies showing that mitochondrial dynamics are influenced by NMD activity ([Tan et al., 2025](https://bcb420-2026.github.io/Feiyang_Sun/A2/A2_FeiyangSun.html#ref-tan_cell_2025)). Together, these publications reinforce that our GSEA results are biologically plausible and reflect mechanisms consistent with the original Tan paper.

# Week 9 reading material

[NatureProtocol_EnrichmentMapPipeline](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week9/Reading/NatureProtocol_EnrichmentMapPipeline.pdf)

This paper provides a practical guide for performing pathway enrichment analysis and visualizing omics data using tools like g:Profiler, GSEA, Cytoscape, and EnrichmentMap. I found it particularly useful in demonstrating how integration of multiple tools can enhance both the analysis and interpretation of complex datasets. The step-by-step workflows and visualization strategies made it clear how to translate statistical results into meaningful biological insights.