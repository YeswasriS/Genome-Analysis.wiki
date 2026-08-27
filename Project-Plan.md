# Project Plan — Genome Analysis Labs 2026

## Paper: Zhang et al. 2017
**RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum**

---

## 1. Project Aim

The aim of this project is to re-analyze the genomic and transcriptomic data from Zhang et al. 2017, which studied how the bacterium *Enterococcus faecium* survives in human blood.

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

### Data types

| Data Type | Purpose | Sequencing Technology |
|-----------|---------|----------------------|
| PacBio long reads | Genome assembly | Pacific Biosciences |
| Illumina short reads | Assembly correction + RNA-seq | Illumina HiSeq |
| Nanopore reads | Extra assembly analysis | Oxford Nanopore |
| RNA-seq reads | Gene expression analysis | Illumina HiSeq |

### RNA-seq experimental conditions
- Condition 1: Growth in BHI (rich medium) — 3 biological replicates
- Condition 2: Growth in human serum — 3 biological replicates

---

## 4. Analyses Workflow

### Phase 1 — Data Quality Control

Quality control (QC) is performed differently depending on the type of reads:

**Illumina short reads** (RNA-seq reads):
- These CAN be assessed with FastQC, which checks for adapter contamination, per-base quality scores, GC content, and sequence duplication levels
- After trimming with Trimmomatic, FastQC is run again to confirm quality improvement

**PacBio and Nanopore long reads** (genome assembly):
- These CANNOT be reliably assessed with FastQC because FastQC was designed for short reads
- Long read quality is instead assessed by examining basic read statistics reported directly by the assembly software (Canu) during the assembly process
- Assembly quality metrics from QUAST (N50, number of contigs, total length) serve as an indirect measure of input read quality

| Step | Analysis | Reads | Tool | Run Time | Analysis Time |
|------|----------|-------|------|----------|--------------|
| 1 | Quality check raw reads | Illumina only | FastQC | 10 min | 30 min |
| 2 | Trim reads | Illumina only | Trimmomatic | 50 min/file | 30 min |
| 3 | Quality check trimmed reads | Illumina only | FastQC | 10 min | 30 min |

### Phase 2 — Genome Assembly

| Step | Analysis | Tool | Run Time | Analysis Time |
|------|----------|------|----------|--------------|
| 4 | Genome assembly | Canu (PacBio reads) | 2.5h | 30 min |
| 5 | Assembly evaluation | QUAST | <15 min | 1h |
| 6 | Synteny comparison | BLAST+ + ACT | <15 min | 1h |

### Phase 3 — Genome Annotation

| Step | Analysis | Tool | Run Time | Analysis Time |
|------|----------|------|----------|--------------|
| 7 | Structural + functional annotation | Prokka | <5 min | 1h |

### Phase 4 — RNA-seq Analysis

| Step | Analysis | Tool | Run Time | Analysis Time |
|------|----------|------|----------|--------------|
| 8 | Quality Control | FastQC | few min | 30 min |
| 9 | Trimming | Trimmomatic | 50 min/file | 30 min |
| 10 | Align RNA reads to genome | BWA | 30 min | 30 min |
| 11 | Count reads per gene | HTSeq | 2-7h | 30 min |
| 12 | Differential expression analysis | DESeq2 (R) | few min | 2-3h |

### Phase 5 — Extra Analyses (Grade 4-5)

| Step | Analysis | Tool | Run Time | Analysis Time |
|------|----------|------|----------|--------------|
| 13 | Antibiotic resistance identification | ResFinder | <5 min | 30 min |
| 14 | SNP calling | BCFtools | <30 min | 30 min |

---

## 5. Time Plan and Checkpoints

**Important:** Each checkpoint includes both running the software AND analysing and interpreting the results. Result interpretation is often the main time bottleneck and must be planned for explicitly.

