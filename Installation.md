# Installation

HAPLOID is distributed as a container, so there is nothing to compile and no reference data to download separately.
Pick the route that matches where you will run it.

| Where you run | Use | Image |
|---|---|---|
| Laptop or workstation (Linux, macOS, Windows) | [Docker](#docker) | `vyellapa/haploid:full` |
| HPC cluster | [Singularity / Apptainer](Singularity) | `vyellapa/haploid:full` |
| You manage the reference data yourself | [Base image](#base-image-bring-your-own-references) or [from source](#from-source-conda) | `vyellapa/haploid:latest` |

**Which image?** `full` contains everything: tools, hg38, the prepared 1000 Genomes phasing reference and region
exclusions (~15 GB). `latest` contains only the tools (~1 GB); you supply the references. Most users want `full`.

## Docker

1. Install Docker: [Docker Desktop](https://docs.docker.com/get-docker/) on macOS and Windows, or Docker Engine on Linux.
2. **macOS and Windows:** in Docker Desktop, *Settings > Resources*, give Docker:
   - **disk:** at least 40 GB (the image unpacks to ~15 GB, and pulling or updating it needs room for a second copy
     while it is replaced);
   - **CPUs and memory:** as many as you can spare.
3. **Apple Silicon (M1-M4) Macs:** the image is `linux/amd64`. Docker runs it through emulation (turn on *Use Rosetta
   for x86_64/amd64 emulation* under *Settings > General*). It works, but more slowly than on an Intel/AMD machine.
4. Download the image (~6 GB download, once):

   ```bash
   docker pull --platform linux/amd64 vyellapa/haploid:full
   ```

5. Check that it works:

   ```bash
   docker run --rm --platform linux/amd64 vyellapa/haploid:full check
   ```

   You should see:

   ```
   Python packages: OK
   R packages: OK
   Phasing tools: OK
   HAPLOID dependencies: OK
   ```

Next: **[Quick Start](Quick-Start)**.

## Apptainer / Singularity (HPC)

Most clusters do not allow Docker but provide Singularity (now also called Apptainer). Convert the image once into a
single `.sif` file (about 15 GB; put it on a project or scratch filesystem, not your home directory):

```bash
module load singularity        # or apptainer; the module name depends on your cluster
singularity pull haploid_full.sif docker://vyellapa/haploid:full
singularity run --cleanenv haploid_full.sif check
```

Running it, SLURM jobs and troubleshooting: **[Singularity](Singularity)**.

## Base image (bring your own references)

`vyellapa/haploid:latest` has the tools but no reference data. Use it if you already maintain the references or need
a different panel. Prepare `resources/` as described in
[resources/README.md](https://github.com/vyellapa/HAPLOID/blob/main/resources/README.md), then see the
[container guide](https://github.com/vyellapa/HAPLOID/blob/main/container/README.md) for the mounts.

## From source (conda)

For development, or to run without containers:

```bash
git clone https://github.com/vyellapa/HAPLOID.git
cd HAPLOID
conda env create -f environment.yml        # Python and R packages, read/variant tools
conda activate haploid
bash scripts/fetch_glimpse.sh              # static imputation/phasing binaries
```

Then install the depth HMM's R package (see *Third-party software and data* on [Home](Home); only needed if HAPLOID
should compute depth for you) and prepare `resources/` (see
[resources/README.md](https://github.com/vyellapa/HAPLOID/blob/main/resources/README.md); about an hour, mostly
preparing the 1000 Genomes panel). Runs use `scripts/run_bam.sh` (same options as the container's `run`) or
`scripts/run_cohort.sh` (see [Advanced](Advanced)).

## Updating

```bash
docker pull --platform linux/amd64 vyellapa/haploid:full                   # Docker
singularity pull --force haploid_full.sif docker://vyellapa/haploid:full  # Singularity / Apptainer
```

Finished samples are not re-run automatically after an update. Use a new output folder to rerun everything with the new
version.
