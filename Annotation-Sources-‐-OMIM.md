## 1. What sort of data is it? What sort of information does it offer us?

Online Mendelian Inheritance in Man (OMIM) is a curated gene-disease annotation database focused on human Mendelian disorders and the genes associated with them. It provides detailed information about gene-phenotype relationships, including descriptions of genetic disorders, clinical features, inheritance patterns (such as autosomal dominant, autosomal recessive, or X-linked), and molecular mechanisms underlying disease. Each entry integrates supporting literature references and summarizes known pathogenic variants and biological functions relevant to disease causation. As an annotation resource, OMIM allows researchers to interpret human genes in the context of genetic disease, making it particularly useful for understanding disease mechanisms and prioritizing candidate genes in genomic studies.

## 2. When and where was it published? Was it published?

OMIM originated from the book Mendelian Inheritance in Man, first published in the 1960s by Victor A. McKusick. It later evolved into an online database and is currently maintained at Johns Hopkins University. OMIM has been described and updated in multiple peer-reviewed publications, documenting its structure, curation methods, and ongoing development. Therefore, OMIM is a formally published and well-established scientific resource with a long history in human genetics research.

## 3. Is this annotation set updated regularly or is it a static source?

OMIM is an actively maintained and regularly updated database rather than a static resource. New gene–disease relationships, variant discoveries, and revised clinical descriptions are continuously incorporated as new research becomes available. The database reflects current knowledge in human medical genetics and is frequently updated to ensure accuracy and completeness. This ongoing curation makes OMIM a dynamic and reliable annotation resource.

> As of the time I submitted my assignment, OMIM was last updated on 23 Feb 2026.

## 4. Where can I find this data?

OMIM is accessible online through its official website: https://omim.org/. The database can be freely browsed through the web interface, where users can search by gene symbol, disease name, or MIM identifier. Programmatic access is available via an API, although bulk data downloads require a license agreement. The website also provides documentation and citation information for users who wish to reference the resource in academic work.

## 5. How is the data formatted and released? Does it exist in some sort of standard file format?

OMIM data is primarily released through a structured web interface, where each gene and phenotype entry is presented in a standardized format containing textual descriptions, references, and cross-links. For programmatic access, OMIM provides data through an API that returns information in structured formats such as XML. However, unlike some annotation resources, OMIM does not provide openly downloadable flat files (such as TSV or GTF) without a license. Thus, it functions as a structured, curated database rather than a simple flat-file dataset.

## 6. What identifiers are associated with these annotations?

OMIM assigns unique identifiers known as MIM numbers to both genes and phenotypes. Each gene entry has a specific MIM Gene ID, and each disease or phenotype entry has a distinct MIM Phenotype ID. In addition, OMIM entries are cross-referenced with other standard biological identifiers, including HGNC gene symbols, Ensembl Gene ID, and Entrez Gene IDs. These identifiers allow integration of OMIM annotations with other genomic and bioinformatics databases.


## References
Amberger JS, Bocchini CA, Scott AF, Hamosh A. OMIM.org: leveraging knowledge across phenotype-gene relationships. Nucleic Acids Res. 2019 Jan 8;47(D1):D1038-D1043. doi: [10.1093/nar/gky1151](https://doi.org/10.1093/nar/gky1151). PMID: [30445645](https://pubmed.ncbi.nlm.nih.gov/30445645/).

Amberger JS, Bocchini CA, Schiettecatte FJM, Scott AF, Hamosh A. OMIM.org: Online Mendelian Inheritance in Man (OMIM®), an online catalog of human genes and genetic disorders. Nucleic Acids Res. 2015 Jan;43(Database issue):D789-98. doi: [10.1093/nar/gku1205](https://doi.org/10.1093/nar/gku1205). PMID: [25428349](https://pubmed.ncbi.nlm.nih.gov/25428349/).

McKusick VA. Mendelian Inheritance in Man. A Catalog of Human Genes and Genetic Disorders. Baltimore: Johns Hopkins University Press, 1998 (12th edition).

Online Mendelian Inheritance in Man, OMIM®. McKusick-Nathans Institute of Genetic Medicine, Johns Hopkins University (Baltimore, MD), {2026-02-24}. World Wide Web URL: https://omim.org/