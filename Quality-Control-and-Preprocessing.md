# Quality Control and Preprocessing

## 1. Raw Read Quality Control — FastQC

**Date:** May 15, 2026  
**Tool:** FastQC v0.12.1  
**Input:** 12 raw RNA-seq files (6 samples x 2 paired files)  
**Script:** `scripts/05_RNA_fastqc_raw.sh`

### Background
Before any analysis, the quality of raw sequencing 
reads must be assessed. FastQC was used to check 
the quality of all 12 raw RNA-seq files.

### Samples Analysed
| Sample ID | Condition | Replicate |
|-----------|-----------|-----------|
| ERR1797972 | BHI | rep1 |
| ERR1797973 | BHI | rep2 |
| ERR1797974 | BHI | rep3 |
| ERR1797969 | Serum | rep1 |
| ERR1797970 | Serum | rep2 |
| ERR1797971 | Serum | rep3 |

### Results Summary
| Check | Status | Action |
|-------|--------|--------|
| Basic Statistics | PASS | None |
| Per base sequence quality | PASS | None |
| Per tile sequence quality | PASS | None |
| Per sequence quality scores | PASS | None |
| Per base sequence content | FAIL | Normal for RNA-seq |
| Per sequence GC content | PASS | None |
| Per base N content | PASS | None |
| Sequence length distribution | PASS | None |
| Sequence duplication levels | FAIL | Normal for RNA-seq |
| Overrepresented sequences | WARN | Likely highly expressed genes |
| Adapter content | FAIL | Removed by Trimmomatic |

### Key Statistics
- Total sequences per sample: ~27 million reads
- Sequence length: 100 bp
- GC content: ~42%
- Poor quality sequences: 0

### Interpretation
Overall data quality is good. The three failures 
are all expected and normal for RNA-seq data:
- **Per base sequence content fail:** caused by 
  random primer bias at start of reads during 
  library preparation — not a real problem
- **Sequence duplication fail:** expected in 
  RNA-seq because highly expressed genes produce 
  many identical reads — biologically meaningful
- **Adapter content fail:** Illumina Universal 
  Adapters detected — must be removed by Trimmomatic

---

## 2. Read Trimming — Trimmomatic

**Date:** May 15, 2026  
**Tool:** Trimmomatic v0.39  
**Input:** Raw RNA-seq reads  
**Scripts:** `scripts/06_RNA_trimmomatic.sh`

### Background
Trimmomatic was used to remove Illumina adapter 
sequences and low quality bases detected by FastQC.

### Trimming Parameters
| Parameter | Value | Purpose |
|-----------|-------|---------|
| ILLUMINACLIP | TruSeq3-PE.fa:2:30:10 | Remove Illumina adapters |
| LEADING | 3 | Remove low quality bases from start |
| TRAILING | 3 | Remove low quality bases from end |
| SLIDINGWINDOW | 4:15 | Cut when quality drops below 15 |
| MINLEN | 36 | Discard reads shorter than 36bp |

### Note on Trimming Strategy
Trimmomatic was run on BHI samples to verify and 
compare with the pre-trimmed data provided by the 
course instructors. For all downstream mapping 
analyses, the course provided pre-trimmed data 
was used for consistency across all 6 samples. 
This approach allowed us
<img width="1150" height="626" alt="fastqc_quality" src="https://github.com/user-attachments/assets/
<img width="1150" height="804" alt="fastqc_status" src="https://github.com/user-attachments/assets/4865cef1-cad7-480a-977a-6849a1af621f" />
73e30f29-d77f-46ea-b325-646cfdeb7e24" />
 to verify our trimming 
settings produced comparable results to the 
course pre-trimmed data.
<img width="1150" height="626" alt="fastqc_quality" src="https://github.com/user-attachments/assets/3fdd04f6-e713-4fa0-96fa-577b5acad6f2" />
