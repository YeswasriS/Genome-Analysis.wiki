# Genome Analysis — Enterococcus faecium E745

## Project Overview

Re-analysis of Zhang et al. 2017 genomic and transcriptomic data to identify genes that help *Enterococcus faecium* survive in human blood.

*Enterococcus faecium* E745 is a vancomycin-resistant bacterium that causes dangerous bloodstream infections in hospitalized patients. This project re-analyzes the original data using state-of-the-art bioinformatics tools to identify which genes are essential for survival in human blood serum.

## Paper

Zhang et al. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. *BMC Genomics* 18:893.
DOI: 10.1186/s12864-017-4299-9

## Data

- Source: European Nucleotide Archive (ENA)
- Accession: PRJEB19025
- Organism: Enterococcus faecium E745

## Wiki Navigation

- [Project Plan](Project-Plan)
- [Genome and Metagenome Assembly](Genome-and-Metagenome-Assembly)
- [Assembly Evaluation](Assembly-Evaluation)
- [Annotation](Annotation)
- [Synteny Comparison](Synteny-Comparison)
- [Quality Control and Preprocessing](Quality-Control-and-Preprocessing)
- [Mapping](Mapping)
- [Read Counting](Read-Counting)
- [Differential Expression Analysis](Differential-Expression-Analysis)
- [Biological Interpretations](Biological-Interpretations)
- [Extra Analyses](Extra-Analyses)

## Analysis Summary

| Step | Analysis | Tool | Status |
|------|----------|------|--------|
| 1 | Genome Assembly | Canu | ✅ Done |
| 2 | Assembly Evaluation | QUAST | ✅ Done |
| 3 | Annotation | Prokka | ✅ Done |
| 4 | RNA QC | FastQC | ✅ Done |
| 5 | Trimming | Trimmomatic | ✅ Done |
| 6 | Synteny Comparison | BLAST+ | ✅ Done |
| 7 | RNA Mapping | BWA | ✅ Done |
| 8 | Read Counting | HTSeq | ✅ Done |
| 9 | Differential Expression | DESeq2 | ✅ Done |
| 10 | Antibiotic Resistance | ResFinder | ✅ Done |
| 11 | SNP Calling | BCFtools | ✅ Done |