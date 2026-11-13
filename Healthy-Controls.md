# Healthy Controls (optional)

HAPLOID runs well without healthy controls. If you have them, you can build two references from them once and use them
for every run:

| File | Built with | Used for |
|---|---|---|
| `ichor_pon_median.rds` | median GC- and mappability-corrected depth of the controls, per 500 kb bin | each sample's read depth is normalised with this panel of normals |
| `control_bin_mask_500kb.tsv` | HAPLOID's `control_bin_mask.py` | 500 kb bins that misbehave in your controls are left out of the fit |

## Why bother

Every lab's library preparation, sequencer and aligner leave their own pattern of per-bin depth bias. A typical example
is reads in regions with alternate hg38 haplotypes (the MHC and others): some aligners give them mapping quality 0, so
they are filtered out and those regions look like deletions in everyone. Controls run through *your* pipeline show
exactly which bins are affected.

Without controls, HAPLOID masks a public set of bias-prone bins (hg38 alternate-haplotype loci and the 1% most GC-rich
bins). In our tests that gave the same tumor detection as a mask built from healthy controls.

## Requirements for the controls

- **Healthy people**, not tumor-free samples from cancer patients.
- **Processed exactly like your samples:** same library kit, same aligner, same hg38 (with or without `_alt` contigs),
  same read filtering. Controls processed differently add bias instead of removing it.
- **10 or more** recommended (3 is the minimum). With fewer, the panel and the "variable between people" part of the mask
  are noisy.
- Males and females can be mixed (see [below](#male-and-female-controls)).

## Build

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/controls:/controls:ro \
  vyellapa/haploid:full controls --bam /controls/C1.bam --bam /controls/C2.bam --bam /controls/C3.bam ...
```

| Option | Meaning |
|---|---|
| `--bam FILE` | a control BAM (indexed, hg38); repeat |
| `--wig FILE` | instead of a BAM: its read counts in 500 kb bins (wig format, reads with mapping quality >= 20) |
| `--list FILE` | a file with one BAM or wig path per line |
| `--out DIR` | output folder (default `/out/controls`) |

This takes a few minutes per control BAM (read counting) plus under a minute for the panel and mask. Output in
`results/controls/`:

```
controls/
├── ichor_pon_median.rds          the panel of normals (+ .txt)
├── control_bin_mask_500kb.tsv    masked bins, with the reason for each
├── pipeline_bias_500kb.tsv       per-bin median control depth (for reference)
├── controls.tsv                  the controls used, their chrY read fraction and inferred sex
├── control_bin_mask.log, ichor_pon.log
└── wigs/                         read counts per control
```

A bin is masked when it is **biased in controls** (median logR beyond +/-0.3, e.g. alignment loss) or **variable in
controls** (spread between people more than 3x the genome-wide typical spread, e.g. common germline copy-number
variants).

## Use

Add `--controls` to `run`:

```bash
docker run --rm --init --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/bams:/data:ro \
  vyellapa/haploid:full run --controls /out/controls --bam /data/S1.bam
```

- The controls' bin mask **replaces** the public mask (the log says `bin mask: healthy controls`).
- When HAPLOID computes the depth, it normalises it with the panel of normals; `ichorCNA_source` in `summary.tsv` says
  `computed with panel of normals`.
- Depth results you supply with `--ichor` are used as they are.
- The controls folder can live anywhere: mount it and give its path inside the container.
- **Switching masks:** samples that already finished keep their earlier fit. Use a new output folder, or `refit` them
  ([Advanced](Advanced)).

## Male and female controls

Mixed panels are fine.

- **chr1-22:** the bin mask and HAPLOID's fit use chr1-22 only, so sex does not matter. The depth-only tumor fraction
  and ploidy are also estimated from chr1-22.
- **chrX:** each control's chrX is centred when the panel is built, and male samples' chrX is adjusted when the depth
  is normalised.
- **chrY:** the panel's chrY value is a median over your controls, so the depth HMM's chrY segments depend on the mix of
  sexes. This affects only those chrY segments, not anything HAPLOID reports.

`controls.tsv` lists each control's chrY read fraction and inferred sex (male when at least 0.1% of reads are on chrY,
the same rule the depth HMM uses), and the command prints the male/female count.

## Sharing

The panel and mask are aggregate statistics of your controls, but treat them like the controls themselves: check your
data-use agreements before sharing them outside your group.
