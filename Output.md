# Output

```
results/
├── final/                 the results of this run
│   ├── report.pdf
│   ├── summary.tsv
│   ├── events.tsv
│   └── plots/
├── controls/              only after the 'controls' command
├── work/                  intermediate files (resumable; safe to delete when you are done)
└── logs/
```

## `final/report.pdf`

A summary table (detection, TF with its 95% interval, ploidy, ctDNA fraction, ichorCNA TF/ploidy and whether those
results were supplied or computed, QC flags, and the list of events by chromosome), then one page per sample:

| Panel | Shows |
|---|---|
| **depth** | 500 kb read-depth bins (grey), ichorCNA segments (red), HAPLOID's fitted depth (blue) |
| **alleles** | phased B-allele fraction per bin (grey), segment imbalance (orange), fitted value (blue) |
| **joint fit** | total copy number (black), minor-allele copy number (red); called events shaded: gain (orange), loss (blue), copy-neutral LOH (teal) |

The joint-fit panel's title gives TF, ploidy, ctDNA fraction and the number of passing calls.

## `final/summary.tsv`

One row per sample.

**Detection and fit**

| Column | Meaning |
|---|---|
| `sample` | sample name |
| `tumor_detected` | True when `tumor_llr` is at least 20 |
| `tumor_llr` | log-likelihood of the best tumor fit over an all-normal genome |
| `TF` | tumor (cell) fraction; empty when not detected |
| `TF_lo`, `TF_hi` | 95% interval (segment bootstrap) |
| `TF_uncertain` | True when the interval is wider than 0.2 |
| `ctDNA_fraction` | tumor share of the cfDNA, with `ctDNA_lo`, `ctDNA_hi` |
| `ploidy` | average tumor copy number |
| `ambiguous` | True when a solution at another ploidy fits almost as well (within 10 log-likelihood units) |
| `dLL_other_ploidy` | how much worse the best other-ploidy solution fits (more negative = clearer) |
| `tf_basis` | which fit the numbers come from (see [Interpreting Results](Interpreting-Results)) |
| `constraints`, `dLL_constraint` | for refits with fixed values: the values, and how much worse the data fit under them |

**Events**

| Column | Meaning |
|---|---|
| `events_from` | the segmentation the events come from (`cbs_union`, or `arms` at low TF) |
| `n_loh`, `n_gain`, `n_loss`, `n_focal` | number of events of each type; focal = 1-5 Mb |
| `loh_mb`, `cnloh_mb` | Mb of the genome in LOH, and in copy-neutral LOH |

**ichorCNA**

| Column | Meaning |
|---|---|
| `ichor_TF`, `ichor_ploidy` | ichorCNA's estimates, for comparison |
| `ichorCNA_source` | `supplied (folder)`, `computed`, or `computed with panel of normals (...)` |

**QC**

| Column | Meaning |
|---|---|
| `depth_source` | where the depth came from (ichorCNA) |
| `dup_rate` | duplicate read fraction |
| `unique_reads_M` | unique reads, millions |
| `baf_bins` | 500 kb bins with phased allele information |
| `hap_reads_per_bin` | haplotype-informative reads per bin |
| `allele_qc` | `ok`, or `low` when there are fewer than 2000 BAF bins |
| `fit_flag` | `uniform_imbalance`: possible contamination (see [Interpreting Results](Interpreting-Results)) |

## `final/events.tsv`

One row per event (merged adjacent segments with the same call):

| Column | Meaning |
|---|---|
| `sample`, `mode` | sample, and the segmentation (`cbs_union` or `arms`) |
| `chrom`, `start`, `end`, `mb` | location (hg38) and size |
| `type` | `LOH` (minor copy number 0: deletion LOH or copy-neutral LOH), `gain`, `loss`, or `imbalance` (unequal parental copies with total copy number at the baseline, e.g. 3:1 in a tetraploid genome) |
| `focal` | True for 1-5 Mb events, which need strong evidence in both depth and alleles |

## `final/plots/`

- `cna_<sample>.png`: the report page.
- `cna_compare_<sample>.png`: a larger figure that also shows the arm-level and ASCAT fits.

## `work/` (selected)

| Path | Content |
|---|---|
| `work/cohort_summary.tsv`, `work/cohort_events.tsv` | the tables for **every** sample run in this output folder |
| `work/joint_modes/<mode>/<sample>.joint_segments.tsv` | per segment: depth, phased imbalance, fitted state, evidence, call/filter |
| `work/joint_modes/<mode>/<sample>.joint_summary.tsv` | per fit: TF, ploidy, alternative solutions |
| `work/inputs/<sample>_500k/` | the BAM link and ichorCNA files used |
| `work/done/` | step markers (for resuming) |

`work/` takes about 350 MB per sample and can be deleted once you have `final/`; deleting it means a rerun starts from
scratch.
