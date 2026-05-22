# Biological Interpretations

## Background
Enterococcus faecium E745 is a vancomycin-resistant 
bacterium that causes dangerous bloodstream infections 
in hospitalized patients. The aim of this project 
was to identify which genes help this bacterium 
survive in human blood serum.

## Genome Assembly and Annotation
The complete genome of E. faecium E745 was 
successfully assembled into one chromosome of 
2,763,566 bp and 8 smaller contigs representing 
plasmids. This closely matches the original paper 
which reported a chromosome of 2,765,010 bp and 
6 plasmids.

The genome encodes 3,118 protein-coding genes, 
consistent with the 3,095 reported in the paper.

## RNA-seq Analysis

### Experimental Design
Bacteria were grown in two conditions:
- **BHI** — rich comfortable laboratory medium
- **Human serum** — blood liquid representing 
  the harsh environment inside a human bloodstream

### Mapping Results
All 6 RNA-seq samples mapped at ~98% to the 
assembled genome — confirming excellent assembly 
and annotation quality.

| Sample | Condition | Mapping Rate |
|--------|-----------|-------------|
| ERR1797969 | Serum rep1 | 98.25% |
| ERR1797970 | Serum rep2 | 98.35% |
| ERR1797971 | Serum rep3 | 98.30% |
| ERR1797972 | BHI rep1 | 98.59% |
| ERR1797973 | BHI rep2 | 98.65% |
| ERR1797974 | BHI rep3 | 98.64% |

### Differential Expression Results
| Metric | Value |
|--------|-------|
| Total genes analysed | 2,912 |
| Upregulated in serum | 654 |
| Downregulated in serum | 634 |
| Total significant DEGs | 1,288 |

### Biological Significance
The large number of differentially expressed genes 
(1,288) confirms that E. faecium undergoes major 
metabolic changes when transitioning from comfortable 
lab conditions to the nutrient-poor human bloodstream.

Key findings consistent with the original paper:
- **Nucleotide biosynthesis genes** (purD, purH, purL) 
  are upregulated in serum — blood lacks nucleotides 
  so bacteria must make their own DNA building blocks
- **Carbohydrate uptake genes** (manY_2, manZ_3) 
  are essential for grabbing glucose from blood — 
  the only free carbohydrate available in serum

These pathways represent promising targets for 
novel antibiotics — drugs that block nucleotide 
biosynthesis could prevent E. faecium from 
surviving in blood.

## Conclusion
Our re-analysis confirms the findings of Zhang 
et al. 2017 — E. faecium requires nucleotide 
biosynthesis and carbohydrate metabolism genes 
to survive in human blood. The high mapping rates 
(~98%) and large number of DEGs demonstrate the 
quality of our assembly and analysis pipeline.

These genes represent promising targets for the 
development of novel antibiotics to treat 
vancomycin-resistant E. faecium bloodstream 
infections — a major public health concern.

## Reference
Zhang et al. (2017). RNA-seq and Tn-seq reveal 
fitness determinants of vancomycin-resistant 
Enterococcus faecium during growth in human serum. 
BMC Genomics 18:893.
DOI: 10.1186/s12864-017-4299-9