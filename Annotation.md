# Annotation

**Date:** April 28, 2026  
**Tool:** Prokka v1.14.5  
**Input:** pacbio_canu.contigs.fasta  
**Script:** `scripts/04_annotation_prokka.sh`

## Background
After assembly, the genome needs to be annotated 
to identify where genes are located and what they 
do. Prokka is a rapid prokaryotic genome annotation 
pipeline that combines structural and functional 
annotation in one tool.

## Methods
Prokka was run with the following parameters:
- Genus: Enterococcus
- Species: faecium
- Strain: E745
- Kingdom: Bacteria
- CPUs: 2

## Results

### Annotation Summary
| Feature | Count | Expected | Status |
|---------|-------|---------|--------|
| CDS (protein genes) | 3,118 | 3,095 (paper) | done |
| tRNA genes | 70 | ~60-80 | done |
| rRNA genes | 6 | 6 |  done |
| tmRNA | 1 | 1 | done |
| Total bases | 3,135,564 bp | ~3.1 Mbp | done |

### Output Files
| File | Description |
|------|-------------|
| efaecium_E745.gff | Gene annotation file |
| efaecium_E745.faa | Protein sequences |
| efaecium_E745.ffn | Gene nucleotide sequences |
| efaecium_E745.gbk | GenBank format |
| efaecium_E745.txt | Summary statistics |

## Interpretation
Prokka successfully annotated the genome finding 
3,118 protein coding genes — very close to the 
3,095 reported in the paper. The small difference 
of 23 genes is normal between different annotation 
tools and versions.

The presence of exactly 6 rRNA genes confirms 
the annotation is correct — E. faecium is known 
to have 6 rRNA operons. The 70 tRNA genes and 
1 tmRNA are also consistent with a complete 
bacterial genome annotation.

## Note on GFF File for HTSeq
The Prokka GFF file contains DNA sequences at 
the end after a ##FASTA marker. This needed to 
be removed before using the file with HTSeq for 
read counting. A clean GFF file was generated 
by removing all lines after the ##FASTA marker 
using grep commands.