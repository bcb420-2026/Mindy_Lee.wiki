
## 5.1. Bookdown and render the book

Bookdown notebook from course repo.

```bash
git remote add external_exercise3 https://github.com/bcb420-2026/Exercise_data_normalization.git
git subtree add --prefix=in_class_exercises/normalization external_exercise3 main --squash
```

Change into that new directory. Open the bookdown with docker. See Week 1 for docker setup details.

```r
bookdown::render_book(".")
```

---

## 5.2. Dataset — GSE79544

The dataset used is **GSE79544**, a bulk RNA-seq dataset of bronchoalveolar lavage (BAL) macrophage-rich samples from IPF patients and smoking controls. It was downloaded computationally using `GEOquery` and cached locally to avoid repeated downloads.

- **Condition:** Control (n = 7) vs IPF (n = 16)
- **Sample type:** BAL macrophage-enriched samples
- **Publication:** Prasse *et al.* (2018), *PLOS ONE*

```r
gse_obj <- GEOquery::getGEO("GSE79544", GSEMatrix = TRUE)
GEOquery::getGEOSuppFiles("GSE79544", baseDir = supp_dir, makeDirectory = FALSE)
```

Sample-to-condition assignment was done by parsing the `title` field from GEO metadata, matching "Control" or "IPF". Count matrix column names (e.g. `CS1_CTR`) were aligned to pheno short names by stripping the `_CTR`/`_IPF` suffix.

---

## 5.3. Identifier mapping

Raw row names were mapped to current HUGO/HGNC symbols using `HGNChelper::checkGeneSymbols()`. Where a suggested symbol was available it replaced the original; rows with no valid symbol were dropped. Duplicate symbols were collapsed by summing raw counts, since counts are additive across transcripts targeting the same gene.

```r
mapped  <- HGNChelper::checkGeneSymbols(rownames(counts_mat))
new_sym <- ifelse(is.na(mapped$Suggested.Symbol) | mapped$Suggested.Symbol == "",
                  mapped$x, mapped$Suggested.Symbol)
rownames(counts_mat) <- new_sym

# Remove unmapped, collapse duplicates
counts_mat <- counts_mat[!is.na(rownames(counts_mat)) & rownames(counts_mat) != "", ]
counts_mat <- rowsum(counts_mat, group = rownames(counts_mat))
```

---

## 5.4. Filtering and normalization

Lowly expressed genes were removed with `filterByExpr()` using condition group labels. TMM normalization was then applied to correct for library size and composition bias — appropriate here because only a subset of genes are expected to differ between IPF and controls.

```r
dge  <- DGEList(counts = counts_mat, group = pheno_clean$condition)
keep <- filterByExpr(dge, group = pheno_clean$condition)
dge  <- dge[keep, , keep.lib.sizes = FALSE]

dge    <- calcNormFactors(dge, method = "TMM")
logcpm <- cpm(dge, log = TRUE, prior.count = 2)
```

Pre- and post-normalization boxplots showed that TMM aligned median logCPM values across all 23 samples. Density curves also tightened after normalization, confirming library composition differences were corrected.

---

## 5.5. Structure assessment (MDS + PCA)

MDS and PCA were used to check for outliers and confirm condition-driven structure. No samples were removed — both plots showed reasonable group clustering. The originating paper (Prasse *et al.*, 2018) did not report excluding any of the 23 samples.

```r
plotMDS(dge, col = cond_colours, pch = 19,
        main = "MDS plot (leading log-fold-change distances)")

pca <- prcomp(t(logcpm), scale. = TRUE)
plot(pca$x[, 1], pca$x[, 2], col = cond_colours, pch = 19,
     xlab = paste0("PC1 (", pct_var[1], "% variance)"),
     ylab = paste0("PC2 (", pct_var[2], "% variance)"))
```

Separation between IPF and Control along the first MDS/PC axis indicates that disease status explains a meaningful fraction of transcriptomic variance.

---

## 5.6. Differential expression (limma-voom)

limma-voom was used because it handles the mean-variance relationship in RNA-seq count data through observation-level precision weights, making it reliable at this sample size.

```r
design <- model.matrix(~ 0 + pheno_clean$condition)
colnames(design) <- levels(pheno_clean$condition)

v    <- voom(dge, design)
fit  <- lmFit(v, design)
cont <- makeContrasts(IPFvsControl = IPF - Control, levels = design)
fit2 <- eBayes(contrasts.fit(fit, cont))
tt   <- topTable(fit2, number = Inf, sort.by = "P")
```

Significance thresholds: **FDR < 0.05** (Benjamini-Hochberg) and **|log2FC| ≥ 1**.

| Direction | Count |
|-----------|-------|
| Up-regulated in IPF | see assignment output |
| Down-regulated in IPF | see assignment output |

Results were saved as `de_results.rds` for use in Assignment 2.

---

## Week 5 reading materials

**Geistlinger — ORA gold standards**

This paper proposes a rigorous benchmarking framework for gene set enrichment methods. It highlights how differences in evaluation metrics and assumptions lead to inconsistent conclusions — a useful reminder not to pick a tool just because it is popular without understanding what it actually assumes.

**Reimand — Nature annotation decay**

This paper shows how outdated gene annotations can produce misleading enrichment results even when methods are otherwise sound. This connects directly to the HGNC mapping step in my own workflow — using `HGNChelper` to update symbols before normalization is not just housekeeping, it directly affects which genes survive filtering and how they group in downstream pathway analysis.