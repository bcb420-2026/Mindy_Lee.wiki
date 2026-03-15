# Lab Journal — Assignment 3
**Non-Thresholded Pathway Analysis Presentation**
*BCB420 · March 2026*
 
---
 
## Overview
 
I completed my 8-slide presentation summarizing the non-thresholded GSEA pipeline applied to GSE79544 (BAL macrophage-enriched RNA-seq, IPF vs smoking control, Prasse et al. 2018). The presentation was built in HTML/PDF format and covers the full workflow from dataset acquisition through biological interpretation and comparison with the thresholded ORA from Assignment 2.
 
---
 
## Dataset & Biological Question
 
The dataset is GSE79544, profiling bronchoalveolar lavage (BAL) macrophage-enriched samples from 16 IPF patients and 6 smoking controls on Illumina HiSeq 2500 (GPL16791). The central biological question is: **what transcriptional programs are dysregulated in IPF lung macrophages?** Macrophages are key mediators of the chronic inflammation-to-fibrosis transition in IPF, making them a biologically motivated cell type for this comparison.
 
---
 
## A1 Processing Summary
 
- Downloaded GSE79544 via GEOquery
- TMM normalisation with edgeR
- limma-voom differential expression with design `~ 0 + condition`
- HGNChelper used to clean gene symbols; 43 duplicates collapsed by rowsum
- filterByExpr retained **19,558 genes**
- No samples removed as outliers — MDS/PCA showed condition-driven clustering
- **Key result: 0 genes passed FDR 0.05** (minimum FDR ≈ 0.51), meaning signal is distributed across the transcriptome rather than concentrated in a few genes. This motivated non-thresholded GSEA as the primary analysis.
 
---
 
## Methods — Non-Thresholded GSEA
 
| Step | Details |
|------|---------|
| **Ranking metric** | sign(logFC) × −log₁₀(p-value) |
| **Score range** | −3.58 to +3.70 across 19,558 genes |
| **Tool** | fgsea v1.34.2 (Korotkevich et al. 2021) |
| **Parameters** | minSize 15, maxSize 500, eps 0, nPermSimple 1,000, set.seed(42), BH correction |
| **Gene sets** | MSigDB v2023.2.Hs via msigdbr v25.1.1: Hallmark H (50) + Reactome C2:CP:REACTOME (~1,600) + KEGG-legacy (~186) = 2,023 total; 1,366 after size filter |
| **Enrichment Map** | Cytoscape v3.10 + EnrichmentMap v3.3 + AutoAnnotate v1.4; FDR q < 0.05, Jaccard+Overlap ≥ 0.375, MCL clustering |
 
---