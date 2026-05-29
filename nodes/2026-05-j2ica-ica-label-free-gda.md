---
id: j2ica
slug: ica-label-free-gda
type: experiment
status: active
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
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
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

*Not run yet.*

## Conclusion

*Pending execution.*
