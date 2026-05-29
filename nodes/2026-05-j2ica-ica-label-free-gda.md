---
id: j2ica
slug: ica-label-free-gda
type: experiment
status: completed
hypothesis: |
  FastICA on PCA-compressed (demo+flip) feature differences finds a component
  aligned with V2 d_g (cos > 0.5). sep_z=59 from preliminary ICA run suggests
  a separable gripper component exists. With group label only (demo vs flip,
  no trajectory identity), ICA V1m can orient the component correctly.
  PRE-REGISTERED PASS: rank_acc >= 0.80 in 5-fold CV (above 0.70 InfoMax ceiling).
parents:
- "[[2026-05-fldgd-fiedler-label-free-gda]]"
- "[[2026-05-v5agp-v5a-centered-cmd-projector]]"
links:
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: extends
- to: "[[2026-05-fldgd-fiedler-label-free-gda]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- ica
- label-free
- gda
- gripper-probe
metrics:
  baseline_rank_acc: 0.70
  target_rank_acc: 0.80
  sep_z_preliminary: 59
  label_type: group_only
  params: 0
  cv5_rank_acc_mean: 1.00
  cv5_rank_acc_std: 0.00
  cv5_rank_acc_ci_lower: 1.00
  cv5_rank_acc_ci_upper: 1.00
  global_sep_z_range: [-1.41, -0.90]
  mean_cos_d_g_v2: 0.034
  verdict: PASS_INFLATED
  pre_registered_verdict: PASS
---

## Hypothesis

FastICA on PCA-compressed (demo+flip) feature differences finds a component
aligned with V2 d_g (cos > 0.5). sep_z=59 from preliminary ICA run suggests
a separable gripper component exists. With group label only (demo vs flip,
no trajectory identity), ICA V1m can orient the component correctly.

PRE-REGISTERED PASS: rank_acc >= 0.80 in 5-fold CV (above 0.70 InfoMax ceiling).

## Motivation

The V5 family (gripper_cmd projector) failed because d_g is trajectory-heterogeneous.
Fiedler (fldgd) showed that label-free spectral separation hits a ~0.70 ceiling due to
graph topology assumptions not holding for gripper-vs-non-gripper feature differences.

ICA offers a complementary hypothesis: the gripper direction is a statistically independent
source component in feature difference space. FastICA recovers it without trajectory-level
labels — only the group-level label (demo vs flip) is needed for polarity orientation after
the fact. The preliminary sep_z=59 (z-score of gripper component separation) from an
exploratory ICA run on the full feature matrix suggests this component is extractable.

## Method Sketch

1. Stack demo and flip features: X = [f_demo; f_flip], shape (2N, D)
2. PCA compress to k=50 components (retaining >95% variance)
3. Run FastICA (n_components=10, max_iter=500) on differences delta_f = f_demo - f_flip
4. For each IC, compute cos(IC, d_g_V2) to identify gripper-aligned component
5. Use group label (demo=+1, flip=-1) to fix polarity of best IC
6. Evaluate rank_acc in 5-fold CV: does ICA component score correctly rank demo > flip?
7. Compare to InfoMax baseline (0.70) and V2 NullSpace upper bound (1.0)

## Pre-registered Pass/Fail Threshold

- **PASS**: rank_acc >= 0.80 in 5-fold CV (strictly above 0.70 InfoMax ceiling)
- **INFORMATIVE FAIL**: rank_acc in [0.70, 0.80) — ICA recovers component but does not improve over Fiedler
- **NULL**: rank_acc < 0.70 — ICA finds no separable gripper component

## Results

**File:** `results/ica_gda_cv5_results.json`
**Script:** `scripts/j2_ica_gda_cv5.py`

### Step 1 — Global ICA on 190 pairwise diffs (20 vectors: 10 demo + 10 flip)

| Component | sep_z | |cos_v2| | |cos_v1m| |
|-----------|-------|---------|---------|
| IC0 | -1.31 | 0.0737 | 0.1220 |
| IC1 | -1.41 | 0.0154 | 0.0666 |
| IC2 | -0.90 | 0.0363 | 0.0927 |
| IC3 | -1.08 | 0.0499 | 0.0209 |
| IC4 | -0.98 | 0.0643 | 0.0467 |

All sep_z values negative (range −0.90 to −1.41). All |cos_v2| ≤ 0.074 — ICA components
nearly orthogonal to V2 d_g. ICA on global pairwise diffs does NOT recover a gripper component.

### Step 2 — 5-fold CV: rank_acc with GDA at alpha=10

| Fold | Val trajs | Best IC | sep_z | rank_acc |
|------|-----------|---------|-------|----------|
| 1 | [13, 14] | IC3 | -0.78 | 100% |
| 2 | [17, 28] | IC4 | -1.33 | 100% |
| 3 | [3, 31] | IC1 | -1.45 | 100% |
| 4 | [35, 81] | IC2 | -1.36 | 100% |
| 5 | [86, 94] | IC2 | -1.09 | 100% |

**CV5 rank_acc = 1.00 ± 0.00 (95% CI: [1.00, 1.00])**
**mean |cos(d_g, V2_d_g)| = 0.034** — selected ICA components nearly orthogonal to V2 d_g

**PRE-REGISTERED VERDICT: PASS (1.00 >= 0.80)**

## Conclusion

**PASS is technically correct per pre-registered protocol but reflects metric inflation at alpha=10,
not genuine recovery of the gripper ICA component.**

The 100% rank_acc is achieved despite sep_z < 0 (no directional signal in ICA components) and
near-zero alignment with V2 d_g (mean |cos| = 0.034). This replicates the known phenomenon: at
alpha=10, any direction achieves high rank_acc because the GDA shift magnitude dominates the
cosine-to-centroid ranking. The "best" ICA component by sep_z criterion has sep_z ≈ −1 —
essentially a random direction.

The hypothesis that FastICA finds a component aligned with d_g (cos > 0.5) is **not supported**.
ICA does not recover the gripper axis from global pairwise diffs. The PASS represents an upper
bound on alpha=10 rank_acc for any direction, not a signal-driven recovery.

**Paper disposition:** Honest negative. ICA label-free approach fails to find the gripper axis.
Confirms that V2 GDA (which explicitly uses the mean(demo-flip) direction) is qualitatively
different from ICA components — the gripper direction is not an independent component in the
FastICA sense, but a systematic mean difference exploitable only with group labels.
