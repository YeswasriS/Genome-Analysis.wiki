# Differential Expression Analysis

**Date:** May 22, 2026
**Tool:** DESeq2 (R package)
**Input:** HTSeq count tables
**Script:** `scripts/09_deseq2.R`

## Background

Differential expression analysis compares gene activity between two conditions — BHI (rich medium) and human serum. Genes that are significantly more or less active in serum tell us which genes help E. faecium survive in blood.

## Experimental Design

| Condition | Samples | Replicates |
|-----------|---------|------------|
| BHI (control) | ERR1797972, ERR1797973, ERR1797974 | 3 |
| Serum (experimental) | ERR1797969, ERR1797970, ERR1797971 | 3 |

## Methods

DESeq2 was used to:
1. Normalise read counts across samples
2. Estimate variance between replicates
3. Test for significant differences in gene expression between BHI and serum
4. Apply Benjamini-Hochberg correction for multiple testing

Genes were considered significantly differentially expressed when:
- Adjusted p-value (padj) < 0.05
- Absolute log2 fold change > 1

## Results

### Summary Statistics

| Metric | Value |
|--------|-------|
| Total genes analysed | 2,912 |
| Total significant DEGs | 1,288 |
| Upregulated in serum | 654 |
| Downregulated in serum | 634 |

### Comparison with Paper

| Metric | Paper | Our Analysis |
|--------|-------|-------------|
| Total DEGs | ~860 | 1,288 |
| Upregulated in serum | not specified | 654 |
| Downregulated in serum | not specified | 634 |

### Output Files

| File | Description |
|------|-------------|
| deseq2_all_results.csv | All 2,912 genes with statistics |
| deseq2_significant_results.csv | 1,288 significant DEGs |
| MA_plot.pdf | MA plot visualization |
| PCA_plot.pdf | PCA plot visualization |

## Visualisations

### PCA Plot

![PCA Plot](https://raw.githubusercontent.com/YeswasriS/Genome-Analysis/main/expression_analysis/PCA_plot.png)

**Interpretation:** The PCA plot shows complete separation of BHI and Serum samples along PC1, which explains 100% of the variance. This means the two conditions are highly distinct from each other at the transcriptome level. Replicates within each condition cluster tightly together, confirming good reproducibility across biological replicates. The strong separation validates that growth in human serum triggers a fundamentally different gene expression programme compared to BHI medium.

### MA Plot

![MA Plot](https://raw.githubusercontent.com/YeswasriS/Genome-Analysis/main/expression_analysis/MA_plot.png)

**Interpretation:** The MA plot shows log2 fold change (y-axis) against mean normalised expression (x-axis) for all 2,912 genes. Significant DEGs (padj < 0.05, |log2FC| > 1) are shown in red, non-significant genes in grey. The plot shows a large number of significant genes distributed across the full expression range, with roughly symmetric upregulation and downregulation (654 vs 634 genes). Low-count genes on the left show higher variance — this is expected biological noise at low expression levels and is correctly handled by DESeq2's shrinkage estimation.

## Interpretation

We identified 1,288 significantly differentially expressed genes between BHI and serum conditions. This is higher than the ~860 reported in the original paper, which is expected due to differences in analysis tools, parameters and thresholds used.

654 genes were upregulated in serum — these genes are more active when bacteria grow in blood, suggesting they help E. faecium survive in the bloodstream. Based on the original paper, key upregulated genes include nucleotide biosynthesis genes (purD, purH, purL) and carbohydrate uptake genes (manY_2, manZ_3).

634 genes were downregulated in serum — these genes are less active in blood, suggesting they are not needed or are suppressed during bloodstream infection.

The large number of differentially expressed genes confirms that E. faecium undergoes major metabolic changes when transitioning from comfortable lab conditions to the nutrient-poor human bloodstream.

## Status: ✅ Complete