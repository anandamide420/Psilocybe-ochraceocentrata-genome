# *Psilocybe ochraceocentrata* de novo genome assembly report

Public, static copy of the de novo Oxford Nanopore assembly report for *Psilocybe ochraceocentrata* (sample `P_ochraceocentrata`, flow cell FBG60757, report written 2026-12-28).

**Live page:** https://anandamide420.github.io/Psilocybe-ochraceocentrata-genome/

## Headline numbers (selected assembly `hifiasm.cov100.primary.medaka`)

- Run yield: 20.48 Gb (436x of the expected 47.00 Mb genome, 11,610,580 reads), read N50 3,383 bp, median read quality Q19.6
- Assembly: 47.05 Mb in 335 contigs (14 over 1 Mb), contig N50 3.46 Mb, longest 4.71 Mb
- BUSCO: 94.5% complete, 0.1% duplicated
- 7 of 13 chromosomes have both telomeres (7 in a single contig)
- Checks: 8 OK, 5 Check, 0 Problem

## Notes on this public copy

- The report is self-contained: all charts, tables and interactive controls are embedded in `index.html`.
- The section navigation links, which pointed back to the internal report URL, now point to the sections on this page.
- The four Krona plots listed under **Files** were hosted on the internal analysis server and are not included here; they are listed by filename and marked as unavailable.
- In the **Files** table, each row links to its download on GitHub Release v1.0; the original server path is kept underneath as provenance text.

## Data files

All six assembly and classification files are attached to [GitHub Release v1.0](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/tag/v1.0). The three FASTA files are gzip-compressed.

| File | Download | Size |
|---|---|---|
| Selected assembly, contigs | [`P_ochraceocentrata.hifiasm.cov100.primary.medaka.fasta.gz`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/P_ochraceocentrata.hifiasm.cov100.primary.medaka.fasta.gz) | 12.9 MB |
| Scaffolds | [`hifiasm.cov100.primary.medaka.scaffolds.fasta.gz`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/hifiasm.cov100.primary.medaka.scaffolds.fasta.gz) | 12.8 MB |
| Scaffold layout (AGP) | [`hifiasm.cov100.primary.medaka.scaffolds.agp`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/hifiasm.cov100.primary.medaka.scaffolds.agp) | 18.5 KB |
| Corrected contigs | [`hifiasm.cov100.primary.medaka.corrected.fasta.gz`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/hifiasm.cov100.primary.medaka.corrected.fasta.gz) | 12.8 MB |
| Summary of all assemblies | [`P_ochraceocentrata.assembly_summary.tsv`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/P_ochraceocentrata.assembly_summary.tsv) | 2.1 KB |
| Kraken report | [`P_ochraceocentrata-MGC-PlusPFP-16-2025-repeat-masking_bracken_species-100-with-unclassified-reads.kreport2`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/P_ochraceocentrata-MGC-PlusPFP-16-2025-repeat-masking_bracken_species-100-with-unclassified-reads.kreport2) | 307.5 KB |
| Checksums | [`SHA256SUMS.txt`](https://github.com/anandamide420/Psilocybe-ochraceocentrata-genome/releases/download/v1.0/SHA256SUMS.txt) | 743 B |

The three small text files (`.agp`, `.tsv`, `.kreport2`) and `SHA256SUMS.txt` are also committed in [`data/`](data/).
