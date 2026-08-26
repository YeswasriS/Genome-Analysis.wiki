# Synteny Comparison

**Date:** August 27, 2026
**Tool:** BLASTn (BLAST+ 2.16.0) + ACT (Artemis Comparison Tool)
**Input:** Canu assembly (pacbio_canu.contigs.fasta) vs E. faecium Aus0004 reference (GCA_000250945.1)
**Script:** `scripts/13_synteny_blast.sh`

## Background

Synteny comparison identifies regions of conserved gene order and sequence similarity between two genomes. Here, our PacBio Canu assembly of E. faecium E745 was compared against the published complete reference genome of E. faecium Aus0004 (GCA_000250945.1) using BLASTn to identify conserved genomic regions and structural differences.

## Method

1. The reference genome GCA_000250945.1 (E. faecium Aus0004, complete genome) was downloaded from NCBI and used to build a BLASTn database using `makeblastdb`
2. Our Canu assembly contigs were used as the query against this database
3. BLASTn was run with parameters: e-value 1e-10, minimum 80% identity, outfmt 6
4. The resulting comparison file (.crunch format) is ready for visualisation in ACT (Artemis Comparison Tool)

## Results

| Metric | Value |
|--------|-------|
| Total BLAST hits | 5,872 |
| Query | pacbio_canu.contigs.fasta (9 contigs) |
| Reference | E. faecium Aus0004 complete genome |
| Average identity | >99.95% |
| E-value threshold | 1e-10 |

### Example hits (first 5)

| Query contig | Reference | Identity | Alignment length |
|---|---|---|---|
| tig00000001 | CP003351.1 | 99.954% | 164,135 bp |
| tig00000001 | CP003351.1 | 99.967% | 123,826 bp |
| tig00000001 | CP003351.1 | 99.980% | 122,564 bp |
| tig00000001 | CP003351.1 | 99.986% | 120,374 bp |
| tig00000001 | CP003351.1 | 99.984% | 116,097 bp |

## Interpretation

The BLASTn comparison produced 5,872 high-confidence hits between our Canu assembly and the E. faecium Aus0004 reference genome, with sequence identity consistently above 99.95%. This confirms that our assembled genome is highly similar to the published reference, validating the quality of our PacBio assembly.

The very high identity (>99.95%) across large alignment blocks (up to 164 kb) indicates strong synteny — the genomes share the same gene content and organisation. Minor differences in identity (<0.05%) likely reflect genuine strain-level variation between E745 and Aus0004, or small assembly errors corrected during polishing.

The comparison file (`assembly_vs_ref.crunch`) has been generated for visualisation in ACT (Artemis Comparison Tool), which will display the collinear blocks and any structural rearrangements between the two genomes as a graphical synteny plot.

## Output Files

| File | Description |
|------|-------------|
| assembly_vs_ref.crunch | BLASTn tabular output for ACT visualisation |
| GCA_000250945.1_ASM25094v1_genomic.fna | Reference genome |
| refdb.* | BLAST database files |

## Status: ✅ Complete 