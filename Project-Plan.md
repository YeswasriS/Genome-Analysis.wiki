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

## 5. Time Plan and Checkpoints

Each checkpoint includes both running the software 
AND analysing and interpreting the results, as 
result interpretation can be a significant time 
bottleneck.

| Date | Hours | Checkpoint | Tasks | Result Analysis |
|------|-------|-----------|-------|----------------|
| Apr 10 | 4h | Project plan | Submit plan. Set up UPPMAX folders. Locate data on ENA. | Review folder structure |
| Apr 15-16 | 4+4h | Genome assembly | Run FastQC on Illumina reads. Run Trimmomatic. Start Canu assembly on PacBio reads. | Check FastQC reports for quality issues. Verify assembly completed. |
| Apr 21 | 4h | Assembly evaluation | Run QUAST. Run BLAST + ACT synteny comparison. | Interpret N50, contig number, total length. Compare to paper values. Visualise synteny plot. |
| Apr 28 | 4h | Annotation | Complete Prokka annotation. Start eggNOGmapper (extra, overnight batch job). | Check number of predicted genes, tRNA, rRNA. Compare to paper (3,095 CDS expected). |
| May 8 | 4h | RNA trimming | Run FastQC on raw RNA reads. Run Trimmomatic on all 6 RNA samples. Run FastQC after trimming. | Compare FastQC reports before and after trimming. Confirm adapter removal and quality improvement. |
| May 11 | 4h | RNA mapping | Run BWA to align all 6 RNA samples to assembled genome. Process BAM files with SAMtools. | Check mapping rates — expect >80% of reads mapping. Investigate any samples with low mapping. |
| May 13 | 4h | Read counting | Run HTSeq on all 6 BAM files (submit as overnight batch job if needed). | Check count tables. Verify counts are reasonable across samples. |
| May 19 | 4h | DE analysis | Run DESeq2 in R. Generate results tables and plots. | Identify significantly differentially expressed genes. Compare to paper findings (expect ~860 DEGs). Look for nucleotide biosynthesis genes (purD, purH, purL). |
| May 22 | 4h | Wiki complete | Polish GitHub wiki. Upload all code. Write biological interpretations. | Final review of all results and conclusions. |
| May 26 | 7h | Presentation | 10 min presentation + 5 min discussion. | — |

### Key Time Bottlenecks

| Analysis | Running time | Result analysis time | Action |
|----------|-------------|---------------------|--------|
| Trimmomatic | ~50 min per file (6 files) | ~30 min | Submit early, analyse FastQC reports carefully |
| HTSeq | 2-7h per sample | ~30 min | Submit as overnight batch job |
| eggNOGmapper | ~13h | ~1h | Submit as overnight batch job |
| DESeq2 | few min to run | ~2-3h | Allow extra time for interpreting hundreds of DEGs |
| ACT synteny | <1 min to run | ~1h | Visualisation and interpretation takes time |

---

## 6. Project Organisation Plan

All analyses are stored in `/home/yesi4977/genome_analyses/` on UPPMAX.

### Directory Structure

```
genome_analyses/
├── analyses/
│   ├── 01_quality_control/
│   ├── 02_genome_assembly/
│   ├── 03_assembly_evaluation/
│   ├── 04_annotation/
│   ├── 05_RNA_quality_control/
│   ├── 06_RNA_mapping/
│   ├── 07_read_counting/
│   ├── 08_differential_expression/
│   └── 09_extra/
├── code/
├── data/
│   ├── metadata/
│   ├── raw_data/
│   │   ├── illumina/
│   │   ├── nanopore/
│   │   └── pacbio/
│   └── trimmed_data/
└── logs/
```

### Data Management Rules
- Raw data stored in shared course folder — never copied
- Soft links created to raw data files
- All scripts saved in `code/` folder and pushed to GitHub
- SLURM logs saved in `logs/` folder

### Sample Metadata
Stored in `data/metadata/sample_information.csv`

| SRA_ID | Condition | Replicate | Seq_type | Paired |
|--------|-----------|-----------|----------|--------|
| ERR1797972 | BHI | rep1 | RNA-seq | yes |
| ERR1797973 | BHI | rep2 | RNA-seq | yes |
| ERR1797974 | BHI | rep3 | RNA-seq | yes |
| ERR1797969 | serum | rep1 | RNA-seq | yes |
| ERR1797970 | serum | rep2 | RNA-seq | yes |
| ERR1797971 | serum | rep3 | RNA-seq | yes |