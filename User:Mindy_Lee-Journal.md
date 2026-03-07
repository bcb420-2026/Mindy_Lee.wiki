# Course Journal

## Journal Index
- [1. Set Up & Docker Image + Basic R Notebook](#1-set-up--docker-image--basic-r-notebook)
- [2. In-Class Exercise: Finding Expression Data with GEOmetadb (Bookdown)](#2-in-class-exercise-finding-expression-data-with-geometadb-bookdown)
- [3. Dataset Selection for Assignment #1 (A1)](#3-dataset-selection-for-assignment-1-a1)
- [4. Annotation Sources](#4-annotation-sources)

# 1. Set Up & Docker Image + Basic R Notebook
**Date:** 2026-01-09  

## Objective  
Set up a course-compatible Docker environment and verify it by running a basic R Notebook.

---

**Started:** 2026-01-09  
**Completed:** 2026-01-09  

---

## Progress  

### Docker image setup  
- Built a Docker image from the course base image  
- Installed the required R packages:  
  - DESeq2  
  - pheatmap  
  - enrichplot  

- Ran the container and launched RStudio inside Docker  

### R Notebook  
Created and rendered a basic R Notebook that:

- Generated a **5 × 10** matrix of random integers  
- Used column names: `cond1–cond5` and `ctrl1–ctrl5`  
- Used row names: `gene1–gene5`  
- Computed **fold change per gene** as:  

mean(condition) / mean(control)


---

## Results  

The notebook successfully produced:
- A labeled matrix of random gene counts  
- A calculated fold-change vector for all five genes  
- A rendered HTML notebook output  

---

## Files (GitHub)  

- `Dockerfile`  
- `basic_notebook.Rmd`  
- `basic_notebook.nb.html`  

---

## Issues / Notes  

- The Docker build initially failed due to an **architecture mismatch**  
  (Apple Silicon `arm64` vs course image `amd64`).  
- Fixed by building with the correct **platform-compatible base image**  
  and Docker build flags.

---

## Conclusion  

The Docker environment is now functional and reproducible.  
The R Notebook runs successfully inside the container and produces the expected outputs.

---

# 2. In-Class Exercise: Finding Expression Data with GEOmetadb (Bookdown)
**Date:** 2026-01-27  

## Objective  
Complete a structured **bookdown-based in-class exercise** to explore and interpret gene expression datasets using **GEOmetadb**, following the required course workflow.

---

**Started:** 2026-01-27  
**Completed:** 2026-01-27  

---

## Setup & Workflow  

### Bookdown exercise integration  
- Added the exercise repository as an **external git remote**  
- Pulled the bookdown exercise into my student repository using **git subtree**:

git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash


- Navigated to the new directory:  
  `in_class_exercises/using_geometadb`

---

### Docker & bookdown rendering  
- Launched **RStudio inside Docker** using the course-compatible image  
- Set the RStudio working directory to the **bookdown root directory**  
- Rendered the book using:

bookdown::render_book(".")

## GEOmetadb Exploration

### Database setup
- Installed required Bioconductor and CRAN packages  
- Downloaded and connected to the GEOmetadb SQLite database  
- Explored GEO metadata tables (`gse`, `gsm`, `gpl`, `gse_gsm`, `gse_gpl`)  
- Used SQL queries to filter datasets by:
  - sequencing technology  
  - organism  
  - submission date  
  - topic keywords  

---

## Exercise: Inspect Specific GEO Series

### GSE201427
- **Type of data:** Expression profiling by high-throughput sequencing (RNA-seq).  
- **Disease / model:** Pancreatic ductal adenocarcinoma (PDAC) Panc1 cell line model; hypoxia vs normoxia and SF3B1 knockdown vs control.  
- **Samples:** 8 GSM samples with sequencing-based expression data.  
- **Control vs disease:** 5 siCtrl (experimental controls) and 3 siSF3B1 (treated).  
- **Note:** Platform accession GPL20301 is referenced in `gse_gpl` but is missing from the local `gpl` table in this GEOmetadb snapshot.

---

### GSE166530
- **Type of data:** High-throughput RNA-seq using ribodepleted RNA.  
- **Disease / model:** Human COVID-19 infection using nasopharyngeal/oropharyngeal swab samples.  
- **Samples:** 10 GSM samples.  
- **Control vs disease:** 5 COVID-19 negative controls and 5 COVID-19 positive disease samples.

---

### GSE162183
- **Type of data:** 10x Genomics single-cell RNA sequencing (scRNA-seq).  
- **Disease / model:** Human psoriasis compared with healthy skin.  
- **Samples:** 6 GSM samples.  
- **Control vs disease:** 3 healthy controls and 3 psoriasis samples.

---

### GSE186458
- **Type of data:** High-throughput RNA-seq across multiple human tissues and cell types.  
- **Disease / model:** No disease condition; reference dataset of normal human tissues.  
- **Samples:** Multiple GSM samples from adipose, vascular, and kidney tissues.  
- **Control vs disease:** All samples are non-diseased controls.

---

### GSE264108
- **Result:** No metadata returned from GEOmetadb.  
- **Explanation:** GEOmetadb is a static snapshot of GEO metadata; GSE264108 is likely newer or not included in the database version used, preventing local inspection.

---

## Files / Outputs (GitHub)
- `in_class_exercises/using_geometadb/` (exercise subtree)  
- Rendered bookdown HTML in `in_class_exercises/using_geometadb/docs/`

---

## Issues / Notes
- The large GEOmetadb SQLite database file was intentionally **not committed** to GitHub.  
- Some GSE records referenced platform accessions not present in the local `gpl` table, requiring reliance on series-level metadata.

---

## Conclusion
This exercise demonstrated the full required workflow for in-class bookdown exercises:
- integrating external repositories using **git subtree**  
- running analyses reproducibly using **Docker**  
- rendering **bookdown** documentation  
- and critically interpreting public gene expression metadata using **GEOmetadb**.

# 3. Dataset Selection for Assignment #1 (A1)
**Date:** 2026-02-03  

## Objective  
Select a human gene expression dataset suitable for use across all remaining course assignments, ensuring compatibility with the required RNA-seq analysis workflow (normalization, HUGO mapping, differential expression, and pathway analysis).

---

**Started:** 2026-01-25  
**Completed:** 2026-02-03  

---

## Dataset Exploration & Selection Process  

I initially aimed to select a dataset that had **not already been chosen by another student**, in order to avoid overlap and to explore a broader range of available expression datasets. While reviewing the Assignment #1 instructions on Quercus, I encountered some confusion because the dataset sign-up link provided on the assignment page pointed to the **2025 wiki sign-up page**, which I did not have permission to edit. As a result, I initially believed I was unable to add my dataset choice and spent additional time searching for alternative datasets.

After further investigation, I realized that the issue was due to the incorrect (2025) wiki link rather than a permissions problem. Once I located the correct **2026 dataset sign-up page**, I reviewed the existing selections and reassessed my options.

During this process, I explored several GEO datasets spanning immune, infectious disease, and neurodegenerative contexts, prioritizing datasets that:
- used **human samples**
- were **recent (≤10 years old)**
- had **sufficient biological replicates**
- included **at least two clear experimental conditions**
- provided **genome-wide RNA-seq coverage**

---

## Selected Dataset  

- **GEO Accession:** GSE173955  
- **Description:** RNA-seq analysis of post-mortem human brain tissue comparing individuals with Alzheimer’s disease to neurologically normal controls  
- **Data type:** Bulk RNA sequencing  
- **Organism:** *Homo sapiens*  

This dataset was selected because it addresses a biologically meaningful disease context, provides a clear disease-versus-control comparison suitable for differential expression analysis, and offers genome-wide coverage appropriate for normalization, HUGO gene mapping, and downstream functional enrichment. The neurodegenerative focus also enables interpretation of results in the context of known Alzheimer’s disease pathways, including synaptic dysfunction, inflammation, and metabolic dysregulation.

---

## Notes / Issues  

- The 2025 wiki sign up page was linked in the assignments page on quercus and i wanted to pick a unique dataset and was looking for a unique one until I realized I couldn't edit the page because the wrong 2025 one was linked haha  
- Once resolved, the dataset selection proceeded without further issues.

---

## Conclusion  

A suitable dataset has been selected and documented on the student wiki. The dataset meets all course requirements and will be used as the foundation for data cleaning, normalization, differential expression analysis, and biological interpretation in subsequent assignments.

---

# 4. Annotation Sources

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

# Journal Entry - Assignment 2: Pathway and Network Analysis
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