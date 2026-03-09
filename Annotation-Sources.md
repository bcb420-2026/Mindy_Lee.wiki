**Date**: 2026-02-21

## Objective
Identify and document a functional annotation resource for human genes that provides data.

---

**Started**: 2026-02-21
**Completed**: 2026-02-23

Annotation Resource: The Human Protein Atlas (HPA)

---

## Data Overview

The Human Protein Atlas (HPA) provides spatial and functional annotations of the human proteome. Unlike simple pathway lists, it offers high-resolution visual and quantitative data on protein expression patterns across tissues and cell types. Data sources include antibody-based immunohistochemistry, bulk RNA sequencing (GTEx), and single-cell transcriptomics.

- Tissue Specificity: Expression levels across 44+ normal human tissues.
- Subcellular Localization: Pinpointing where a protein resides (e.g., mitochondria, nucleus).
- Disease Status: Protein expression changes in various cancers and pathological states.

---

## Publication & Maintenance
- Publication: The project was launched in 2005. Its primary hallmark paper, "Tissue-based map of the human proteome," was published in the journal Science (Uhlén M, et al., 2015).

- Updates: This is a regularly updated resource. Major version releases typically occur annually (e.g., Version 25 was released in late 2025), incorporating new antibody validations and single-cell transcriptomics data. It also says on their FAQ online that they update it 1-2 times every year.

---

## Data Access & Format
- Location: Data is available at Location: https://www.proteinatlas.org/about/download

- Formats: Data is released in several standard formats:

- TSV (Tab-Separated Values): For bulk expression and metadata tables.

- XML/JSON: For structured programmatic access to individual gene entries.

- RDF: For linked-data integration.

- Identifiers: The resource is primarily organized around Ensembl Gene IDs (ENSG), but also maps to HGNC Symbols, UniProt IDs, and specific Antibody IDs.

---

## Conclusion

The Human Protein Atlas is an essential resource for validating whether a gene identified in an RNA-seq pipeline (like GSE173955) is actually expressed at the protein level in the specific tissue of interest.