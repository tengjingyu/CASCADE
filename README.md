# CASCADE — code package

Snapshot of the analysis and manuscript build for *CASCADE: separating ranking from
claiming in signature-reversal drug repurposing* (Jingyu Teng, Tiantian Shao, Jiaxin Zhao, Chuan Gan, Guiying Luo and Meng Xia, Guangxi University of Chinese Medicine).
Packed 2026-12-14 from git `07974e9`.

## Layout

```
package/     R package source (R/, man/, tests/, inst/, vignettes/, DESCRIPTION, NAMESPACE)
pipeline/    every work/*.R and work/*.py script, i.e. the analysis and build pipeline
results/     the small result tables the numbers in the manuscript come from
manuscript/  manuscript_v3.md, the five generated table fragments, and the six figures
```

Not included: `data/` (2.2 GB of GDSC/CCLE inputs), `results/benchmark/` (cached
L1000CDS2 responses, ~230 MB), and `package/docs/` (rendered pkgdown site).

## Where each number comes from

| Number in the paper | Produced by | Reads |
|---|---|---|
| carried 9/42, recall@10 7/42 (V0–V1) and 8/42 (V2–V4) | `pipeline/117_authoritative_match.R` | cached `instances.tsv` + `ablation.tsv` + `class_map.tsv` |
| same under whole-string matching: 7/42 and 6/42 | `pipeline/117_authoritative_match.R` (exact arm) | as above |
| Table 1/4 (42 pairs, V0/V2 ranks) | `pipeline/101_table4_42.R` | `results/pos42_truth_rank_atom.tsv` |
| Table 2 (instance–compound gap) | `pipeline/103_table1_42.R` | `classes.tsv` per signature |
| Table 3 (ladder, recall/precision, negatives claiming) | `pipeline/98_table3_42.R` | `ablation.tsv`, `headtohead42.tsv` |
| Table 5 (six decision rules) | `pipeline/97_table5_42.R` | `headtohead42.tsv` (built by `95_headtohead42.R`) |
| compound-level endpoint (2/42 drugs) | `pipeline/117_authoritative_match.R` | `instances.tsv` + manifest |
| Wilson CIs quoted in text and captions | `pipeline/100b_wilson.R` | — |
| Figure 5 | `pipeline/104_figs_42.R` | ladder metrics |
| docx | `pipeline/86_build_docx.py` then `87_docx_layout.py` | `manuscript_v3.md` + table fragments |

Every ground-truth comparison in the paper uses one rule: split the truth and each
returned `moa` field on commas, trim, lower-case, and require equality of one atom.
Whole-string matching is kept as a sensitivity analysis only. The package implements
the same rule in `ab_metrics()` / `ab_atom_hit()` (`package/R/ablation.R`).

## Running

The pipeline expects the project root at `D:/HCC_DRPS9_cmap` (absolute paths are
hard-coded in the scripts) and the cached query responses in `results/benchmark/`.
With those in place, from the project root:

```sh
Rscript work/117_authoritative_match.R      # the authoritative matching run
Rscript work/95_headtohead42.R              # rebuild claim/hit table for 102 queries
Rscript work/98_table3_42.R work/97_table5_42.R work/101_table4_42.R work/104_figs_42.R
python work/assemble_v3.py                  # manuscript_v3.md + table fragments -> draft
python work/md_to_html_cascade.py
python work/86_build_docx.py && python work/87_docx_layout.py
python work/106_submission_pack.py
```

Package tests (47 + 4 assertions):

```sh
cd package && Rscript -e 'library(testthat); library(data.table);
  for (f in list.files("R", full.names=TRUE)) source(f); test_dir("tests/testthat")'
```

## Key results (for orientation)

- target-decoy gate claims on 2/60 random signatures (3.3%, 0.9–11.4%) and 8/42
  positives (19.0%, 10.0–33.3%); Fisher p = 0.015, OR 6.7
- none of its 14 claims is the derivation class (0/14, 0–21.5%); nine are EGFR or MEK
- recall@10 8/42 = 0.190 (0.100–0.333) once the empirical null re-ranks; 7/42 before
- at most 9 correct class claims are attainable, because only 9 of 42 signatures have
  the derivation class anywhere in the returned 50
