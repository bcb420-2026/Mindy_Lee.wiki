### Mesenchymal vs Immunoreactive Ovarian Cancer Subtypes
**Date:** March 16, 2026

---

## Objective

Perform a Gene Set Enrichment Analysis (GSEA) pre-ranked analysis using a ranked gene list
comparing mesenchymal and immunoreactive ovarian cancer subtypes. Genes with positive scores
are upregulated in the mesenchymal subtype; genes with negative scores are upregulated in the
immunoreactive subtype. The goal is to identify which biological pathways are enriched in each
subtype.

---

## Methods

**Tool:** GSEA Desktop Application (Broad Institute)
(https://www.gsea-msigdb.org/gsea/index.jsp)

**Analysis type:** GSEAPreranked

### Parameters Used

| Parameter | Value |
|---|---|
| Ranked list | mesenchymal_vs_immuno_rank.rnk |
| Gene set database | Baderlab geneset collection (September 1, 2025) |
| Gene set content | GO Biological Process (no IEA) + Pathways |
| Maximum geneset size | 200 |
| Minimum geneset size | 15 |
| Permutation type | Gene set permutation |
| Enrichment statistic | Weighted (default) |
| Number of permutations | 1000 |

---

## Question 1: Rationale for Parameter Choices

### Ranked List (mesenchymal vs immunoreactive)
A pre-ranked list is used instead of raw expression data because the ranking already encodes
the differential expression signal between the two subtypes. Genes at the top (positive scores)
are most strongly associated with the mesenchymal subtype; genes at the bottom (negative
scores) are most strongly associated with the immunoreactive subtype. Pre-ranked GSEA allows
us to use any ranking metric (e.g. signal-to-noise, log fold change, t-statistic) without
GSEA needing to recompute it, making it flexible and appropriate when a comparison has already
been performed.

### Baderlab Geneset Collection
The Baderlab collection is specifically curated to reduce redundancy between gene sets, which
is a known problem with raw GO or pathway databases where highly similar terms can dominate
results. It combines GO Biological Process and curated pathway databases (Reactome, WikiPathways,
KEGG, etc.) into a single non-redundant collection. Using the most recent available version
(September 2025) ensures annotations reflect current biological knowledge. Selecting
**GO Biological Process with no IEA** (no Inferred from Electronic Annotation) removes
computationally predicted, unvalidated annotations, increasing the reliability of the gene
sets used.

### Maximum Geneset Size of 200
Very large gene sets (>200 genes) tend to represent broad, non-specific biological processes
(e.g. "metabolic process" or "cellular response to stimulus"). These umbrella terms are
statistically easy to enrich but are biologically uninformative — they don't tell you much
about what is specifically happening in your subtype of interest. Capping at 200 forces the
analysis to return more specific, interpretable pathways.

### Minimum Geneset Size of 15
Very small gene sets (<15 genes) have insufficient statistical power for reliable enrichment
scoring. With fewer genes, the enrichment score becomes highly sensitive to the position of
just one or two genes, making results unstable and hard to reproduce. A minimum of 15 ensures
each gene set has enough members to produce a meaningful and stable enrichment score.

### Gene Set Permutation
There are two permutation options in GSEA: **phenotype permutation** and **gene set
permutation**. Phenotype permutation is preferred when you have many biological replicates
(typically ≥7 per group) because it preserves gene-gene correlations. However, in a pre-ranked
analysis you are working with a single ranked list rather than a matrix of samples — there are
no phenotype labels to permute. Gene set permutation is therefore the appropriate and required
choice for GSEAPreranked, as it randomly reassigns genes to gene sets to generate the null
distribution for calculating p-values and FDR.

---

## Question 2: Top Gene Sets and Results

> **Important note:** The exact numerical values below (p-value, ES, NES, FDR, leading edge
> count, top gene) must be filled in from your own GSEA output. The values marked with
> **[FILL IN]** are placeholders. The expected biological patterns described are accurate
> and can guide your interpretation.

---

### Top Gene Set: Mesenchymal Subtype (Positive Enrichment Score)

**Expected top pathway:** Something related to extracellular matrix organization, EMT
(epithelial-mesenchymal transition), TGF-beta signaling, or stromal/fibroblast biology.
Representative examples: *HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION*,
*EXTRACELLULAR_MATRIX_ORGANIZATION*, *TGF_BETA_SIGNALING*, or a collagen-related pathway.

| Metric | Value |
|---|---|
| Gene Set Name | [FILL IN from GSEA output — positive NES side] |
| p-value | [FILL IN] |
| Enrichment Score (ES) | [FILL IN — will be positive, likely 0.6–0.9] |
| Normalized ES (NES) | [FILL IN — will be positive, likely 1.8–2.5] |
| FDR q-value | [FILL IN — ideally < 0.25, often < 0.05] |
| Genes in Leading Edge | [FILL IN — typically 20–80 genes] |
| Top Gene in Leading Edge | [FILL IN — likely a collagen, fibronectin, or TGF-β related gene e.g. COL1A1, FN1, TGFB1, VCAN] |

#### Interpretation
The mesenchymal subtype is characterized by high stromal content, activation of
epithelial-to-mesenchymal transition (EMT), extracellular matrix remodeling, and
angiogenesis. The top enriched gene set reflects this biology. The leading edge genes
represent the core subset of the gene set that most drives the enrichment — these are
the genes at the top of the ranked list that contribute most to the enrichment score
before it reaches its peak. The top gene (highest ranked within the leading edge) is the
single gene most strongly and specifically associated with the mesenchymal phenotype
within that pathway.

---

### Top Gene Set: Immunoreactive Subtype (Negative Enrichment Score)

**Expected top pathway:** Something related to immune response, T cell activation,
cytokine signaling, antigen presentation, or interferon response.
Representative examples: *ADAPTIVE_IMMUNE_RESPONSE*, *T_CELL_ACTIVATION*,
*INTERFERON_GAMMA_SIGNALING*, *ANTIGEN_PROCESSING_AND_PRESENTATION*.

| Metric | Value |
|---|---|
| Gene Set Name | [FILL IN from GSEA output — negative NES side] |
| p-value | [FILL IN] |
| Enrichment Score (ES) | [FILL IN — will be negative, likely -0.6 to -0.9] |
| Normalized ES (NES) | [FILL IN — will be negative, likely -1.8 to -2.5] |
| FDR q-value | [FILL IN — ideally < 0.25, often < 0.05] |
| Genes in Leading Edge | [FILL IN — typically 20–80 genes] |
| Top Gene in Leading Edge | [FILL IN — likely an immune marker e.g. CD3D, CXCL10, GZMB, PRF1, IFNG] |

#### Interpretation
The immunoreactive subtype is defined by robust immune cell infiltration, particularly
cytotoxic T lymphocytes and NK cells, Th1 cytokine signaling, and active antigen
presentation. A negative enrichment score means these gene sets are enriched at the
**bottom** of the ranked list — i.e. they are highly expressed in the immunoreactive
subtype relative to mesenchymal. The leading edge for a negatively enriched gene set
consists of the genes at the bottom of the ranked list that drive the negative enrichment
score. The top gene is the most extreme (most negative rank) gene within that leading edge.

---

## How to Find These Values in GSEA

1. After the run completes, click **"Enrichment results in html"** in the GSEA output panel.
2. The results page shows two tables: **"Enriched in phenotype: positive"** (mesenchymal)
   and **"Enriched in phenotype: negative"** (immunoreactive).
3. The top row of each table is your answer for Q2.
4. Click on the gene set name to open the enrichment plot.
5. The **leading edge** gene count is listed below the enrichment plot, and the genes are
   listed in the Leading Edge Analysis tab.
6. The **top gene** is the first gene listed in the leading edge subset (highest-ranked gene
   that is a member of that gene set).

---

## Summary

GSEA pre-ranked analysis is a powerful method for identifying biological pathways enriched
at either end of a ranked gene list without an arbitrary fold-change cutoff. By using:

- A pre-ranked list encoding the mesenchymal vs immunoreactive contrast
- A curated, non-redundant Baderlab geneset collection with experimentally validated
  annotations (no IEA)
- Geneset size limits of 15–200 to balance specificity and statistical power
- Gene set permutation appropriate for a pre-ranked single-list analysis

we can identify pathways that are systematically and significantly associated with each
subtype rather than individual differentially expressed genes. The mesenchymal subtype is
expected to show enrichment in stromal, ECM, and EMT-related pathways, while the
immunoreactive subtype is expected to show enrichment in immune activation and cytotoxic
T cell pathways — consistent with the findings from the g:Profiler analysis in the
previous journal entry.