# FAQ

## Input

**Which BAMs work?** Low-pass whole-genome sequencing (developed at about 1-2x) aligned to hg38, with `chr`-prefixed
names, and indexed. HAPLOID checks the chromosome names and lengths against its hg38 before starting.

**My BAM is aligned to hg19/GRCh37, or uses `1` instead of `chr1`.** It is not supported. Realign to hg38. A BAM aligned
to an hg38 with or without `_alt` contigs is fine.

**CRAM?** Convert first: `samtools view -b -T ref.fa -o sample.bam sample.cram && samtools index sample.bam`.

**Targeted panels or exomes?** No. HAPLOID needs genome-wide coverage.

**Do I need a matched normal?** No. HAPLOID is designed for tumor-only cfDNA.

**Sex chromosomes?** The analysis covers chr1-22. chrX and chrY are not fitted.

## Errors

**`BAM not indexed`**: run `samtools index sample.bam`.

**`lengths differ from the reference` / `missing chr1-22`**: the BAM is not aligned to hg38 with `chr` names (see
above).

**`mount a writable folder at /out`**: the output folder is missing from the command, or you cannot write to it. Add
`-v "$PWD/results:/out"`, and check that the folder exists and is yours.

**`Permission denied` writing results**: add `--user "$(id -u):$(id -g)"` (Linux/macOS).

**`no space left on device` (Docker Desktop)**: increase Docker's disk under *Settings > Resources*, or free space with
`docker system prune` (removes stopped containers, unused networks, dangling images and build cache).

**A sample failed**: the console names the failed step. Details are in `results/logs/samples/<sample>.log`. Rerun the
same command after fixing the cause; finished steps are skipped.

**`depth HMM failed`**: see `results/logs/<sample>.depth.log`. The most common causes are very few reads or a BAM that is
not hg38.

## Runtime and resources

**How long does a sample take?** About 30 minutes with 8 cores on a typical workstation; phasing takes most of it.
Docker on Apple Silicon is slower (emulation).

**How much disk?** The image unpacks to about 15 GB. Each sample needs about 350 MB in `work/`, which can be deleted after
the run.

**Can I run many samples at once?** Yes: `-e JOBS=4 -e CORES=4`, or one HPC job per sample ([Usage](Usage)).

## Results

**HAPLOID's tumor fraction differs from the depth-only estimate (`ichor_TF`).** Often expected. `TF` is a cell
fraction, while the depth-only estimate is closer to `ctDNA_fraction`. Large differences usually come with a different ploidy; see
[Interpreting Results](Interpreting-Results#3-ploidy).

**TF is 1.00.** It is capped at 1.00: read it as about 0.95 or more. A constitutional (germline) copy-number change can
also push a low-TF sample towards 1.0.

**No LOH was found. Does that mean there is none?** Only if `allele_qc` is `ok` and TF is high enough to see it. At low
TF, or with `allele_qc = low`, absence of LOH is not a negative result.

**Do I need healthy controls?** No. They can help ([Healthy Controls](Healthy-Controls)).

**Is any patient data in the container?** No. The image contains public reference data only: hg38, 1000 Genomes, GIAB
and UCSC region annotations, the ENCODE blacklist, and public hg38 GC-content and mappability tracks. It contains no panel
of normals or masks built from samples.

## Still stuck?

Open a [GitHub issue](https://github.com/vyellapa/HAPLOID/issues) with the command you ran, the error message, and the
relevant log from `results/logs/`. Do not attach patient data.
