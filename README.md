# GUP-training

Public Guppy training pool for [Genomic Uniquity Pipeline](https://github.com/ejac6002/GUP).

Anyone can read, clone, and download these files. No GitHub account is required.

## Files

- `training_data.tsv` — combined training log
- `runs/*.tsv` — one file per logged run

The log stores tested primer-pair features and pass/fail results. It does not store genome sequences. It does store target labels, contig accessions, marker coordinates, and hit counts.

## Disclaimer

This repository is public. Do not contribute a run whose organism, accessions, coordinates, or assay results are private. A private lab pool should use a separate private GitHub repository.

## Use with Guppy

Guppy pulls this pool by default from `ejac6002/GUP-training`. A public pull does not need a token. Contributing needs a GitHub token with write access.
