# Quality Control and Preprocessing

## 1. Raw Read Quality Control — FastQC

**Date:** May 15, 2026
**Tool:** FastQC v0.12.1
**Input:** 12 raw RNA-seq files (6 samples x 2 paired files)
**Script:** `scripts/05_RNA_fastqc_raw.sh`

### Background

Before any analysis, the quality of raw sequencing reads must be assessed. FastQC was used to check the quality of all 12 raw RNA-seq files.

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

Overall data quality is good. The three failures are all expected and normal for RNA-seq data:

- **Per base sequence content fail:** caused by random primer bias at start of reads during library preparation — not a real problem
- **Sequence duplication fail:** expected in RNA-seq because highly expressed genes produce many identical reads — biologically meaningful
- **Adapter content fail:** Illumina Universal Adapters detected — must be removed by Trimmomatic

---

## 2. Read Trimming — Trimmomatic

**Date:** May 15, 2026
**Tool:** Trimmomatic v0.39
**Input:** Raw RNA-seq reads
**Scripts:** `scripts/06_RNA_trimmomatic.sh`

### Background

Trimmomatic was used to remove Illumina adapter sequences and low quality bases detected by FastQC.

### Trimming Parameters

| Parameter | Value | Purpose |
|-----------|-------|---------|
| ILLUMINACLIP | TruSeq3-PE.fa:2:30:10 | Remove Illumina adapters |
| LEADING | 3 | Remove low quality bases from start |
| TRAILING | 3 | Remove low quality bases from end |
| SLIDINGWINDOW | 4:15 | Cut when quality drops below 15 |
| MINLEN | 36 | Discard reads shorter than 36bp |

### Note on Trimming Strategy

Trimmomatic was run on BHI samples to verify and compare with the pre-trimmed data provided by the course instructors. For all downstream mapping analyses, the course provided pre-trimmed data was used for consistency across all 6 samples. This approach allowed us to verify our trimming settings produced comparable results to the course pre-trimmed data.

---

## 3. Post-Trimming Quality Control — FastQC + MultiQC

**Date:** August 27, 2026
**Tool:** FastQC v0.12.1 + MultiQC v1.28
**Input:** Trimmed paired reads from Trimmomatic
**Script:** `scripts/12_fastqc_trimmed.sh`

FastQC was run on all trimmed paired reads and results combined using MultiQC to enable before/after comparison.

### Per Sequence Quality Scores

![fastqc_quality](https://github.com/user-attachments/assets/3fdd04f6-e713-4fa0-96fa-577b5acad6f2)

All 22 samples (11 raw + 11 trimmed paired reads) show quality score peaks at Q37-38, well within the excellent quality zone (green). The tight clustering of all samples confirms consistent quality across all replicates and conditions. No samples show poor quality reads after trimming.

### Status Checks Heatmap

![fastqc_status](https://github.com/user-attachments/assets/4865cef1-cad7-480a-977a-6849a1af621f)

The status heatmap shows results across all 22 samples (raw and trimmed):

- **Basic Statistics**: PASS for all samples 
- **Per Base Sequence Quality**: PASS for all samples 
- **Per Base Sequence Content**: FAIL — expected and normal for RNA-seq data
- **Sequence Duplication Levels**: FAIL — expected for RNA-seq (highly expressed genes produce many identical reads)
- **Adapter Content**: The trimmed reads (\_paired) show improved adapter status compared to raw reads, confirming Trimmomatic successfully removed Illumina adapters 

### Conclusion

Trimmomatic successfully improved read quality. All trimmed paired reads maintain high quality scores (Q>30) and adapter contamination has been removed. The remaining failures (per base sequence content, duplication) are expected biological properties of RNA-seq data and are not a quality concern.

### Reports

The full FastQC and MultiQC reports are available in the repository:

- [MultiQC Before/After Trim Report](https://github.com/YeswasriS/Genome-Analysis/blob/main/quality_control/fastqc_trimmed/multiqc_before_after_trim.html)
- [FastQC Report — ERR1797972 trimmed](https://github.com/YeswasriS/Genome-Analysis/blob/main/quality_control/fastqc_trimmed/ERR1797972_1_paired_fastqc.html)
- [FastQC Report — ERR1797969 trimmed](https://github.com/YeswasriS/Genome-Analysis/blob/main/quality_control/fastqc_trimmed/ERR1797969_1_paired_fastqc.html)

