# Advanced

These commands work on an existing output folder. Mount it at `/out` exactly as for `run`.

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/bams:/data:ro vyellapa/haploid:full COMMAND ...
```

| Command | Use |
|---|---|
| `report` | rebuild `work/cohort_summary.tsv` / `cohort_events.tsv` for every sample in the folder |
| `refit SAMPLE ...` | redo bins, segmentation and fits from the existing phasing (minutes, no re-phasing); e.g. to apply a control mask to finished samples, add `-e HAPLOID_CONTROLS=/out/controls` |
| `constrain SAMPLE purity=... ploidy=...` | refit with known values (below) |
| `resolve` | rerun the ploidy check against the depth-only estimate for all samples |
| `bias` | cohort second pass (below) |
| `plot SAMPLE ...` | redraw plots |
| `exec COMMAND ...` | run any command inside the container, e.g. `exec bash` |

## Refitting with known purity or ploidy

If tissue purity, a DNA index, or a chromosome known to be unchanged is available:

```bash
... vyellapa/haploid:full constrain S1 purity=0.4-0.6 ploidy=2.2-2.7    # ranges, or single values
... vyellapa/haploid:full constrain S1 diploid=chr2,chr8p              # chromosomes / arms held at 1:1
... vyellapa/haploid:full constrain S1 clear                           # back to the free fit
```

The constrained fit is stored next to the free fit (which is kept). The summary reports it with `dLL_constraint`, how
much worse the data fit under the given values:

- about -10 or better: the values are consistent with the data;
- hundreds below zero: the data disagree with the values.

Tumor detection always uses the free fit.

## Cohort second pass

With 30 or more tumor-negative samples from the same lab and pipeline, HAPLOID can learn the remaining per-bin depth
bias of your data and a mask of bins too variable to use:

1. Run all samples (`run`).
2. `bias`: review the printed blocks and `work/cohort_bias.png`.
3. `refit` with all samples, then `report`.

This complements a [healthy-control](Healthy-Controls) mask and is most useful for large cohorts.

## Running the scripts directly

Outside the container, `scripts/run_bam.sh` takes the same options as `run`, and `scripts/run_cohort.sh` runs a folder
of BAMs laid out as `$BAM_DIR/<sample>_500k/<sample>.bam` (with that sample's depth results next to it). See the
[README](https://github.com/vyellapa/HAPLOID#readme) for the full list of scripts and settings.

## Building the images yourself

See the [container guide](https://github.com/vyellapa/HAPLOID/blob/main/container/README.md): build the base image
from the repository, then the full image from prepared resources with `container/bundle_resources.sh`. Behind a
TLS-inspecting proxy, pass its root certificate as a build secret:
`docker build --secret id=extra_ca,src=proxy_root.pem ...`.
