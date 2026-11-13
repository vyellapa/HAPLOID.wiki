# Singularity / Apptainer

For HPC clusters, where Docker is usually not available. Apptainer is the new name of Singularity; every command
below works with either: use `singularity` or `apptainer`, whichever your cluster provides.

## 1. Pull the image (once)

The image becomes a single `.sif` file of about 15 GB. Put it on a project or scratch filesystem, not in your home
directory.

```bash
module load singularity             # or: module load apptainer (the module name depends on your cluster)
cd /path/to/project
singularity pull haploid_full.sif docker://vyellapa/haploid:full
singularity run --cleanenv haploid_full.sif check
```

`check` should end with `HAPLOID dependencies: OK`.

If the pull fails with *no space left on device*, the cache or temporary folder (in your home or `/tmp` by default) is
too small. Point them at scratch space and pull again:

```bash
export SINGULARITY_CACHEDIR=/scratch/$USER/sif_cache SINGULARITY_TMPDIR=/scratch/$USER/sif_tmp
export APPTAINER_CACHEDIR=$SINGULARITY_CACHEDIR APPTAINER_TMPDIR=$SINGULARITY_TMPDIR
mkdir -p "$SINGULARITY_CACHEDIR" "$SINGULARITY_TMPDIR"
```

## 2. Run all steps on a BAM

```bash
mkdir -p results
singularity run --cleanenv --no-home --env CORES=8 \
  --bind "$PWD/results":/out \
  --bind /path/to/bams:/data:ro \
  haploid_full.sif run --bam /data/S1.bam
```

This runs every step: duplicate marking, read depth and the depth HMM, genotype likelihoods, imputation and phasing,
haplotype counts, segmentation, the joint fit, the ploidy check, plots and the report.

| Part | Meaning |
|---|---|
| `--cleanenv` | do not pass your shell's environment (conda, modules, `PYTHONPATH`, `R_LIBS`...) into the container |
| `--no-home` | do not mount your home directory, so personal R or Python packages there cannot interfere |
| `--env CORES=8` | cores to use; on older Singularity (before 3.6) use `export SINGULARITYENV_CORES=8` instead |
| `--bind "$PWD/results":/out` | results are written to `results/` (must exist and be writable) |
| `--bind /path/to/bams:/data:ro` | your BAM folder, read-only, seen inside as `/data` |
| `run --bam /data/S1.bam` | the BAM's path **inside** the container |

**Variations** (only the part after `haploid_full.sif` changes):

```bash
haploid_full.sif run --bam /data/S1.bam --ichor /data/S1_ichor    # reuse existing 500 kb depth results
haploid_full.sif run --bam /data/S1.bam --bam /data/S2.bam        # several samples
haploid_full.sif run --sheet /data/samples.tsv                    # sample sheet (see Usage)
haploid_full.sif run --controls /out/controls --bam /data/S1.bam  # your own healthy controls (see Healthy Controls)
```

For several samples at once, add `--env JOBS=3` (3 samples x `CORES` cores each).

A run that stops part-way (time limit, node failure) continues where it left off: run the same command with the same
`results` folder.

## 3. Results

```
results/
├── final/
│   ├── report.pdf      summary table, then one page per sample (depth, B-allele fraction, copy-number profile)
│   ├── summary.tsv     one row per sample: detection, tumor fraction (95% interval), ploidy, ctDNA fraction, QC
│   ├── segments.tsv    every segment: logR, BAF (bins, HMM, fit), major/minor/total copy number, call
│   ├── events.tsv      LOH, gains, losses and allelic imbalance, merged into events
│   └── plots/          cna_<sample>.png (report page), cna_compare_<sample>.png (all fits)
├── work/               intermediate files (about 350 MB per sample; delete when done)
└── logs/               per-sample logs
```

Column descriptions: [Output](Output). What the numbers mean: [Interpreting Results](Interpreting-Results).

## 4. As a SLURM job

One sample per array task, each with its own results folder:

```bash
#!/bin/bash
#SBATCH --job-name=haploid
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
set -euo pipefail
module load singularity             # or apptainer
BAM=$(sed -n "${SLURM_ARRAY_TASK_ID}p" bams.txt)            # one BAM path per line
S=$(basename "$BAM" .bam)
OUT=/scratch/$USER/haploid_results/$S; mkdir -p "$OUT"
singularity run --cleanenv --no-home --env CORES=$SLURM_CPUS_PER_TASK \
  --bind "$OUT":/out --bind "$(dirname "$BAM")":/data:ro \
  /path/to/project/haploid_full.sif run --bam "/data/$S.bam"
```

```bash
ls /path/to/bams/*.bam > bams.txt
sbatch --array=1-$(wc -l < bams.txt) haploid.sbatch
```

Combine the per-sample tables afterwards:

```bash
cd /scratch/$USER/haploid_results
for t in summary segments events; do
  f=(*/final/$t.tsv); { head -1 "${f[0]}"; for x in "${f[@]}"; do tail -n +2 "$x"; done; } > all_$t.tsv
done
```

The memory and time limits are starting points; adjust them to your data.

## Troubleshooting

| Message | Fix |
|---|---|
| `mount a writable folder at /out` | the `--bind ...:/out` folder is missing or not writable; create it with `mkdir -p` |
| `BAM not found` | the path after `--bam` must be the path inside the container (`/data/...`), and its folder must be bound |
| `unknown option --env` | older Singularity: drop `--env CORES=8` and run `export SINGULARITYENV_CORES=8` first |
| Python or R import errors | add `--cleanenv --no-home` (host packages leaking in) |
| `no space left on device` during pull | see step 1 |
