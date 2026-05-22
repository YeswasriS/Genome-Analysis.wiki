# Differential Expression Analysis

**Tool:** DESeq2 (R package)  
**Input:** HTSeq count tables  
**Script:** `scripts/09_deseq2.R`

## Background
Differential expression analysis compares gene 
activity between two conditions — BHI (rich medium) 
and human serum. Genes that are significantly more 
or less active in serum tell us which genes help 
E. faecium survive in blood.

## Experimental Design
| Condition | Samples | Replicates |
|-----------|---------|-----------|
| BHI (control) | ERR1797972, ERR1797973, ERR1797974 | 3 |
| Serum (experimental) | ERR1797969, ERR1797970, ERR1797971 | 3 |

## Methods
DESeq2 was used to:
1. Normalise read counts across samples
2. Estimate variance between replicates
3. Test for significant differences in gene 
   expression between BHI and serum
4. Apply Benjamini-Hochberg correction for 
   multiple testing

Genes were considered significantly differentially 
expressed when:
- Adjusted p-value (q-value) < 0.05
- Fold change > 2 or < 0.5

## Status: Pending ⏳
*(Will be updated after HTSeq completes)*

## Expected Results
Based on the original paper, we expect:
- ~860 differentially expressed genes
- Key upregulated genes in serum:
  - purD, purH, purL — nucleotide biosynthesis
  - manY_2, manZ_3 — carbohydrate uptake
- These genes are essential for E. faecium 
  survival in human blood