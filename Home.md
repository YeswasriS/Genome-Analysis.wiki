# Project Plan — Genome Analysis Labs 2026
## Paper: Zhang et al. 2017
**RNA-seq and Tn-seq reveal fitness determinants of 
vancomycin-resistant Enterococcus faecium during 
growth in human serum**

---

## 1. Project Aim

The aim of this project is to re-analyze the genomic 
and transcriptomic data from Zhang et al. 2017, which 
studied how the bacterium *Enterococcus faecium* 
survives in human blood.

---

## 2. Background

*Enterococcus faecium* is a bacterium that normally 
lives harmlessly in the human gut, but can cause 
dangerous bloodstream infections in hospitalized 
patients. The strain used in this study (E745) is 
resistant to vancomycin, one of our last-resort 
antibiotics, making infections very difficult to treat.

The original study used two approaches:
- **RNA-seq**: To measure which genes are active 
  during growth in serum vs. rich medium (BHI)
- **Tn-seq**: To identify which genes are essential 
  for survival in serum

---

## 3. Data

- **Source**: European Nucleotide Archive (ENA)
- **Accession number**: PRJEB19025
- **Organism**: *Enterococcus faecium* E745

### Data types:
| Data Type | Purpose | Sequencing Technology |
|-----------|---------|----------------------|
| PacBio long reads | Genome assembly | Pacific Biosciences |
| Illumina short reads | Assembly correction + RNA-seq | Illumina HiSeq |
| Nanopore reads | Extra assembly analysis | Oxford Nanopore |
| RNA-seq reads | Gene expression analysis | Illumina HiSeq |

### RNA-seq experimental conditions:
- Condition 1: Growth in BHI (rich medium) 
  — 3 biological replicates
- Condition 2: Growth in human serum 
  — 3 biological replicates

---

## 4. Analyses Workflow

### Phase 1 — Data Quality Control

Quality control (QC) is performed differently 
depending on the type of reads:

**Illumina short reads** (RNA-seq reads):
- These CAN be assessed with FastQC, which checks 
  for adapter contamination, per-base quality scores, 
  GC content, and sequence duplication levels
- After trimming with Trimmomatic, FastQC is run 
  again to confirm quality improvement

**PacBio and Nanopore long reads** (genome assembly):
- These CANNOT be reliably assessed with FastQC 
  because FastQC was designed for short reads
- Long read quality is instead assessed by examining 
  basic read statistics such as read length 
  distribution and mean quality scores, which are 
  reported directly by the assembly software (Flye/
  Canu) during the assembly process
- Additionally, assembly quality metrics from QUAST 
  (N50, number of contigs, total length) serve as 
  an indirect measure of input read quality

| Step | Analysis | Reads | Tool | Time |
|------|----------|-------|------|------|
| 1 | Quality check raw reads | Illumina only | FastQC | 10 min |
| 2 | Trim reads | Illumina only | Trimmomatic | 50 min/file |
| 3 | Quality check trimmed reads | Illumina only | FastQC | 10 min |

### Phase 2 — Genome Assembly

| Step | Analysis | Tool | Time |
|------|----------|------|------|
| 4 | Genome assembly | Flye or Canu (PacBio reads) | 2.5h |
| 5 | Assembly evaluation | QUAST | <15 min |
| 6 | Synteny comparison | BLAST + ACT | <1 min |

### Phase 3 — Genome Annotation

| Step | Analysis | Tool | Time |
|------|----------|------|------|
| 7 | Structural + functional annotation | Prokka | <5 min |

### Phase 4 — RNA-seq Analysis

| Step | Analysis | Tool | Time |
|------|----------|------|------|
| 8 | Quality Control | FastQC | few min |
| 9 | Trimming | Trimmomatic | 50 min |
| 10 | Align RNA reads to genome | BWA | 30 min |
| 11 | Count reads per gene | HTSeq | 2-7h |
| 12 | Differential expression analysis | DESeq2 (R) | few min |

### Phase 5 — Extra Analyses (Grade 4-5)

| Step | Analysis | Tool |
|------|----------|------|
| 13 | Functional annotation refinement | eggNOGmapper |
| 14 | Antibiotic resistance identification | ResFinder |

---

