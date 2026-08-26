# Mapping

**Date:** May 22, 2026
**Tool:** BWA v0.7.19 + SAMtools v1.22.1
**Input:** Pre-trimmed RNA-seq reads
**Reference:** efaecium_E745.fna (Prokka annotated genome)
**Script:** `scripts/07_RNA_mapping_bwa.sh`

## Background

RNA-seq reads need to be mapped back to the reference genome to determine which genes they came from. BWA (Burrows-Wheeler Aligner) was used to align all 6 RNA-seq samples to the assembled and annotated E. faecium E745 genome.

## Note on Read Choice for Mapping

The course provided pre-trimmed reads for all 6 samples in the shared project folder. For downstream mapping and differential expression analyses, these course-provided pre-trimmed reads were used to ensure consistency across all samples and comparability with the original paper's analysis. Our own Trimmomatic trimming was performed independently to verify that our trimming parameters produced equivalent quality output. Comparison of FastQC reports confirmed that both sets of trimmed reads met the same quality standards. The course pre-trimmed reads are available at:
`/proj/uppmax2026-1-61/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trimmed/`
and
`/proj/uppmax2026-1-61/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed/`

## Methods

Two steps were performed for mapping:

**Step 1 — Index the genome:** Before mapping, the genome was indexed using BWA to allow fast searching.

**Step 2 — Map reads:** Each sample was mapped using the BWA-MEM algorithm and output was sorted and converted to BAM format using SAMtools. BAM files were then indexed for fast access.

## Results

### Mapping Statistics

| Sample | Condition | Total Reads | Mapped Reads | Mapping Rate |
|--------|-----------|-------------|--------------|-------------|
| ERR1797969 | Serum rep1 | 26,172,315 | 25,715,168 | 98.25% |
| ERR1797970 | Serum rep2 | ~29,400,000 | 28,938,864 | 98.35% |
| ERR1797971 | Serum rep3 | ~28,100,000 | 27,633,007 | 98.30% |
| ERR1797972 | BHI rep1 | ~27,500,000 | 27,149,180 | 98.59% |
| ERR1797973 | BHI rep2 | ~27,400,000 | 27,048,915 | 98.65% |
| ERR1797974 | BHI rep3 | ~24,900,000 | 24,510,717 | 98.64% |

## Interpretation

All 6 samples mapped at exceptionally high rates (98.25% - 98.65%), well above the expected >80% threshold. This confirms that our genome assembly is correct and complete, our annotation quality is high, and the RNA-seq data is good quality.

BHI samples (98.59-98.65%) mapped slightly better than serum samples (98.25-98.35%). This is biologically expected — bacteria growing in comfortable BHI medium show more uniform gene expression, while serum conditions cause more varied and stress-related gene expression patterns.

## Status: ✅ Complete