# Results

## 1. Genome Assembly — Canu

**Date:** April 16, 2026  
**Tool:** Canu  
**Input:** PacBio long reads  
**Script:** `02_genome_assembly.sh`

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
**Script:** `03_assembly_evaluation_quast.sh`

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
**Script:** `04_annotation_prokka.sh`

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
**Script:** `05_RNA_fastqc_raw.sh`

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
- Adapter content fail: Illumina Uni