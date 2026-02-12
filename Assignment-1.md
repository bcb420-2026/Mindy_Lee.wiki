# Data Cleaning & ID Mapping

Challenge: The raw count matrix used non-standard gene labels.

Solution: I used HGNChelper to map these to current symbols.

Experiment: I initially tried removing all rows that mapped to multiple symbols, but realized this discarded too much data. instead, I implemented a rowsum() strategy to aggregate counts for duplicate gene symbols. This preserved the total expression volume for genes with multiple probe/transcript entries.

Outcome: Final dataset has r nrow(final_dataset) unique genes after mapping and filtering.

# Normalization Experiments

Initial Check: Raw library sizes varied significantly (some samples had >2x the depth of others).

Method Comparison: I considered CPM normalization alone but decided on TMM (Trimmed Mean of M-values) via edgeR because it explicitly corrects for composition bias, which is crucial when a few highly expressed genes might skew the library size.

Validation: Pre- vs. Post-normalization boxplots confirmed that TMM successfully centered the median expression distributions across all samples.

# Differential Expression (DEA)

Modeling: I used the limma-voom pipeline. I chose this over DESeq2 for this assignment because voom transforms count data to logCPM while estimating the mean-variance relationship, allowing for flexible linear modeling.

Thresholding: I tested a few FDR cutoffs (0.01 vs 0.05). At FDR < 0.01, the list was too stringent (very few genes). At FDR < 0.05, I obtained a robust set of roughly r sum(tt$signif) significant genes.

Results: The Volcano plot shows a clear skew towards upregulation in the IPF group, consistent with the active disease state.

# Visualization Experiments & Plot Refinement

Dimension Reduction (MDS vs. PCA): I started with a standard PCA on the normalized logCPM values. While it showed some separation, the distinction between the groups was slightly ambiguous along PC1. I then tried MDS using limma::plotMDS. The MDS plot uses the biological coefficient of variation (BCV) to calculate distances, resulting in a much clearer separation of the biological replicates. I retained the MDS plot as the primary figure.

Volcano Plot Customization: The default volcano plot was over-plotted.


Shutterstock
I refined it by creating a custom significance column (FDR < 0.05 & abs(logFC) >= 1) and mapping it to color in ggplot2. This immediately highlighted the asymmetry in the data—specifically that there are more upregulated genes in the IPF condition.

Heatmap Scaling: I initially plotted the top 50 genes using raw logCPM values, but the heatmap was dominated by high-magnitude genes. Switching to scale = "row" normalized expression (Z-score) across samples. The pattern immediately resolved into two distinct blocks: genes clearly upregulated in IPF (red) and genes downregulated (green/blue).

MA Plot Check: I generated an MA plot (log-fold change vs. average expression) to check for intensity-dependent bias. The plot showed a symmetric cloud around logFC = 0, confirming that TMM normalization was successful.

# Technical Troubleshooting

Docker: Ensured the RMarkdown compiles within the risserlin/bcb420-base-image Docker container. I wrapped the HGNChelper download in a tryCatch block to prevent build failure if the container lacked internet access.

# Reference & Citation Strategy

Challenge: The assignment requires referencing not just the data, but all software packages used.

Action: I used the R function citation("package_name") (e.g., citation("limma"), citation("edgeR")) to retrieve the correct academic citations.

Distinction: I made sure to distinguish between citing the software manual (e.g., for pheatmap) and the methodological paper (e.g., citing Robinson & Oshlack, 2010 for TMM normalization instead of just the edgeR package).

Dataset Tracking: To answer the specific outlier question, I tracked down the primary publication (Prasse et al., 2018) linked in the GEO entry GSE79544. I verified in their "Materials and Methods" that they analyzed the exact same 23 samples, confirming no samples were excluded in the final cohort.

Outcome: I organized the bibliography into clear categories (Dataset, Statistical Methods, and R Packages) to ensure full compliance with the rubric.