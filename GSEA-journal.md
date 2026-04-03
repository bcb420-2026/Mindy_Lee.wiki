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

**Tool:** fgsea R package (Bioconductor)

**Analysis type:** GSEAPreranked

### Parameters Used

| Parameter | Value |
|---|---|
| Ranked list | MesenvsImmuno_RNASeq_ranks.rnk |
| Gene set database | Baderlab geneset collection (September 1, 2025) |
| GMT file | Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt |
| Gene set content | GO Biological Process (no IEA) + Pathways |
| Maximum geneset size | 200 |
| Minimum geneset size | 15 |
| Permutation type | Gene set permutation |
| Enrichment statistic | Weighted (default) |
| Number of permutations | 1000 |
| Total genes in rank file | 15,194 |
| Total gene sets loaded | 18,971 |
| Significant gene sets (FDR < 0.25) | 2,869 |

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

### Baderlab Geneset Collection (September 1, 2025)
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

### Top Gene Set: Mesenchymal Subtype (Positive Enrichment Score)

| Metric | Value |
|---|---|
| Gene Set Name | HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION |
| Source | MSigDB Hallmarks |
| Gene Set Size | 152 |
| Nominal p-value | 0.0011 |
| Enrichment Score (ES) | 0.863 |
| Normalized ES (NES) | 2.599 |
| FDR q-value | 0.0238 |
| Genes in Leading Edge | 85 |
| Top Gene in Leading Edge | FBN1 |

#### Leading Edge Genes
FBN1, COL16A1, SPARC, COL1A2, TIMP3, LOXL2, CALD1, COL1A1, ECM2, COL3A1, LOXL1,
THBS1, MMP2, VCAN, CDH11, FSTL1, MMP14, COL5A2, IGFBP4, ACTA2, SNAI2, THBS2, LOX,
CYR61, CTGF, ADAM12, MATN3, PMP22, HTRA1, PCOLCE, DCN, SFRP4, RGS4, INHBA, SPOCK1,
SLIT2, SLIT3, FSTL3, COL4A2, BMP1, CTHRC1, COL4A1, GPC1, GEM, EDIL3, CXCL12, NID2,
COL5A3, PRRX1, FBLN2, MXRA5, SCG2, SDC1, FAP, MFAP5, COMP, COL12A1, COL8A2, PLOD1,
CALU, DPYSL3, CRLF1, TGFBI, MGP, TPM1, FBLN5, POSTN, NTM, VEGFC, BASP1, ITGA2,
GREM1, THY1, NT5E, PCOLCE2, SGCD, RHOB, LAMA1, PTHLH, GADD45B, VCAM1, GAS1, ITGB1,
FERMT2, GLIPR1

#### Interpretation
The top enriched gene set for the mesenchymal subtype is the Epithelial-Mesenchymal
Transition (EMT) hallmark gene set, which is highly consistent with what is known about
this ovarian cancer subtype. The mesenchymal subtype is characterized by high stromal
content, activation of EMT programs, extracellular matrix remodeling, and cancer-associated
fibroblast infiltration.

The top gene **FBN1** (Fibrillin-1) encodes a large extracellular matrix glycoprotein and
is a core structural component of microfibrils. Its position at the top of the leading edge
indicates it is the gene most strongly and specifically associated with the mesenchymal
phenotype within this gene set. FBN1 is well established as a marker of mesenchymal and
stromal cell identity and is consistent with the high extracellular matrix remodeling
activity seen in the mesenchymal subtype.

The leading edge of 85 genes represents the core subset of the EMT gene set that drives
the enrichment signal — these are the genes ranked highest in the mesenchymal direction
that collectively account for the enrichment score peak. This leading edge is the most
biologically meaningful output of the analysis, as it identifies which specific EMT genes
are most active in the mesenchymal subtype.

A NES of 2.599 is a strong enrichment score, and an FDR of 0.0238 indicates this result
is highly statistically significant and unlikely to be a false positive.

---

### Top Gene Set: Immunoreactive Subtype (Negative Enrichment Score)

| Metric | Value |
|---|---|
| Gene Set Name | HALLMARK_INTERFERON_ALPHA_RESPONSE |
| Source | MSigDB Hallmarks |
| Gene Set Size | 82 |
| Nominal p-value | 0.0052 |
| Enrichment Score (ES) | -0.853 |
| Normalized ES (NES) | -2.925 |
| FDR q-value | 0.0245 |
| Genes in Leading Edge | 59 |
| Top Gene in Leading Edge | SAMD9 |

