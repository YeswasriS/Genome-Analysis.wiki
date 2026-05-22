# Results

## 1. Genome Assembly — Canu

**Date:** April 16, 2026  
**Tool:** Canu  
**Input:** PacBio long reads  
**Script:** `scripts/02_genome_assembly.sh`

### Results
- Total contigs: 9
- Chromosome size: 2,763,566 bp
- Total assembly length: 3,135,564 bp
- 3 contigs flagged as circular (likely plasmids)

### Interpretation
The assembly produced one large contig representing 
the complete chromosome, closely matching the size 
reported in the original paper (2,765,010 bp — 
difference of only 1,444 bp). The 8 smaller contigs 
likely correspond to the 6 plasmids described in 
the paper.

---

## 2. Assembly Evaluation — QUAST

**Date:** April 2026  
**Tool:** QUAST  
**Input:** pacbio_canu.contigs.fasta  
**Script:** `scripts/03_assembly_evaluation_quast.sh`

### Results
| Metric | Value | Expected | Status |
|--------|-------|---------|--------|
| Total contigs | 9 | ~7 | ✅ |
| Largest contig | 2,763,566 bp | 2,765,010 bp | ✅ |
| Total length | 3,135,564 bp | ~3.1 Mbp | ✅ |
| N50 | 2,763,566 bp | High | ✅ Perfect |
| L50 | 1 | Low | ✅ Perfect |
| GC content | 37.79% | ~37-38% | ✅ |
| Assembly gaps (N's) | 0 | 0 | ✅ Perfect |

### Interpretation
The assembly is high quality. N50 equals the 
chromosome size meaning the entire chromosome is 
assembled in ONE single contig. L50 of 1 confirms 
this. Zero gaps means no unknown regions. GC content 
matches known E. faecium values perfectly.

---

## 3. Genome Annotation — Prokka

**Date:** April 28, 2026  
**Tool:** Prokka v1.14.5  
**Input:** pacbio_canu.contigs.fasta  
**Script:** `scripts/04_annotation_prokka.sh`

### Results
| Feature | Count | Expected | Status |
|---------|-------|---------|--------|
| CDS (protein genes) | 3,118 | 3,095 (paper) | ✅ |
| tRNA genes | 70 | ~60-80 | ✅ |
| rRNA genes | 6 | 6 | ✅ |
| tmRNA | 1 | 1 | ✅ |

### Interpretation
Prokka successfully annotated the genome finding 
3,118 protein coding genes — very close to the 3,095 
reported in the paper. The presence of 6 rRNA genes, 
70 tRNA genes and 1 tmRNA confirms the annotation 
is complete and correct for a bacterial genome.

---

## 4. RNA-seq Quality Control — FastQC

**Date:** May 15, 2026  
**Tool:** FastQC v0.12.1  
**Input:** 12 raw RNA-seq files  
**Script:** `scripts/05_RNA_fastqc_raw.sh`

### Results Summary
| Check | Status | Action |
|-------|--------|--------|
| Basic Statistics | ✅ PASS | None |
| Per base sequence quality | ✅ PASS | None |
| Per tile sequence quality | ✅ PASS | None |
| Per sequence quality scores | ✅ PASS | None |
| Per base sequence content | ❌ FAIL | Normal for RNA-seq |
| Per sequence GC content | ✅ PASS | None |
| Per base N content | ✅ PASS | None |
| Sequence length distribution | ✅ PASS | None |
| Sequence duplication levels | ❌ FAIL | Normal for RNA-seq |
| Overrepresented sequences | ⚠️ WARN | Likely highly expressed genes |
| Adapter content | ❌ FAIL | Removed by Trimmomatic |

### Key Statistics
- Total sequences per sample: ~27 million reads
- Sequence length: 100 bp
- GC content: ~42%
- Poor quality sequences: 0

### Interpretation
Overall data quality is good. Failures are all 
expected and normal for RNA-seq data:
- Per base sequence content fail: random primer 
  bias at start of reads — normal for RNA-seq
- Sequence duplication fail: expected because 
  highly expressed genes produce many identical reads
- Adapter content fail: Illumina Universal Adapters 
  detected — removed by Trimmomatic

---

## 5. RNA-seq Trimming — Trimmomatic

**Date:** May 15, 2026  
**Tool:** Trimmomatic v0.39  
**Scripts:** `scripts/06_RNA_trimmomatic.sh`

### Settings Used
| Parameter | Value | Purpose |
|-----------|-------|---------|
| ILLUMINACLIP | TruSeq3-PE.fa:2:30:10 | Remove Illumina adapters |
| LEADING | 3 | Remove low quality bases from start |
| TRAILING | 3 | Remove low quality bases from end |
| SLIDINGWINDOW | 4:15 | Cut when quality drops below 15 |
| MINLEN | 36 | Discard reads shorter than 36bp |

### Note
Trimmomatic was run on BHI samples to verify and 
compare with course pre-trimmed data. For all 
downstream mapping analyses, the course provided 
pre-trimmed data was used for consistency across 
all 6 samples.

---

## 6. RNA Mapping — BWA

**Date:** May 22, 2026  
**Tool:** BWA v0.7.19 + SAMtools v1.22.1  
**Input:** Pre-trimmed RNA-seq reads  
**Reference:** efaecium_E745.fna  
**Script:** `scripts/07_RNA_mapping_bwa.sh`

### Mapping Statistics
| Sample | Condition | Mapping Rate | Status |
|--------|-----------|-------------|--------|
| ERR1797969 | Serum rep1 | 98.25% | ✅ |
| ERR1797970 | Serum rep2 | 98.35% | ✅ |
| ERR1797971 | Serum rep3 | 98.30% | ✅ |
| ERR1797972 | BHI rep1 | 98.59% | ✅ |
| ERR1797973 | BHI rep2 | 98.65% | ✅ |
| ERR1797974 | BHI rep3 | 98.64% | ✅ |

### Interpretation
All 6 samples mapped at exceptionally high rates 
(98.25% - 98.65%), well above the expected >80% 
threshold. This confirms our genome assembly and 
annotation are excellent quality. BHI samples mapped 
slightly better than serum samples, which is 
biologically expected.

---

## 7. Read Counting — HTSeq

**Date:** May 22, 2026  
**Tool:** HTSeq v2.1.2  
**Input:** BAM files from BWA mapping  
**Reference:** efaecium_E745_clean.gff  
**Script:** `scripts/08_read_counting_htseq.sh`

### Note on GFF file
The original Prokka GFF file contained DNA sequences 
at the end which prevented HTSeq from working. A 
clean GFF file was generated by removing the FASTA 
sequences, as required by HTSeq.

### Status: Running ⏳
*(Results to be updated when job completes)*

---

## 8. Differential Expression — DESeq2

**Status:** Pending ⏳  
*(Will be updated after HTSeq completes)*