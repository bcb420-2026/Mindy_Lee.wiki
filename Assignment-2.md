**Date:** March 12, 2026
**Assignment:** BCB420 Assignment 2 - GSE79544 IPF vs Control

---

## Overview

This entry documents my progress on Assignment 2, which builds on the
differential expression results from Assignment 1 (GSE79544, IPF vs
smoking control BAL macrophages). The goal was to perform thresholded
over-representation analysis (ORA) and non-thresholded gene set enrichment
analysis (GSEA), then visualize results using Cytoscape and the EnrichmentMap
pipeline.

---

## March 1 - Getting Started

Read through the assignment requirements carefully. The main tasks are:

1. Load DE results from Assignment 1
2. Run thresholded ORA with g:Profiler
3. Run non-thresholded GSEA with fgsea
4. Build an enrichment map in Cytoscape
5. Annotate and collapse the network
6. Interpret results in the context of the original paper

One immediate challenge I anticipated was that Assignment 1 returned zero
genes passing FDR < 0.05. This means any ORA would need a relaxed threshold
and GSEA would be the primary analysis. I decided early on that I would use
p < 0.01 and |logFC| >= 0.5 for ORA as an exploratory threshold only, and
clearly flag this throughout the report.

---

## March 4 - Setting Up ORA

Started writing the ORA section. Chose g:Profiler via the gprofiler2 package
for the following reasons:

- Queries GO, KEGG, Reactome, and WikiPathways in one call
- Uses g:SCS correction which accounts for GO hierarchy non-independence
- Accepts a custom background so enrichment is relative to tested genes only
- Returns database version metadata for reproducibility

Annotation version used: e113_eg59_p19_6be52918

Ran three separate queries:
- All significant genes (115 genes): 4 significant gene sets returned
- Up-regulated genes (73 genes): 15 significant gene sets returned
- Down-regulated genes (42 genes): 12 significant gene sets returned

Key finding from ORA: GPCR ligand binding and Reactome GPCR signalling
were the top enrichments for up-regulated genes. Leading edge included
CXCL10, CCL8, CCL13, PPBP, ACKR1. This is consistent with the chemokine
elevation described in Prasse et al. 2018. Down-regulated genes showed
NRF2 pathway and PD-1 co-inhibition enrichment which also fit with
published IPF biology.

Spent time making sure the comparison table between up, down, and combined
list results was clearly explained. The three queries are independent so
the counts are not additive and I made sure to note this in the text.

---

## March 9 - Non-Thresholded GSEA with fgsea

Set up fgsea using MSigDB gene sets downloaded via msigdbr:
- Hallmark collection (H): 50 gene sets
- Reactome (C2:CP:REACTOME): approximately 1600 gene sets
- KEGG legacy (C2:CP:KEGG_LEGACY): approximately 186 gene sets
- Total after size filtering (minSize 15, maxSize 500): 1366 gene sets tested

Ranking metric: sign(logFC) * -log10(PValue) to preserve direction and
weight by statistical confidence without requiring a hard threshold.

Results:
- 454 gene sets significant at padj < 0.05
- 95 positively enriched (up in IPF)
- 359 negatively enriched (down in IPF)

Top positive: REACTOME_OLFACTORY_SIGNALING_PATHWAY (NES 2.78)
Top negative: REACTOME_PROCESSING_OF_CAPPED_INTRON_CONTAINING_PRE_MRNA
(NES -2.86)

The olfactory pathway result initially seemed surprising but inspection of
the leading edge showed the enrichment was driven by chemokine receptors
and ligands (CXCL10, CCL8, CCL13, PPBP, ACKR1) rather than canonical
olfactory neurons. Added code to explicitly count canonical OR genes vs
other genes in the leading edge and reported this in the enrichment plot
subtitle to make the interpretation transparent.

Also added a collection breakdown table showing how many significant sets
came from Hallmark vs Reactome vs KEGG in each direction, which was not
in my original draft but makes the results easier to interpret.

---

## March 10 - Cytoscape EnrichmentMap

Wrote the fgsea output to EnrichmentMap-compatible format and generated
the GMT and ranks files. Loaded into Cytoscape v3.10 with EnrichmentMap v3.3.

Parameters used:
- Analysis type: Generic/EnrichmentMap
- FDR q-value cutoff: 0.05
- Similarity metric: Combined Jaccard and Overlap
- Similarity cutoff: 0.375

Network statistics:
- Nodes: 854
- Edges: 6170

Note on node count: fgsea reported 454 significant sets at padj < 0.05
but EnrichmentMap returned 854 nodes. This is because EnrichmentMap applies
its own internal BH filtering independently after loading all 1366 tested
gene sets, which can differ slightly from fgsea's BH computation across the
same set. Both use padj < 0.05 but the effective sets included differ. I
documented this discrepancy explicitly in the notebook with an explanation.

