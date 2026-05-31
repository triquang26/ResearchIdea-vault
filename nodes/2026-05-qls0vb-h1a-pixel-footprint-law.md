---
id: qls0vb
slug: h1a-pixel-footprint-law
type: experiment
status: completed
hypothesis: |
  Per-axis gripper-blindness is governed by PIXEL-FOOTPRINT: the downstream blindness cos(demo,flip) of an action axis is a monotone-decreasing function of how many pixels that axis perturbs. For each of {gripper, x, y, z, roll, pitch, yaw} measure pixel-footprint = VAE-decoded L2 of the frozen-WM prediction under a matched normalized-sigma perturbation on the n=10 Phase-F val trajs, regress against per-axis cos(demo,flip)/recoverability (z2iwzd/hol0of). Predicts tight negative correlation; gripper = smallest footprint + most blind. Falsifiable: if a small-footprint axis is NOT blind, or a large-footprint axis IS blind, H1/H1a fails.
parents: ["[[2026-05-d3ytta-root-cause-learned-invariance]]"]
links: []
github-repo: null
github-branch: exp/qls0vb-h1a-pixel-footprint-law
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: 2026-05-31
tags: [pixel-footprint, mechanism, falsification, per-axis, partial-result]
metrics:
  gripper_pixel_footprint: 0.0598
  gripper_cos_demo_pert: 0.99778
  roll_pixel_footprint: 0.1190
  roll_cos_demo_pert: 0.56992
  pearson_r_cos_vs_logfp: -0.374
  pearson_p: 0.41
  spearman_rho_cos_vs_logfp: -0.750
  spearman_p: 0.052
  n_axes: 7
  n_trajs: 10
  strict_monotonicity_violations: 3
  verdict: MIXED_hero-PASS_strict-FAIL
---

# qls0vb — h1a-pixel-footprint-law

## Hypothesis
Per-axis gripper-blindness is governed by PIXEL-FOOTPRINT: the downstream blindness cos(demo,flip) of an action axis is a monotone-decreasing function of how many pixels that axis perturbs. For each of {gripper, x, y, z, roll, pitch, yaw} measure pixel-footprint = VAE-decoded L2 of the frozen-WM prediction under a matched normalized-sigma perturbation on the n=10 Phase-F val trajs, regress against per-axis cos(demo,flip)/recoverability (z2iwzd/hol0of). Predicts tight negative correlation; gripper = smallest footprint + most blind. Falsifiable: if a small-footprint axis is NOT blind, or a large-footprint axis IS blind, H1/H1a fails.

## Parents
- [[2026-05-d3ytta-root-cause-learned-invariance]]

## Method
`scripts/h1a_pixel_footprint.py` (commit 756a1f0, env `ctrl-world`, GPU 0, ~3.5h). For each
of the n=10 Phase-F val trajs (13,14,17,28,3,31,35,81,86,94) and each axis a ∈
{x:0,y:1,z:2,roll:3,pitch:4,yaw:5,gripper:6}: apply a MATCHED perturbation Δ=1.0568 in
*normalized* action space (the gripper sign-flip magnitude from [[2026-05-d3ytta-root-cause-learned-invariance]]),
realized by shifting the raw action by `Δ·(p99−p01)/2` so the WM's internal `_normalize_bound`
reproduces exactly +Δ on that axis. Frozen-WM forward (checkpoint-10000.pt) → predicted future
latents → VAE-decode (last 4 frames/chunk, 3 views) for P_demo / P_pert. pixel_footprint = mean
L2/pixel ‖P_pert−P_demo‖; blindness = cos(mid_demo, mid_pert) via `FeatureExtractor.extract`.
Aggregated across trajs; regressed cos vs log(pixel_footprint).

## Results
Per-axis (sorted by pixel footprint ↑, n=10):

| axis | pixel_footprint (L2/px) | cos(demo,pert) | latent_fp |
|---|---|---|---|
| **gripper** | **0.0598** | **0.99778** | 179.1 |
| x | 0.1084 | 0.96231 | 229.9 |
| z | 0.1146 | 0.93380 | 236.1 |
| **roll** | 0.1190 | **0.56992** | 240.4 |
| yaw | 0.1309 | 0.86698 | 245.1 |
| y | 0.1356 | 0.91954 | 249.5 |
| pitch | 0.1371 | 0.86268 | 249.3 |

Correlation (cos vs log pixel_footprint, 7 points): Pearson r=−0.374 (p=0.41, **n.s.**);
Spearman ρ=−0.750 (p=0.052, borderline). Direction negative as predicted.

**Hero point holds strongly:** gripper is unambiguously the smallest-footprint AND most-blind
axis — it moves ~half the pixels of any cartesian axis yet the mid_block barely registers it.
**Strict monotonicity FAILS:** 3 violations under the cos≥0.97 "blind" threshold (x,z,roll are
small-footprint-but-not-blind), and **roll is a hard counterexample** — small footprint (0.119)
yet cos=0.57, the LEAST blind axis of all. The script's auto-"PASS" did not gate on
`violations==[]` and overstates the result.

## Plots
<!-- results/h1a_pixel_footprint.{json,md,png} — scatter cos vs log(pixel_footprint) -->

## Conclusion
**MIXED — directional PASS on the gripper hero claim, FAIL on the strict "law".** H1a is
supported at the extreme (gripper = smallest footprint + maximal blindness) and the overall
trend is negative, but pixel-footprint alone does NOT cleanly predict blindness: rotation
about the roll axis is highly sensitive despite a small footprint. For the paper, claim the
*weaker* falsifiable form — "minimal-footprint axes are the most prone to learned invariance,
gripper being the extreme case" — NOT a clean monotone law. Roll's sensitivity is itself a
lead: rotation may produce large *structured* (low-pixel-count but high-saliency) change the
WM does attend to. Feeds [[2026-05-d3ytta-root-cause-learned-invariance]] mechanism story and
motivates H3 (other low-footprint states), now with a known confound to control for.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
