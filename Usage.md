# Usage

All examples use Docker. For Singularity / Apptainer, see [Singularity](Singularity). The pattern
is always:

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/data:/data:ro \
  vyellapa/haploid:full COMMAND [options]
```

Paths after the image name are paths **inside** the container (`/data/...`, `/out/...`).

## How it works

```mermaid
flowchart LR
  A[BAM, hg38<br/>~1-2x cfDNA] --> B[read depth, 500 kb bins<br/>GC/mappability-corrected, HMM]
  A --> C[genotype likelihoods<br/>1000 Genomes SNPs]
  C --> D[imputation + phasing<br/>1000 Genomes panel]
  D --> E[reads per haplotype<br/>per 500 kb bin]
  B --> F[segmentation<br/>CBS / ASPCF]
  E --> F
  F --> G[joint fit<br/>tumor fraction, ploidy,<br/>allele-specific copy number]
  G --> H[ploidy check<br/>against the depth-only estimate]
  H --> I[summary, segments, events,<br/>plots, PDF report]
```

Each step's output is kept under `work/`, so an interrupted run continues where it stopped. The figure on
[Home](Home) shows the same steps with example data.

## Commands

| Command | What it does |
|---|---|
| `run` | the whole analysis, from BAMs to `final/` |
| `controls` | build your own panel of normals and bin mask from healthy controls ([Healthy Controls](Healthy-Controls)) |
| `check` | verify the installation (no data needed) |
| `--help` | list all commands, including the advanced ones ([Advanced](Advanced)) |

## `run` options

| Option | Meaning |
|---|---|
| `--bam FILE` | a sample BAM; repeat for several samples |
| `--sample NAME` | name for the preceding `--bam` (default: the file name without `.bam`) |
| `--ichor DIR` | existing depth results for the preceding `--bam` |
| `--sheet FILE` | a sample sheet instead of `--bam` (below) |
| `--controls DIR` | your own healthy-control folder ([Healthy Controls](Healthy-Controls)) |

Sample names may contain letters, digits, `.`, `_` and `-`.

## Several samples

Repeat `--bam`:

```bash
... vyellapa/haploid:full run --bam /data/S1.bam --bam /data/S2.bam --bam /data/S3.bam
```

Or use a **sample sheet**, a tab-separated file with a header line. `ichor` is optional; leave it empty for samples
without depth results:

```
sample	bam	ichor
S1	/data/bams/S1.bam	/data/ichor/S1
S2	/data/bams/S2.bam
```

```bash
... vyellapa/haploid:full run --sheet /data/samples.tsv
```

Samples run one after another. To run several at once, set `-e JOBS=3 -e CORES=4` (3 samples x 4 cores each); give
each sample at least 3 cores.

## Existing depth results

`--ichor DIR` points to a folder with that sample's depth results (from an earlier HAPLOID run, `work/inputs/<sample>_500k/`,
or the same depth HMM run elsewhere):

- `*correctedDepth.txt`, `*params.txt` and `*seg.txt` (with or without the `_Y` suffix);
- the folder may hold several samples' files; they are matched by the sample name at the start of the file name;
- **500 kb bins only**, because every later step is built on them. With other bin sizes, depth is recomputed at
  500 kb and the summary says so.

The `ichorCNA_source` column in `summary.tsv` records for each sample whether depth results were supplied or computed.

## Running on an HPC cluster (SLURM)

See **[Singularity](Singularity)**: pulling the image, the run command, a SLURM array script (one sample per task, each
with its own results folder; runs that share an output folder must not run at the same time) and how to combine the
per-sample tables. Alternatively, run a whole sample sheet in one larger job (`--sheet`, `--env JOBS=4`), which writes
one combined `final/` folder.

## Settings (environment variables)

Pass them with `-e NAME=value` (Docker) or `--env NAME=value` (Singularity / Apptainer).

| Variable | Default | Meaning |
|---|---|---|
| `CORES` | 4 | cores per sample |
| `JOBS` | 1 | samples run at the same time |
| `HAPLOID_TUMOR_LLR_MIN` | 20 | tumor detection threshold (see [Interpreting Results](Interpreting-Results)) |
| `HAPLOID_EVENT_MIN` | 10 | minimum evidence for an event call |
| `HAPLOID_PUBLIC_MASK` | 1 | 0 = do not mask bias-prone bins (not recommended) |

## Resuming and rerunning

- **Interrupted run:** run the same command again. Each finished step leaves a marker in `work/done/` and is skipped.
- **A failed sample:** the console names the step, and `logs/samples/<sample>.log` has the details. Fix the cause, then
  rerun.
- **Start a sample over:** delete its markers (`rm results/work/done/<sample>.*`), or use a new output folder.