Ran AutoAnnotate with MCL clustering, label column EM_Name, maximum 3 words,
minimum cluster size 3 to generate the annotated figure.

Also generated the collapsed theme network using the Create Summary Network
option in AutoAnnotate. This collapsed view clearly shows the major themes:
- Positive: GPCR chemokine signalling, keratinization
- Negative: mRNA splicing and processing, translation, PTEN regulation

---

## March 11 - Writing Interpretation

Spent time carefully writing the interpretation section. Key points:

1. GPCR and chemokine theme confirms Prasse et al. 2018 findings and is
   supported by independent publications (Luzina et al. 2013, Flegel et al.
   2013)

2. Keratinization theme is novel and could reflect either genuine
   epithelial crosstalk in the fibrotic microenvironment or low-level
   epithelial contamination in the macrophage-enriched BAL preparation.
   I flagged both possibilities rather than assuming biological significance.

3. mRNA splicing and translation suppression is novel relative to the
   paper and may reflect metabolic reprogramming in activated macrophages
   (Bagnall et al. 2022)

4. PTEN regulation interpretation required careful attention to directionality.
   Negative NES means PTEN regulators are downregulated in IPF, not that PTEN
   itself is lost. The interpretation in terms of PI3K-AKT output depends on
   which specific regulators are affected. I corrected an earlier draft that
   conflated PTEN regulation with PTEN loss.

---

## March 12 - Final Assembly and Submission

Knitted the full notebook to HTML and checked all figures were displaying
correctly with proper captions. Verified that:

- figures directory contains em_initial.png, em_annotated.png,
  em_theme_network.png
- All figure references use relative paths
- All packages have installation checks at the top
- sessionInfo() is included at the end
- References section covers all packages used

Submitted to Quercus on March 12 at 8:32pm (slightly late).
Updated the repo README with a link to the HTML notebook.
Updated the student wiki with the notebook link.

---

## Challenges and Decisions

**Challenge 1: Zero FDR-significant genes**
No gene passed FDR correction in Assignment 1 (minimum FDR approximately 0.51).
This made ORA methodologically awkward since any threshold is arbitrary.
Decision: Use p < 0.01 and |logFC| >= 0.5 as a clearly labelled exploratory
threshold for ORA only, and treat GSEA as the primary analysis since it
requires no threshold.

**Challenge 2: 854 nodes vs 454 fgsea significant sets**
The EnrichmentMap node count was higher than expected from fgsea output.
Decision: Investigated the discrepancy and documented it as arising from
differences in how BH correction is applied across the full tested set
versus the loaded subset. Explained this explicitly in the notebook rather
than silently reporting inconsistent numbers.

**Challenge 3: Olfactory pathway interpretation**
The top enriched pathway was olfactory signalling which seemed biologically
implausible for macrophages. Decision: Added code to examine leading edge
composition and count canonical OR-prefix genes versus chemokine genes.
Reported this in the figure subtitle to make the interpretation transparent
and defensible.

**Challenge 4: PTEN direction**
Initial interpretation incorrectly described PTEN loss when the NES was
negative for PTEN regulation. Decision: Rewrote the interpretation to
correctly state that PTEN regulatory genes are downregulated, and noted
that the downstream PI3K-AKT implications depend on which specific
regulators are affected.

---

## Files in Repository

- A2_MindyLee.Rmd - main notebook
- A2_MindyLee.html - knitted output
- figures/em_initial.png - initial EnrichmentMap screenshot
- figures/em_annotated.png - annotated EnrichmentMap
- figures/em_theme_network.png - collapsed theme network
- data/GSE79544/enrichment_map/fgsea_results.txt - fgsea output for Cytoscape
- data/GSE79544/enrichment_map/ranked_genes.rnk - ranked gene list
- data/GSE79544/enrichment_map/msigdb_combined.gmt - gene set definitions

---

## Key Packages Used

- fgsea v1.34.2 for non-thresholded GSEA
- gprofiler2 v0.2.4 for thresholded ORA
- msigdbr v25.1.1 for MSigDB gene sets
- edgeR v4.6.3 and limma v3.64.3 inherited from Assignment 1
- ggplot2 v4.0.1 and ggrepel v0.9.6 for figures
- Cytoscape v3.10 with EnrichmentMap v3.3 and AutoAnnotate for network
  visualization

---

## Link to Notebook

[A2_MindyLee.html](https://github.com/bcb420-2026/MindyLee/blob/main/A2_MindyLee.html)