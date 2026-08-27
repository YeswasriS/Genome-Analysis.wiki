# Assembly Evaluation

**Date:** April 2026  
**Tool:** QUAST  
**Input:** pacbio_canu.contigs.fasta  
**Script:** `scripts/03_assembly_evaluation_quast.sh`

## Background
After assembly, the quality of the assembled genome 
must be evaluated before proceeding with annotation 
and downstream analyses. QUAST (Quality Assessment 
Tool for Genome Assemblies) was used to assess the 
quality of the Canu assembly.

## Methods
QUAST was run on the Canu assembly contigs file 
without a reference genome, generating standard 
assembly quality metrics.

## Results

### QUAST Statistics
| Metric | Value | Expected | Status |
|--------|-------|---------|--------|
| Total contigs | 9 | ~7 | done |
| Largest contig | 2,763,566 bp | 2,765,010 bp | done |
| Total length | 3,135,564 bp | ~3.1 Mbp | done |
| N50 | 2,763,566 bp | High | done |
| L50 | 1 | Low | done |
| GC content | 37.79% | ~37-38% | done |
| Assembly gaps (N's) | 0 | 0 | done |

## Interpretation

### N50 and L50
The N50 value equals the chromosome size 
(2,763,566 bp), meaning the entire chromosome is 
assembled into ONE single contig. The L50 of 1 
confirms that only one contig is needed to cover 
50% of the genome. These are the best possible 
values for a bacterial genome assembly.

### Assembly Gaps
Zero N's (unknown bases) in the assembly means 
there are no gaps — the genome is completely 
resolved with no unknown regions.

### GC Content
The GC content of 37.79% matches the known GC 
content of E. faecium (~37-38%), confirming the 
assembly represents the correct organism.

### Comparison with Paper
| Feature | Paper | Our Assembly | Match |
|---------|-------|-------------|-------|
| Chromosome size | 2,765,010 bp | 2,763,566 bp | done |
| GC content | ~38% | 37.79% | done |
| Assembly gaps | 0 | 0 | done |

## Conclusion
The assembly is high quality and suitable for 
downstream annotation and RNA-seq analysis.