---
name: spatial-transcriptomics-dataset-subsampling
description: Use when benchmarking computational scalability of an SRT method — e.g.
  verifying a claim that runtime scales linearly with the number of spatial locations
  on datasets with thousands or more spots or beads.
when_to_use_negative:
- Goal is to identify spatially variable genes (SVGs) rather than to benchmark computational
  scalability — use the nnSVG SVG-detection workflow instead.
- Runtime depends on the number of genes and you change gene-filtering stringency
  across subsamples — timing comparisons become invalid unless filtering is held fixed.
- Input has fewer spatial locations than the smallest grid point, or the question
  is about detection accuracy/power rather than runtime scaling.
edam_topics:
- http://edamontology.org/topic_3308
tools:
- name: nnSVG
  role: 'Method under benchmark: run per-gene nearest-neighbor Gaussian process fitting
    on each subsampled dataset with n_threads = 1 to time runtime scaling'
  repo: https://bioconductor.org/packages/nnSVG
- name: STexampleData
  role: Provides the Visium_humanDLPFC example dataset used for spot-count downsampling
- name: SpatialExperiment
  role: Bioconductor container holding counts, spatial coordinates, and per-gene results
    (rowData incl. runtime column)
  repo: https://bioconductor.org/packages/SpatialExperiment
- name: BRISC
  role: Underlying algorithm used by nnSVG for nearest-neighbor Gaussian process model
    fitting and parameter estimation
- name: scran
  role: Normalization (computeLibraryFactors, logNormCounts), done here once on all
    the locations, before the subsamples are drawn
provenance:
  source_task_ids:
  - task_004
  source_papers:
  - doi: 10.1038/s41467-023-39748-z
    title: nnSVG for the scalable identification of spatially variable genes using
      nearest-neighbor Gaussian processes
  source_content_hash: sha256:2cdd4e66ef40f53b5456a2b8724ec2e5355dc660d563121c66c44e20155f3e41
schema_version: 0.2.0
metadata:
  license_tier: open
  tools:
  - BRISC
  - Bioconductor
  - STexampleData
  - SpatialExperiment
  - nnSVG
  - scran
  edam_operation: null
  edam_topics:
  - http://edamontology.org/topic_3308
  provenance_tier: literature
license: CC-BY-4.0
triage_status: promoted
yes_rate: 0.9166666666666666
n_claims: 12
---

# spatial-transcriptomics-dataset-subsampling

## Summary

Benchmarking skill that measures how the runtime of a spatially-resolved transcriptomics method (e.g. nnSVG) scales with the number of spatial locations by running it on downsampled Visium human DLPFC and Slide-seqV2 mouse HPC data and fitting runtime-vs-locations curves.

## When to use

Use when benchmarking computational scalability of an SRT method — e.g. verifying a claim that runtime scales linearly with the number of spatial locations on datasets with thousands or more spots or beads.

## When NOT to use

- Goal is to identify spatially variable genes (SVGs) rather than to benchmark computational scalability — use the nnSVG SVG-detection workflow instead.
- Runtime depends on the number of genes and you change gene-filtering stringency across subsamples — timing comparisons become invalid unless filtering is held fixed.
- Input has fewer spatial locations than the smallest grid point, or the question is about detection accuracy/power rather than runtime scaling.

## Inputs

- Visium human DLPFC spatial transcriptomics dataset (SpatialExperiment object, e.g. Visium_humanDLPFC() from STexampleData, 33538 genes × 4992 spots)
- Slide-seqV2 mouse hippocampus (HPC) spatial transcriptomics dataset (up to 53208 beads)
- Numeric matrix of normalized log-transformed counts (logcounts) and numeric matrix of spatial coordinates per subsample

## Outputs

- Timing table of elapsed runtime per subsample size and repetition (per gene, per platform)
- Runtime-versus-number-of-spatial-locations plot (reproducing Fig. 3a-b) showing the scaling trend for Visium and Slide-seqV2
- Fitted runtime-vs-locations curve supporting or refuting a linear scaling claim

## How to apply