#### Leading Edge Genes
GBP4, PSME2, TAP1, PSMB8, UBE2L6, IRF1, NMI, PLSCR1, IFI35, BATF2, IRF9, CXCL11,
IFIH1, HLA-C, TRIM21, B2M, IFI30, PARP12, RTP4, ISG15, LAP3, USP18, SP110, IFI27,
IFIT3, IFIT2, IFI44, CD74, OASL, LAMP3, IFI44L, OAS1, PARP14, IRF7, ISG20, CMPK2,
IL15, IRF2, NUB1, CASP8, TMEM140, DHX58, SAMD9L, MX1, CSF1, RNF31, GBP2, MOV10,
TDRD7, SLC25A28, HERC6, ADAR, UBA7, EIF2AK2, GMPR, IFITM1, RSAD2, EPSTI1, SAMD9

#### Interpretation
The top enriched gene set for the immunoreactive subtype is the Interferon Alpha Response
hallmark gene set. A negative NES means this gene set is enriched at the **bottom** of the
ranked list — these genes are most highly expressed in the immunoreactive subtype relative
to the mesenchymal subtype. This is entirely consistent with the known biology of the
immunoreactive subtype, which is defined by robust immune cell infiltration and active
cytokine signaling.

The interferon alpha response reflects the highly activated immune microenvironment of the
immunoreactive subtype, where interferon signaling drives expression of antigen presentation
machinery, cytokine production, and immune effector activity. This also connects directly
to the g:Profiler analysis from the previous journal entry, where immune system processes
dominated the enrichment results for this same gene signature.

The top gene **SAMD9** (Sterile Alpha Motif Domain Containing 9) is a potent
interferon-stimulated gene involved in innate antiviral defense and inflammation
suppression. It is strongly induced by type I interferons including interferon alpha,
making it a biologically appropriate top hit for this gene set. Multiple other leading
edge genes further support the interferon signature: GBP4, IRF1, IRF2, IRF7, IRF9
(interferon regulatory factors), ISG15, IFIT2, IFIT3, IFI44, IFI44L (classical
interferon-stimulated genes), and TAP1, PSMB8, HLA-C, B2M (antigen presentation
machinery).

The leading edge of 59 genes represents the core interferon-response genes most
responsible for driving the enrichment signal in the immunoreactive direction. These
genes are the most biologically relevant targets for understanding what distinguishes
immunoreactive from mesenchymal tumors at the pathway level.

A NES of -2.925 is a very strong enrichment score (stronger in magnitude than the
mesenchymal result), and an FDR of 0.0245 indicates extremely high statistical confidence
in this finding.

---

## Connecting the Two Results

The contrast between the two top gene sets tells a clear biological story:

| Feature | Mesenchymal | Immunoreactive |
|---|---|---|
| Top pathway | Epithelial-Mesenchymal Transition | Interferon Alpha Response |
| ES | +0.863 | -0.853 |
| NES | +2.599 | -2.925 |
| FDR | 0.0238 | 0.0245 |
| p-value | 0.0011 | 0.0052 |
| Top gene | FBN1 (ECM structural protein) | SAMD9 (interferon-stimulated gene) |
| Leading edge | 85 genes | 59 genes |
| Biology | Stromal remodeling, ECM, fibroblasts | Immune activation, interferon signaling |

These two pathways are biologically opposed — EMT and stromal remodeling are associated
with immune exclusion and poor response to immunotherapy, while interferon signaling
drives immune infiltration and antigen presentation. The GSEA results cleanly capture
this biological contrast between the two subtypes.

---

## Summary

GSEA pre-ranked analysis successfully identified biologically meaningful and statistically
significant pathway enrichments for both the mesenchymal and immunoreactive ovarian cancer
subtypes. The analysis identified EMT as the dominant biology of the mesenchymal subtype
(NES = 2.599, FDR = 0.024) and interferon alpha signaling as the dominant biology of the
immunoreactive subtype (NES = -2.925, FDR = 0.025). These findings are consistent with
the established TCGA ovarian cancer subtype literature and with the g:Profiler enrichment
results from the previous journal entry, providing convergent evidence for the biological
identity of each subtype.