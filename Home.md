# HAPLOID

**HAPlotype-aware LOH and Imbalance Detection in cfDNA**: loss of heterozygosity (LOH), allele-specific copy number
and tumor fraction from tumor-only, low-pass whole-genome sequencing (~1-2x) of cell-free DNA. No matched normal needed.

> **New here?** Go to **[Quick Start](Quick-Start)**: with Docker installed, one command takes an indexed hg38 BAM to a
> PDF report.

## What HAPLOID gives you

For each sample:

| | |
|---|---|
| **Tumor detection** | is tumor DNA present (a log-likelihood score against an all-normal genome) |
| **Tumor fraction and ploidy** | with a 95% interval, plus the ctDNA fraction (the tumor share of the cfDNA) |
| **Events** | LOH (including copy-neutral LOH), gains, losses and allelic imbalance, with coordinates |
| **Plots and a PDF** | read depth, phased B-allele fraction and the fitted copy-number profile, one page per sample |

It works with plasma, CSF and other cfDNA sources. It computes read depth and a depth-only copy-number estimate itself,
or uses depth results you already have.

## How it works

At 1-2x coverage a heterozygous SNP is covered by one or two reads, too few to see allelic imbalance. HAPLOID imputes
and phases each sample's germline genotypes against the 1000 Genomes reference panel, then adds up the reads
of each parental haplotype across thousands of heterozygous sites. That haplotype-level B-allele fraction is fitted
jointly with read depth to give the major and minor copy number of every segment. This includes events that depth
alone cannot see (copy-neutral LOH) or cannot tell apart (a loss vs. a genome-doubled state).

![HAPLOID overview](https://raw.githubusercontent.com/vyellapa/HAPLOID/main/docs/haploid-overview.png)

**a** At 1-2x, each heterozygous SNP has only 0-2 reads. **b** Genotypes are imputed and phased against the 1000 Genomes panel, and reads are summed per haplotype in 500 kb bins. **c** Read depth and the haplotype B-allele fraction are segmented; copy-neutral LOH changes only the BAF. **d** Tumor fraction and ploidy are fitted jointly to both tracks, giving the major and minor copy number of every segment. **e** Per-sample results. Step-by-step flowchart: [Usage, How it works](Usage#how-it-works).

## Wiki pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Docker, Singularity/Apptainer on HPC, building from source |
| [Quick Start](Quick-Start) | your first run, step by step |
| [Usage](Usage) | many samples, existing depth results, options |
| [Singularity](Singularity) | pulling and running on HPC clusters, SLURM jobs |
| [Healthy Controls](Healthy-Controls) | building your own panel of normals and bin mask (optional) |
| [Output](Output) | every output file and column |
| [Interpreting Results](Interpreting-Results) | detection, tumor fraction vs. ctDNA fraction, ploidy, QC flags |
| [Advanced](Advanced) | cohort second pass, refitting with known purity/ploidy, settings |
| [FAQ](FAQ) | common questions and error messages |

## Requirements at a glance

- Input: an **indexed BAM aligned to hg38** with `chr`-prefixed names (`chr1`, `chr2`, ...). Low-pass WGS, ~1-2x.
- Docker (Linux, macOS or Windows) or Apptainer/Singularity (HPC). The image is `linux/amd64`, ~15 GB.
- About 350 MB of working space per sample.

## Citation

A manuscript is in preparation. Until then, please cite this repository (https://github.com/vyellapa/HAPLOID) and the
software and data listed under [Third-party software and data](#third-party-software-and-data).

## Contact

Questions, bugs and feature requests: [GitHub Issues](https://github.com/vyellapa/HAPLOID/issues).

## License

HAPLOID is MIT-licensed.

## Third-party software and data

HAPLOID builds on the following; please cite them when you use it. The container includes them, with the sources of
the GPL-3 components in `/opt/src` inside the image.

| Used for | Software / data | Reference | License |
|---|---|---|---|
| depth bins, depth HMM, panel of normals | ichorCNA, HMMcopy | Adalsteinsson VA, Ha G, Freeman SS, et al. Nat Commun 2017 | GPL-3 |
| imputation and phasing | GLIMPSE2 | Rubinacci S, et al. Nat Genet 2023 | MIT |
| ASPCF segmentation | ASCAT | Van Loo P, et al. PNAS 2010 | GPL-3 |
| CBS segmentation | DNAcopy | Olshen AB, et al. Biostatistics 2004 | GPL (>= 2) |
| reads and variants | samtools, htslib, bcftools | Danecek P, et al. GigaScience 2021 | MIT (samtools, htslib), GPL (bcftools) |
| panel liftover to hg38 | UCSC liftOver | Kent WJ, et al. Genome Res 2002 | UCSC license (genome.ucsc.edu/license) |
| reference panel | 1000 Genomes Project phase 3 | 1000 Genomes Project Consortium, Nature 2015 | open |
| region exclusions | GIAB genome stratifications; UCSC hg38 gap, centromere and alternate-locus tables; ENCODE blacklist v2 | Amemiya HM, et al. Sci Rep 2019 (blacklist) | public domain (GIAB), free use (UCSC), GPL-3 (blacklist) |