Load the Visium human dorsolateral prefrontal cortex (DLPFC) dataset (e.g. Visium_humanDLPFC from STexampleData: 33538 genes × 4992 spots, 3639 over-tissue spots) and subsample it across a grid of spot counts (n = 200 to 3639); similarly subsample the Slide-seqV2 mouse hippocampus dataset across a grid of bead counts (n = 1000 to 53208). The study draws these subsamples without quality control or filtering of the locations: the largest size is every spot over the tissue for Visium and every bead for Slide-seqV2, low-quality and unannotated ones included. It times a single gene, 10 times at each size, on a single processor core, so a filter on low-expressed genes plays no part in this test. Compute logcounts with scran (computeLibraryFactors + logNormCounts) once on all the locations, then draw the subsamples; the article does not say in which order it did this. Take one gene, the same at every size: check that it is found once, and that its logcounts still vary in each subsample. Fit the nearest-neighbor Gaussian process of that gene on each subsample. Record elapsed runtime for each subsample size and repetition into a timing table, then plot runtime versus number of spatial locations for both platforms and test how runtime grows with that number. The nnSVG paper reports a linear trend (Fig. 3a-b): it is a result to compare with, not a condition to meet. The study also times its whole datasets, which is another measurement: it keeps the annotated locations that pass quality control and filters the low-expressed genes. The thresholds it gives for its analyses differ by dataset: genes with at least 3 counts in at least 0.5% of locations for Visium human DLPFC, at least 1 count in at least 1% for Slide-seqV2 mouse HPC, at least 5 counts in at least 1% for ST mouse OB.

## Related tools

- **nnSVG** (Method under benchmark: run per-gene nearest-neighbor Gaussian process fitting on each subsampled dataset with n_threads = 1 to time runtime scaling) — https://bioconductor.org/packages/nnSVG
- **STexampleData** (Provides the Visium_humanDLPFC example dataset used for spot-count downsampling)
- **SpatialExperiment** (Bioconductor container holding counts, spatial coordinates, and per-gene results (rowData incl. runtime column)) — https://bioconductor.org/packages/SpatialExperiment
- **BRISC** (Underlying algorithm used by nnSVG for nearest-neighbor Gaussian process model fitting and parameter estimation)
- **scran** (Normalization (computeLibraryFactors, logNormCounts), done here once on all the locations, before the subsamples are drawn)

## Examples

```
# one size of the Visium grid. The gene, the order of the steps and what is timed are choices of this example, not of the article
set.seed(123); spe <- Visium_humanDLPFC(); spe <- spe[, colData(spe)$in_tissue == 1]; spe <- computeLibraryFactors(spe); spe <- logNormCounts(spe)
gene <- which(rowData(spe)$gene_name == "MOBP"); stopifnot(length(gene) == 1)
one <- spe[gene, sample(ncol(spe), 1000)]; stopifnot(var(as.numeric(logcounts(one))) > 0)
system.time(nnSVG(one, n_threads = 1))[["elapsed"]]  # the whole call; repeat 10 times at each size
```

## Evaluation signals

- The relation between runtime and number of locations is tested, not assumed: the fit is reported with its departures from a straight line. For comparison, the article reports a linear trend on both the Visium DLPFC and Slide-seqV2 HPC datasets (Fig. 3a-b).
- Timing is based on 10 repetitions at each size on a single processor core, and the spread of the repetitions is reported.
- What is timed is stated, and is the same at every size. The rowData 'runtime' column of nnSVG covers the BRISC estimation of a gene alone, not the ordering of the locations, computed before it. The article does not say which of the two its figure times.
- The same single gene is timed at every size, found once in the data and with logcounts that vary in each subsample, so that runtime differences reflect location count only.
- Subsample sizes span the stated grids (n = 200–3639 spots for Visium; n = 1000–53208 beads for Slide-seqV2).

## Limitations

- Transcriptome-wide runs on datasets with >=10,000 spatial locations still require runtimes of several hours, even with 10 processor cores on a high-performance compute cluster.
- Since runtime depends on the number of genes, more stringent gene filtering is required to reduce runtime — filtering must be fixed across subsamples for a fair scaling benchmark.
- Some small negative values in estimated LR statistics occur mainly for lower-ranked genes and are difficult to interpret (relevant if ranking quality is checked alongside timing).

## Evidence

- [intro] We demonstrate that our method scales linearly with the number of spatial locations, ensuring the method can be applied to datasets with thousands or more spatial locations.: "We demonstrate that our method scales linearly with the number of spatial locations, ensuring the method can be applied to datasets with thousands or more spatial locations."
- [readme] README overview: "The method scales linearly with the number of spatial locations and can be applied to datasets containing thousands or more spatial locations."
- [discussion] Computational cost caveat: "runtimes are on the order of several hours when using 10 processor cores on a high-performance compute cluster"
- [readme] Gene filtering threshold: [evidence span withheld — anchor status: external_doc]
- [discussion] Filtering affects runtime: "Since runtime depends on the number of genes, this can be reduced with more stringent gene filtering"
