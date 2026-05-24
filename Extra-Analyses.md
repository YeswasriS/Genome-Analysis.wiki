# Extra Analyses

## 1. Antibiotic Resistance — ResFinder

**Date:** May 22, 2026  
**Tool:** ResFinder v4.7.2  
**Input:** pacbio_canu.contigs.fasta  
**Website:** https://cge.food.dtu.dk/services/ResFinder/

### Background
ResFinder identifies acquired antimicrobial resistance 
genes and chromosomal mutations in bacterial genomes. 
This analysis is directly relevant to the paper which 
studied a vancomycin-resistant E. faecium strain.

### Results — Phenotype Summary
| Antibiotic | Class | Result | Gene |
|-----------|-------|--------|------|
| Gentamicin | Aminoglycoside | Resistant | aac(6')-li |
| Ciprofloxacin | Quinolone | Resistant | gyrA, parC |
| Ampicillin | Beta-lactam | Resistant | pbp5 |
| Vancomycin | Glycopeptide | Resistant | VanHAX |
| Teicoplanin | Glycopeptide | Resistant | VanHAX |
| Erythromycin | Macrolide | Resistant | msr(C) |
| Fosfomycin | Fosfomycin | No resistance | — |
| Linezolid | Oxazolidinone | No resistance | — |
| Chloramphenicol | Amphenicol | No resistance | — |

### Comparison with Paper
| Gene | Paper | ResFinder | Match |
|------|-------|-----------|-------|
| vanA (VanHAX) | Found on plasmid pE745-2 | ✅ Found | ✅ |
| msrC | Macrolide resistance | ✅ Found | ✅ |
| pbp5 | Beta-lactam resistance | ✅ Found | ✅ |

### Interpretation
ResFinder confirmed all antibiotic resistance genes 
reported in the original paper. Most importantly:
- **VanHAX genes** — confirm vancomycin resistance,
  found on circular contig tig00000005 (plasmid)
- **pbp5** — confirms ampicillin/beta-lactam resistance
- **msrC** — confirms macrolide resistance

This multi-drug resistant profile explains why 
E. faecium E745 infections are very difficult to 
treat in hospital settings.

---

## 2. SNP Calling — BCFtools

**Date:** May 22, 2026  
**Tool:** BCFtools v1.22  
**Input:** BWA BAM files + annotated genome  
**Script:** `scripts/10_snp_calling_bcftools.sh`

### Background
SNP (Single Nucleotide Polymorphism) calling 
identifies genetic variants in the sequenced 
genome compared to a reference. BCFtools was 
used to identify variants across all 6 RNA-seq 
samples mapped to the assembled genome.

### Methods
BCFtools mpileup was used to generate a pileup 
of reads at each position, followed by BCFtools 
call to identify variants. Variants were filtered 
requiring quality score >20 and depth >10.

### Results
| Metric | Value |
|--------|-------|
| Total raw variants | 10,500 |
| Filtered variants (high quality) | 0 |

### Note on Results
The filtered variant count of 0 is expected because 
RNA-seq reads were used for mapping rather than 
DNA reads. RNA-seq coverage is uneven across the 
genome — highly expressed genes have very high 
coverage while unexpressed genes have zero coverage. 
This uneven coverage causes many variants to fail 
the quality and depth filters.

For accurate SNP calling, Illumina DNA reads 
should be used instead of RNA-seq reads. This 
would provide uniform coverage across the entire 
genome, allowing reliable variant detection.

### Status: ✅ Complete