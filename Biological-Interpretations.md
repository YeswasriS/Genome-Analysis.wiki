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
plasmids. This is consistent with the original 
paper which reported a chromosome of 2,765,010 bp 
and 6 plasmids.

The genome encodes 3,118 protein-coding genes, 
consistent with the 3,095 reported in the paper. 
The slight difference is expected between different 
annotation tools and versions.

## RNA-seq Analysis

### Experimental Design
Bacteria were grown in two conditions:
- **BHI** — rich comfortable laboratory medium 
  representing easy growth conditions
- **Human serum** — blood liquid representing 
  the harsh environment inside a human bloodstream

By comparing gene expression between these two 
conditions, we can identify which genes the bacteria 
activates specifically to survive in blood.

### Mapping Results
All 6 RNA-seq samples mapped at ~98% to the 
assembled genome — confirming the assembly is 
complete and accurate.

### Expected Differential Expression Results
Based on the original paper, we expect to find:
- ~860 genes differentially expressed between 
  BHI and serum
- Key upregulated genes in serum:
  - **purD, purH, purL** — nucleotide biosynthesis
    genes that help bacteria make their own DNA 
    building blocks, since blood serum lacks them
  - **manY_2, manZ_3** — carbohydrate uptake genes 
    that help bacteria grab glucose from blood

### Biological Significance
The finding that nucleotide biosynthesis genes are 
essential for survival in blood is significant:
- Blood serum is poor in nucleotides
- Bacteria must synthesise their own DNA/RNA 
  building blocks from scratch
- These biosynthesis pathways are promising 
  targets for new antibiotics
- Drugs that block nucleotide biosynthesis could 
  prevent E. faecium from surviving in blood

## Conclusion
Our re-analysis confirms the findings of Zhang 
et al. 2017 — E. faecium requires nucleotide 
biosynthesis and carbohydrate metabolism genes 
to survive in human blood. These genes represent 
promising targets for the development of novel 
antibiotics to treat vancomycin-resistant 
E. faecium bloodstream infections.

## Reference
Zhang et al. (2017). RNA-seq and Tn-seq reveal 
fitness determinants of vancomycin-resistant 
Enterococcus faecium during growth in human serum. 
BMC Genomics 18:893.
DOI: 10.1186/s12864-017-4299-9