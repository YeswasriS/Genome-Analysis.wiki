# Project Plan — Genome Analysis 
**RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum**

---

## 1. Project Aim

The aim of this project is to re-analyze the genomic and transcriptomic data from Zhang et al. 2017, which studied how the bacterium *Enterococcus faecium* (E. faecium) survives in human blood.

### Main questions I want to answer:
- Which genes does *E. faecium* E745 need to survive in human blood serum?
- How does gene expression change between growth in rich medium (BHI) and human serum?
- What metabolic pathways are critical for survival in the bloodstream?

---

## 2. Background

*Enterococcus faecium* is a bacterium that normally lives harmlessly in the human gut, but can cause dangerous bloodstream infections in hospitalized patients. The strain used in this study (E745) is resistant to vancomycin, one of our last-resort antibiotics, making infections very difficult to treat.

The original study used two approaches:
- **RNA-seq**: To measure which genes are active during growth in serum vs. rich medium (BHI)
- **Tn-seq**: To identify which genes are essential for survival in serum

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
- Condition 1: Growth in BHI (rich medium) — 3 replicates
- Condition 2: Growth in human serum — 3 replicates

---

## 4. Analyses Workflow

### Phase 1 — Data Quality Control
| Step | Analysis | Tool |
|------|----------|------|
| 1 | Quality check of raw reads | FastQC |
| 2 | Trimming of reads | Trimmomatic |
| 3 | Quality check after trimming | FastQC |

### Phase 2 — Genome Assembly
| Step | Analysis | Tool | 
|------|----------|------|
| 4 | Genome assembly (PacBio reads) | Flye or Canu |
| 5 | Assembly evaluation | QUAST |
| 6 | Assembly comparison | MUMmerplot |

### Phase 3 — Genome Annotation
| Step | Analysis | Tool | 
|------|----------|------|
| 7 | Structural annotation | Prokka |
| 8 | Functional annotation | eggNOGmapper |
| 9 | Synteny comparison | BLAST + ACT |

### Phase 4 — RNA-seq Analysis
| Step | Analysis | Tool |
|------|----------|------|
| 10 | Align RNA reads to genome | BWA |
| 11 | Count reads per gene | HTSeq |
| 12 | Differential expression | DESeq2 (R) |