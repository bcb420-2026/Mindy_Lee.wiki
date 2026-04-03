**Ovarian Cancer Gene Expression Subtype Assignment**
**Date:** March 9, 2026

---

## Methods

I ran a g:Profiler enrichment analysis on a query set of **485 genes** using the `gprofiler2` R package. Data sources included Reactome (REAC), GO Biological Process (GO:BP), and WikiPathways (WP), with Benjamini-Hochberg FDR correction and a significance threshold of 0.05. The analysis was run twice: once with no geneset size filter, and once restricting results to genesets between 5 and 200 genes.

---

## Results

### Questions 1–3: Top Terms, Geneset Sizes, and Query Overlap (No Size Filter)

The unfiltered analysis returned **1,660 significant terms** across the three sources. The top term per database was:

**Reactome:** *Immune System* (R-HSA-168256)
- p-value: 1.93×10⁻⁷⁵
- Genes in geneset: 2,085
- Query genes found in geneset: 217 out of 335

**GO Biological Process:** *Immune system process* (GO:0002376)
- p-value: 6.42×10⁻¹⁴⁹
- Genes in geneset: 2,871
- Query genes found in geneset: 291 out of 424

**WikiPathways:** *TYROBP causal network in microglia* (WP3945)
- p-value: 1.26×10⁻²¹
- Genes in geneset: 60
- Query genes found in geneset: 27 out of 301

The top Reactome and GO:BP terms are extremely broad, high-level categories. While statistically significant, they are not particularly informative about the specific biology driving this gene list. WikiPathways returned a more specific top hit even without filtering, pointing to microglial/macrophage immune signalling via TYROBP.

---

### Question 4: Effect of Applying a 5–200 Gene Size Filter

After restricting results to genesets between 5 and 200 genes, **1,176 significant terms** remained. The top terms changed substantially for Reactome and GO:BP, becoming far more biologically specific and interpretable:

**Reactome (filtered):** *Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell* (R-HSA-198933)
- p-value: 1.05×10⁻²⁷
- Genes in geneset: 182
- Query genes found in geneset: 46

**GO:BP (filtered):** *Antigen processing and presentation* (GO:0019882)
- p-value: 1.09×10⁻³⁹
- Genes in geneset: 116
- Query genes found in geneset: 42

**WikiPathways (filtered):** *TYROBP causal network in microglia* (WP3945) — unchanged
- p-value: 1.26×10⁻²¹
- Genes in geneset: 60
- Query genes found in geneset: 27

Yes, the size filter meaningfully changed the results for Reactome and GO:BP. Rather than reporting generic umbrella terms like "Immune System," the filtered analysis surfaced specific processes — lymphoid/non-lymphoid cell crosstalk and antigen presentation — which are far more useful for biological interpretation. WikiPathways was already returning a specific, appropriately-sized term and remained unchanged.

---

### Question 5: Ovarian Cancer Expression Subtype

This gene list represents the **Immunoreactive subtype** of high-grade serous ovarian cancer.

The enriched pathways point overwhelmingly to adaptive and innate immune cell activity. The gene list contains canonical markers of cytotoxic T cells (`CD8A`, `GZMA`, `GZMB`, `PRF1`), NK cells (`NKG7`, `GNLY`, `KLRD1`), T cell receptor signalling (`CD3D/E/G`, `ZAP70`, `LCK`), immune checkpoint molecules (`PDCD1`/PD-1, `CD274`/PD-L1, `CTLA4`, `LAG3`, `TIGIT`, `HAVCR2`/TIM-3), MHC class I and II antigen presentation (`HLA-A/B/C`, `HLA-DRA`, `HLA-DRB1`, `TAP1/2`, `CIITA`), and macrophage/monocyte markers (`CD68`, `CD14`, `C1QA/B/C`, `TYROBP`, `CSF1R`, `TREM2`). This combination of immune infiltration signatures is the hallmark of the Immunoreactive subtype, which is associated with the best prognosis among the four TCGA ovarian cancer expression subtypes (Differentiated, Mesenchymal, Proliferative, and Immunoreactive).

---

### Question 6 (Bonus): TFEC Annotation Check

TFEC (ENSG00000105967) was annotated to **64 terms** in g:Profiler across REAC, GO:BP, and WP. Its top associations were with:

- *Transcriptional and post-translational regulation of MITF-M expression and activity* (REAC:R-HSA-9856649, p = 0.013)
- *MITF-M-regulated melanocyte development* (REAC:R-HSA-9730414, p = 0.020)
- *Cellular response to heat / response to heat* (GO:BP, p = 0.14)
- *Negative regulation of transcription by RNA polymerase II* (GO:BP, p = 0.36)

These annotations reflect TFEC's role as a MiT/TFE family transcription factor involved in lysosomal biogenesis and myeloid cell differentiation. Notably, **none of its own top annotations are significant** (all p-values > 0.01 with the exception of the MITF-M terms, which relate to melanocyte biology rather than immune function).

However, when checking whether TFEC appeared inside any of the enriched pathways from our full 485-gene query, it was found in **22 enriched GO:BP terms** — all broad regulatory categories such as *regulation of gene expression* (GO:0010468), *positive regulation of biological process* (GO:0048518), and *response to stimulus* (GO:0050896). This means TFEC is present in the intersection of several enriched terms, but only within very large, non-specific gene sets. It does not appear in any of the specific immune pathways (e.g., antigen presentation, TCR signalling, lymphoid cell interactions) that define this gene list's biology.

This makes sense biologically: TFEC is likely upregulated in this subtype as a marker of tumor-associated macrophage identity, but it is not a well-annotated member of the canonical immune pathway databases, which is why it doesn't appear in the specific enriched terms.