| Date | Hours | Checkpoint | Run Tasks | Result Analysis Tasks | Must finish by |
|------|-------|-----------|-----------|----------------------|---------------|
| Apr 10 | 4h |  Project plan | Submit plan. Set up UPPMAX folders. Locate data on ENA. | Review folder structure. Confirm soft links work. | Apr 10 |
| Apr 15-16 | 4+4h |  Genome assembly | Run FastQC on Illumina reads. Run Trimmomatic. Start Canu assembly on PacBio reads. | Check FastQC reports for quality issues. Verify Canu assembly completed. Check N50 and contig count. | Apr 16 |
| Apr 21 | 4h |  Assembly evaluation | Run QUAST. Run BLAST synteny comparison. | Interpret N50, contig number, total length vs paper. Visualise and interpret synteny plot. Allow 1h for interpretation. | Apr 21 |
| Apr 28 | 4h |  Annotation | Complete Prokka annotation. | Check number of predicted genes, tRNA, rRNA. Compare to paper (3,095 CDS expected). Allow 1h for interpretation. | Apr 28 |
| May 8 | 4h |  RNA QC + Trimming | Run FastQC on raw RNA reads. Run Trimmomatic on all 6 samples. Run FastQC after trimming. | Compare FastQC before and after trimming. Confirm adapter removal and quality improvement. | May 8 |
| May 11 | 4h |  RNA mapping | Run BWA on all 6 samples. Process BAM files with SAMtools. | Check mapping rates — expect >80%. Investigate any samples with low mapping. | May 11 |
| May 13 | 4h |  Read counting | Submit HTSeq as overnight batch job. | Check count tables. Verify counts are reasonable. Note: longer genes attract more reads — raw counts not directly comparable between genes. | May 14 |
| May 19 | 4h |  DE analysis | Run DESeq2 in R. Generate PCA and MA plots. | Allow 2-3h for interpretation. Identify significant DEGs. Compare to paper (~860 expected). Look for purD, purH, purL, manY_2. | May 19 |
| May 22 | 4h |  Wiki complete | Polish GitHub wiki. Upload all code. Push to GitHub. | Final review of all results. Write biological interpretations. | May 22 |
| May 26 | 7h |  Presentation | Prepare slides. | 10 min presentation + 5 min discussion. | May 26 |

### Key Time Bottlenecks

| Analysis | Run Time | Result Analysis Time | Strategy |
|----------|----------|---------------------|----------|
| Trimmomatic | ~50 min per file (6 files = ~5h total) | ~30 min | Submit as batch job early; analyse FastQC reports while waiting |
| HTSeq | 2-7h per sample | ~30 min | Submit as overnight batch job |
| DESeq2 | few min to run | **2-3h** | Allow significant time for interpreting hundreds of DEGs and plotting |
| ACT synteny | <15 min to run | **~1h** | Visualisation and biological interpretation takes time |
| Wiki writing | — | **3-4h total** | Write interpretations as results come in, not all at the end |

---

## 6. Project Organisation Plan

All analyses are stored in `/home/yesi4977/genome_analyses/` on UPPMAX.
All scripts are version-controlled and available at: [https://github.com/YeswasriS/Genome-Analysis](https://github.com/YeswasriS/Genome-Analysis)

### Directory Structure
```
genome_analyses/
├── analyses/
│   ├── 01_quality_control/
│   ├── 02_genome_assembly/canu/
│   ├── 03_assembly_evaluation/
│   │   ├── quast/
│   │   └── synteny_ACT/
│   ├── 04_annotation/prokka/
│   ├── 05_RNA_quality_control/
│   │   ├── fastqc_raw/
│   │   ├── fastqc_trimmed/
│   │   └── trimmomatic/
│   ├── 06_RNA_mapping/bwa/
│   ├── 07_read_counting/htseq/
│   ├── 08_differential_expression/deseq2/
│   └── 09_extra/
├── code/                    ← all scripts, pushed to GitHub
├── data/
│   ├── metadata/sample_information.csv
│   ├── raw_data/            ← soft links only, never copies
│   │   ├── illumina/
│   │   ├── nanopore/
│   │   └── pacbio/
│   └── trimmed_data/        ← output from Trimmomatic
└── logs/                    ← all SLURM .err and .out files
```

### Data Management Rules

- Raw data is stored in the shared course folder — never copied, only soft links created
- All analysis scripts are saved in `code/` on UPPMAX and pushed to GitHub after every session
- SLURM logs (.err and .out) are saved in `logs/` with the job ID in the filename
- Large output files (BAM, FASTQ) remain on UPPMAX — only logs, results summaries and scripts are pushed to GitHub
- File naming convention: `TOOL_SAMPLEID_description.extension`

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