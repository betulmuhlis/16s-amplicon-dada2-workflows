# 16S rRNA V4 amplicon reanalysis — DADA2 workflows

Galaxy workflows for a reproducible DADA2 pipeline applied to four publicly
archived 16S rRNA V4 amplicon datasets from cooling water systems.

This repository contains **workflow definitions and the reasoning behind their
parameters**. It contains no sequence data and no results — see
[What is not here](#what-is-not-here).

## Why this exists

Amplicon studies are usually analysed one project at a time, each with its own
trimming choices. Combining projects means those choices have to be made
explicit and defensible, because a parameter that is correct for one sequencing
run silently corrupts another. The per-project workflows here record the choice
made for each dataset and why.

## Datasets

All four are public. Reads are not redistributed here; fetch them from ENA/SRA
by accession.

| Accession | Runs used | Note |
|---|---|---|
| PRJNA588467 | 54 × 16S | 90 runs total; 36 are 18S and excluded |
| PRJEB92109 | 33 | 515F/806R primers still present in ~94% of reads |
| PRJNA507738 | 54 | Quebec, 18 towers, water samples |
| PRJNA1378805 | 9 amplicon | 40 WGS + 8 RNA runs excluded |

A fifth dataset, PRJEB115492 (18S, eukaryotic), was processed separately and is
not covered by these workflows.

## Workflows

| File | Steps | Purpose |
|---|---|---|
| `tez-16s-v4-dada2-base.ga` | 21 | Parameterised template; all trimming values exposed as workflow inputs |
| `tez-dada2-PRJNA588467.ga` | 16 | Per-project instance |
| `tez-dada2-PRJEB92109.ga` | 16 | Per-project instance |
| `tez-dada2-PRJNA507738.ga` | 16 | Per-project instance |
| `tez-dada2-PRJNA1378805.ga` | 16 | Per-project instance |

The base workflow is run once per sequencing project. ASV tables are merged
afterwards in R with `mergeSequenceTables`, not inside Galaxy — merging across
runs before error learning would pool error profiles that genuinely differ.

### Pipeline

```
paired FASTQ (list:paired)
  -> apply rules            sort and pair run identifiers
  -> plotQualityProfile     before filtering (n = 10,000,000)
  -> filterAndTrim          maxEE 2, maxN 0, minLen 20, truncQ 2, rmPhiX
  -> plotQualityProfile     after filtering (n = 1,000,000)
  -> learnErrors            forward and reverse separately, nbases 8, seed 42
  -> dada                   forward and reverse separately
  -> mergePairs             minOverlap 12, maxMismatch 0
  -> makeSequenceTable
  -> removeBimeraDenovo     method = consensus
  -> seqCounts              read tracking across every step
  -> assignTaxonomy         minBoot 50, Kingdom..Genus
```

Galaxy tool versions: DADA2 suite `1.38.0+galaxy3`.

Taxonomy reference: SILVA 138.2,
`silva_nr99_v138.2_toGenus_trainset.fa.gz`
([Zenodo 10.5281/zenodo.14169026](https://doi.org/10.5281/zenodo.14169026)).

## Parameter decisions

The point of the per-project workflows. Each value below was set because of
something observed in that dataset, not copied from a tutorial.

### PRJEB92109 — `trimLeft 19/20`

The 515F/806R primer sequences are still present in roughly 94% of reads. Left
trimming is therefore mandatory: 19 bases for 515F, 20 for 806R. Leaving them in
would create spurious ASVs that differ only by primer mismatch.

`truncLen 240/200`.

### PRJNA1378805 — `truncLen 145/140`

Argonne Aurora, 2 × 151 bp. The length budget is tight: 145 + 140 = 285 against
265 required for a V4 overlap. Truncating further breaks `mergePairs`, so these
values are a floor, not a preference.

`trimLeft 0/0` — primers already removed.

### PRJNA588467 — run selection, not trimming

`experiment_title` reads "16S amplicon" for all 90 runs, which is wrong: 36 of
them are 18S. The usable split is visible only in `library_name`, whose prefix
distinguishes `16S_` from `18S_`. 51 runs carry the `16S_` prefix; the CTWA-1/2/3
water samples are also 16S, giving 54.

Filtering on the obvious metadata field would have silently included 36
eukaryotic runs.

`trimLeft 0/0`, `truncLen 240/200`.

### PRJNA507738

`trimLeft 0/0`, `truncLen 240/200`. Chlorine and source-water metadata are kept
in the manifest rather than the workflow.

### Applied to all projects

ASV length filter 250–256 bp, applied after chimera removal. The V4 amplicon has
a narrow expected length; sequences outside this window are overwhelmingly
artefacts.

`seed 42` in `learnErrors` so error models are reproducible between runs.

## Attribution

The base workflow is derived from **IWC `dada2_paired` 0.4**, by
**Matthias Bernt** (UFZ Leipzig, ORCID
[0000-0003-3763-0797](https://orcid.org/0000-0003-3763-0797)), MIT licensed.
Modifications here are the exposed trimming parameters, the per-project
instances, and the read-tracking step.

## What is not here

Deliberately excluded:

- **Raw and intermediate sequence data.** Around 112 GB. Fetch from ENA/SRA by
  the accessions above.
- **ASV tables, taxonomy assignments, diversity results and figures.** These
  belong to ongoing thesis work that has not been published yet.

This repository documents how the analysis was built, not what it found.

## Licence

MIT, following the upstream IWC workflow, which is also MIT licensed
(Copyright (c) Matthias Bernt / UFZ Leipzig). See `LICENSE`.
