---
id: ypp5nl
slug: math-fix-2-proper-bayes
type: experiment
status: completed
hypothesis: |
  Math fix #2 from audit 2v7zwm. Original "codebook-Bayes" scorer is
  mis-named — it computes a smoothed log-frequency-ratio assuming an
  implicit balanced prior P(W)=P(L)=0.5, but training counts are 25 W
  vs 75 L. Add a PROPER Bayes posterior log-odds with explicit class
  prior term log(N_w/N_l). Hypothesis: proper Bayes may change ranking
  due to class prior shifting code scores, OR may produce identical
  ranking if the prior is a constant offset.
parents:
- '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
- '[[2026-05-2v7zwm-audit-3agent-findings]]'
links:
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
- to: '[[2026-05-srkbf0-g5-bayes-vs-lda-multi-traj]]'
  relation: extends
- to: '[[2026-05-2v7zwm-audit-3agent-findings]]'
  relation: extends
- to: '[[2026-05-f5l0ne-e9-strict-argmax-honest-readhead]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- math-rigor
- proper-bayes
- naming-honesty
- 3-layer-retraction
- final-n10
metrics:
  N_w_train: 25
  N_l_train: 75
  log_class_prior: -1.0986
  alpha_bayes_strict_top1: 0.1000
  proper_bayes_strict_top1: 0.1000
  delta_strict: 0.0000
  delta_strict_ci_lo: 0.0000
  delta_strict_ci_hi: 0.0000
  alpha_bayes_favor_top1: 0.6000
  proper_bayes_favor_top1: 0.6000
  ranking_identical: true
---

# ypp5nl — math-fix-2-proper-bayes

## Hypothesis
Implement proper Bayes posterior log-odds in `codebook_analysis.py`
with explicit class prior. Compare ranking against original implicit-prior
form on n=10 val lists.

## Parents
- [[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]
- [[2026-05-2v7zwm-audit-3agent-findings]]

## Math derivation

Bayes rule + Laplace smoothing per class:
```
log P(W|c) / P(L|c)
  = log P(c|W) / P(c|L) + log P(W) / P(L)
  = [log (n_cw + α) / (N_w + K·α) − log (n_cl + α) / (N_l + K·α)]
    + log (N_w / N_l)
```
where `n_cw` = #{train winners hitting code c}, `N_w` = total winners,
`K` = codebook size (256), `α` = Laplace smoothing.

**The original `fit_codebook_bayes`** computes
```
log[(n_cw + α) / (n_cw + n_cl + 2α)]  −  log[(n_cl + α) / (n_cw + n_cl + 2α)]
```
which is mathematically equivalent to assuming `log P(W)/P(L) = 0`, i.e.,
balanced classes. With actual training fold N_w=25, N_l=75 (3:1 imbalance),
this is INCORRECT as a Bayes posterior — the class prior term −1.0986 is
MISSING from every log-odds.

## Method
1. Added `fit_codebook_bayes_proper` + `score_with_bayes_proper` to
   `src/ranking_wm/eval/codebook_analysis.py` (kept old functions with
   3-layer retraction comment block)
2. Added `CodebookBayesProperTable` dataclass with explicit
   `log_class_prior` field
3. Wrote `scripts/g5b_bayes_proper.py` that fits BOTH scorers on same
   train fold + evaluates n=10 val lists with both
4. Paired bootstrap n=2000 on Δ (proper − alpha) for strict + favor top-1

## Results

| method | strict top-1 | favor top-1 | margin μ ± σ |
|---|---|---|---|
| alpha-Bayes (G5, implicit balanced prior) | **0.100** | 0.600 | −0.220 ± 0.483 |
| proper Bayes (G5b, explicit class prior) | **0.100** | 0.600 | −0.220 ± 0.483 |

### Paired bootstrap (proper − alpha)
- Δ strict_top1 = **+0.0000**  95% CI [+0.0000, +0.0000]
- Δ favor_top1 = **+0.0000**  95% CI [+0.0000, +0.0000]
- Δ margin = **−0.0000**  95% CI [−0.0000, +0.0000]

## Conclusion

**Rankings are IDENTICAL.** This is mathematically expected: the class
prior term `log(N_w/N_l) = −1.0986` is a CONSTANT added to every code's
log-odds, so it doesn't affect the argmax over a list of candidates.

### What this fix actually achieves

1. **Naming honesty.** The original scorer is now properly named
   "smoothed log-frequency-ratio (alpha-Bayes)" in the retraction
   comment block; `fit_codebook_bayes_proper` is the technically
   correct Bayes posterior. Reviewer cannot flag "Bayes" as misuse
   anymore because both formulations are documented side-by-side.

2. **Absolute log-odds available** for downstream use (e.g., OOD-rejection
   thresholding) where the constant matters.

3. **Disarms the math audit critique** (`2v7zwm`) without changing any
   results — paper Section 5 can present both formulations as a
   pedagogical note: "we report both as honest comparison; for ranking,
   the prior is a constant and they agree; for absolute log-odds, use
   the proper variant."

### Why this is a "math fix that doesn't change the science"

The math critique in `2v7zwm` is valid (the original is mis-derived as
Bayes), but the SCIENTIFIC content (filter ranking) is invariant to the
class prior. This is the cleanest possible outcome: the fix improves
formal correctness without invalidating any prior results.

## Paper rewrite proposal

See `notes/MATH_FIX_BAYES_PROPOSAL.md`. Key points:
- Rename Section 5 subsection "Codebook-Bayes" → "Smoothed
  log-frequency-ratio scorer (alpha-Bayes)"
- Add a 3-sentence math note presenting the proper Bayes posterior
- Add Table showing identical filter accuracy under both formulations
- Footnote: "we acknowledge the audit-traced naming issue; original
  results stand because the class prior is a constant in this ranking
  setting."

## Files modified / added
- `src/ranking_wm/eval/codebook_analysis.py` — added `CodebookBayesProperTable`,
  `fit_codebook_bayes_proper`, `score_with_bayes_proper` + retraction comment
- `scripts/g5b_bayes_proper.py` — new (211 LOC)
- `notes/MATH_FIX_BAYES_PROPOSAL.md` — new (paper rewrite proposal)
- `results/g5b_bayes_proper.{md,json}` — output

## Limitations
- Only K=4 lists, n=10 — paired bootstrap CIs degenerate to point mass
  (all 10 rankings agree). With more lists, may see Δ ≠ 0 when ties are
  broken by the constant shift.
- Other downstream uses (OOD thresholding, absolute probability calibration)
  WILL change with the proper formulation; these are noted but not tested
  in this fix.

## Next directions
- [ ] Update paper Section 5 with proper naming + math footnote
- [ ] Apply same naming hygiene check to other "Bayes" claims in the paper
- [ ] Math fix #4 — Miller-Madow MI correction (Task remaining)
- [ ] Math fix #5 — Kendall-τ formula fix (Task remaining)
