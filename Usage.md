# Usage

All examples use Docker. For Apptainer, see [Running on an HPC cluster](#running-on-an-hpc-cluster-slurm). The pattern
is always:

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/data:/data:ro \
  vyellapa/haploid:full COMMAND [options]
```

Paths after the image name are paths **inside** the container (`/data/...`, `/out/...`).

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
| `--ichor DIR` | existing ichorCNA results for the preceding `--bam` |
| `--sheet FILE` | a sample sheet instead of `--bam` (below) |
| `--controls DIR` | your own healthy-control folder ([Healthy Controls](Healthy-Controls)) |

Sample names may contain letters, digits, `.`, `_` and `-`.

## Several samples

Repeat `--bam`:

```bash
... vyellapa/haploid:full run --bam /data/S1.bam --bam /data/S2.bam --bam /data/S3.bam
```

Or use a **sample sheet**, a tab-separated file with a header line. `ichor` is optional; leave it empty for samples
without ichorCNA results:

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

## Existing ichorCNA results

`--ichor DIR` points to a folder with that sample's ichorCNA output files:

- `*correctedDepth.txt`, `*params.txt` and `*seg.txt` (with or without the `_Y` suffix);
- the folder may hold several samples' files; they are matched by the sample name at the start of the file name;
- **500 kb bins only**, because every later step is built on them. With other bin sizes, ichorCNA is run again at
  500 kb and the summary says so.

The `ichorCNA_source` column in `summary.tsv` records for each sample whether ichorCNA results were supplied or computed.

## Running on an HPC cluster (SLURM)

Convert the image once ([Installation](Installation#apptainer--singularity-hpc)), then submit one job per sample, each
with **its own results folder** (runs that share an output folder must not run at the same time). A template job
script, `haploid.sbatch`:

```bash
#!/bin/bash
#SBATCH --job-name=haploid
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --array=1-10                 # one task per line of bams.txt
set -euo pipefail
module load apptainer               # or singularity
BAM=$(sed -n "${SLURM_ARRAY_TASK_ID}p" bams.txt)            # one BAM path per line
S=$(basename "$BAM" .bam)
OUT=/scratch/$USER/haploid_results/$S; mkdir -p "$OUT"
apptainer run --env CORES=$SLURM_CPUS_PER_TASK \
  --bind "$OUT":/out --bind "$(dirname "$BAM")":/data \
  /path/to/haploid_full.sif run --bam "/data/$S.bam"
```

```bash
ls /path/to/bams/*.bam > bams.txt
sbatch --array=1-$(wc -l < bams.txt) haploid.sbatch
```

The memory and time limits are starting points; adjust them to your data. When all tasks are done, combine the
per-sample tables:

```bash
cd /scratch/$USER/haploid_results
f=(*/final/summary.tsv); { head -1 "${f[0]}"; for x in "${f[@]}"; do tail -n +2 "$x"; done; } > all_summary.tsv
f=(*/final/events.tsv);  { head -1 "${f[0]}"; for x in "${f[@]}"; do tail -n +2 "$x"; done; } > all_events.tsv
```

Alternatively, run a whole sample sheet in one larger job (`--sheet`, `--env JOBS=4`), which writes one combined
`final/` folder.

## Settings (environment variables)

Pass them with `-e NAME=value` (Docker) or `--env NAME=value` (Apptainer).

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
