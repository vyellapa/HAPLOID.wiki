# Interpreting Results

## 1. Is there tumor DNA?

`tumor_detected` is True when `tumor_llr` is at least 20. `tumor_llr` measures how much better a tumor model
(arm-level copy-number and allelic changes at some tumor fraction) explains the sample than an all-normal genome.

- Values near the threshold (about 15-30) are borderline. Small changes in input or settings can flip them.
- The threshold is a default. **Calibrate it on your own data**, e.g. from the score distribution in clinically negative
  samples, and change it with `-e HAPLOID_TUMOR_LLR_MIN=...`.

## 2. Tumor fraction vs. ctDNA fraction

- `TF` is the fraction of **cells** contributing DNA that are tumor cells.
- `ctDNA_fraction` is the tumor share of the **DNA**: TF x ploidy / (TF x ploidy + 2(1 - TF)).

A tumor with more copies of its genome contributes more DNA per cell, so ctDNA fraction is at least TF for ploidy above
2. The depth-only estimate (`ichor_TF`) is closer to the ctDNA fraction.

**Interval.** `TF_lo` to `TF_hi` is a 95% bootstrap interval over segments: how much the estimate depends on which
events drive it. `TF_uncertain` = True (interval wider than 0.2) usually means two readings fit about equally well,
for example a diploid tumor with a subclone vs. a genome-doubled one. In that case, report the interval or the ctDNA
fraction, which is more stable.

**Very low TF.** Below 0.10, events are taken from the arm-level fit (`events_from = arms`), because finer segments
carry too little signal. TF is capped at 1.00: read 1.00 as "about 0.95 or more".

## 3. Ploidy

Ploidy is only weakly identifiable from cfDNA. A flat genome-doubled profile (2:2 everywhere) looks like a flat diploid
one (1:1). HAPLOID reports:

- `ambiguous` = True when a solution at another ploidy fits within 10 log-likelihood units;
- `dLL_other_ploidy`: how much worse that alternative is.

**Ploidy check.** When HAPLOID's ploidy differs from the depth-only estimate (`ichor_ploidy`) by more than 0.5, the
sample is refitted with the ploidy held at that value. The refit is reported only if the data do not reject it (it fits at most 10
log-likelihood units worse). `tf_basis` says which fit was used and why, e.g. `cbs_union, depth-HMM ploidy rejected
(dLL_constraint -320)`.

If tissue ploidy, purity or a DNA index is known, fix it with a constrained refit ([Advanced](Advanced)).

## 4. Events

| Type | Meaning | Visible in |
|---|---|---|
| `gain`, `loss` | total copy number above or below the genome's baseline | depth and alleles |
| `LOH` | one parental copy lost (minor copy number 0); copy-neutral LOH is LOH with no change in total copy number | alleles (copy-neutral LOH: alleles only) |
| `imbalance` | unequal parental copies at baseline total copy number (e.g. 3:1 when the baseline is 4) | alleles |

**Focal events** (1-5 Mb) are tested only after the fit and kept only with strong evidence in both depth and alleles.

**Germline copy-number variants.** Without a matched normal, an inherited copy-number change looks like a clonal
tumor event at full level. A large event at exactly clonal level that recurs unchanged in every sample from one person
should be checked against a germline sample.

## 5. QC flags

| Flag | Meaning | What to do |
|---|---|---|
| `allele_qc = low` | fewer than 2000 bins with allele information, usually from very high duplicate rates in low-input libraries | the fit is close to depth-only; "no LOH" is not a negative result |
| `fit_flag = uniform_imbalance` | the whole genome in one non-diploid allelic state with flat depth | usually a mixture of two people's DNA or noisy allele counts, not tumor; check for contamination or sample swaps |
| high `dup_rate`, low `unique_reads_M` | few unique molecules | interpret LOH and low-TF results with care |

## 6. A checklist for each sample

1. Open its page in `report.pdf`. Do the depth and allele tracks visibly support the called events?
2. Compare `TF` / `ctDNA_fraction` with `ichor_TF`. Large differences usually come with `ambiguous` or `TF_uncertain`.
3. Check `allele_qc` and `fit_flag`.
4. For borderline detection (`tumor_llr` near 20), confirm with another assay or a repeat sample.
