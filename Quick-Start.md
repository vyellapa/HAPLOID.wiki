# Quick Start

From one BAM to a PDF report in four steps. You need Docker and the image installed ([Installation](Installation)).
On an HPC cluster with Singularity / Apptainer, follow **[Singularity](Singularity)** instead.

## 1. Check your BAM

HAPLOID needs a BAM that is:

- aligned to **hg38**, with `chr`-prefixed chromosome names (`chr1`, `chr2`, ...);
- **indexed** (a `.bam.bai` or `.bai` file next to it; create one with `samtools index sample.bam`);
- low-pass whole-genome sequencing, about 1-2x.

HAPLOID checks all of this before it starts and stops with a clear message if something is wrong.

## 2. Make an output folder

```bash
mkdir -p results
```

Everything HAPLOID writes goes here. If a run is interrupted, rerun the same command: finished steps are skipped.

## 3. Run

Replace `/path/to/bams` with the folder that holds your BAM, and `S1.bam` with its file name:

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" \
  -v /path/to/bams:/data:ro \
  -e CORES=8 \
  vyellapa/haploid:full run --bam /data/S1.bam
```

What the parts mean:

| Part | Meaning |
|---|---|
| `-v "$PWD/results:/out"` | your output folder appears inside the container as `/out` |
| `-v /path/to/bams:/data:ro` | your BAM folder appears as `/data` (read-only) |
| `--bam /data/S1.bam` | the BAM, given by its path **inside** the container |
| `--user "$(id -u):$(id -g)"` | output files are owned by you, not by root |
| `-e CORES=8` | cores to use |

On Windows (PowerShell) use `-v ${PWD}/results:/out` and leave out `--user`.

**Already have depth results** (`*correctedDepth.txt`, `*params.txt`, `*seg.txt` at 500 kb bins)? Add `--ichor` with
the folder that holds them, and HAPLOID uses them instead of recomputing depth:

```bash
  vyellapa/haploid:full run --bam /data/S1.bam --ichor /data/S1_ichor
```

**How long:** about 30 minutes per sample with 8 cores on a typical workstation. Phasing takes most of that time.
Emulation on Apple Silicon is slower.

## 4. Look at the results

```
results/
├── final/
│   ├── report.pdf      <- start here: a summary table, then one page per sample
│   ├── summary.tsv     <- one row per sample: detection, tumor fraction, ploidy, ctDNA fraction, QC
│   ├── segments.tsv    <- every segment: logR, BAF (bins, HMM, fit), major/minor/total copy number, call
│   ├── events.tsv      <- one row per LOH / gain / loss / imbalance event
│   └── plots/          <- the per-sample figures as PNG
├── work/               <- intermediate files (resumable)
└── logs/               <- one log per sample and step
```

Each sample's page in `report.pdf` shows:

1. **read depth** (logR) across the genome, with the depth HMM's segments;
2. the **phased B-allele fraction**: a split away from 0.5 means the two parental copies are unequal;
3. the **fitted copy-number profile**: total copy number (black), minor-allele copy number (red), and called events
   shaded (gain, loss, copy-neutral LOH).

Next: what the numbers mean, in **[Interpreting Results](Interpreting-Results)**; several samples, HPC and more options
in **[Usage](Usage)**.
