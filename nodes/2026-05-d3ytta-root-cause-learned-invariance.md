---
id: d3ytta
slug: root-cause-learned-invariance
type: experiment
status: active
hypothesis: |
  Root-cause of gripper-blindness is LEARNED INVARIANCE, not a weight or input-distribution defect. wtsrg already falsified weight-suppression (gripper col-norm 16.20 vs xyz 16.28, ratio 1.02). This node falsifies the second obvious hypothesis: that gripper has low input variance. Measured on n=10 active-gripper trajs in normalized space, gripper in-window std = 0.81 = 3.82x the xyz mean, the HIGHEST of any channel, and the sign-flip perturbation changes the gripper input by 1.06 units. Yet downstream cos(demo,flip)=0.998. Therefore the frozen WM has learned d(features)/d(gripper) approx 0 because the pixel-reconstruction objective gives gripper near-zero gradient. Cross-WM: Cosmos (better pixel predictor) is MORE blind (0.9999>0.9984), consistent with stronger learned invariance.
parents: ["[[2026-05-wtsrg-weight-surgery-analysis]]"]
links:
  - "extends [[2026-05-j3lyr-per-layer-gripper-probe]]"
  - "refines [[2026-05-gactiv-gripper-active-only]]"
  - "extends [[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]"
github-repo: null
github-branch: exp/d3ytta-root-cause-learned-invariance
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags: [root-cause, learned-invariance, mechanism, falsification, objective-misalignment]
metrics:
  gripper_inwindow_norm_std: 0.8066
  xyz_inwindow_norm_std: 0.2111
  gripper_vs_xyz_std_ratio: 3.82
  gripper_input_delta_under_flip: 1.0568
  xyz_input_delta_under_flip: 0.0
  weight_col_norm_ratio_falsified: 1.02
  downstream_cos_demo_flip: 0.998
  cosmos_cos_demo_flip: 0.9999
  n_active_trajs: 10
---

# d3ytta — root-cause-learned-invariance

## Hypothesis
Root-cause of gripper-blindness is LEARNED INVARIANCE, not a weight or input-distribution defect. wtsrg already falsified weight-suppression (gripper col-norm 16.20 vs xyz 16.28, ratio 1.02). This node falsifies the second obvious hypothesis: that gripper has low input variance. Measured on n=10 active-gripper trajs in normalized space, gripper in-window std = 0.81 = 3.82x the xyz mean, the HIGHEST of any channel, and the sign-flip perturbation changes the gripper input by 1.06 units. Yet downstream cos(demo,flip)=0.998. Therefore the frozen WM has learned d(features)/d(gripper) approx 0 because the pixel-reconstruction objective gives gripper near-zero gradient. Cross-WM: Cosmos (better pixel predictor) is MORE blind (0.9999>0.9984), consistent with stronger learned invariance.

## Parents
- [[2026-05-wtsrg-weight-surgery-analysis]]

## Method
`scripts/rootcause_input_variance.py` — CPU-side analysis on the n=10 active-gripper
trajectories (63,95,36,26,55,54,31,86,21,13), using the dataset normalization stats
(`external/Ctrl-World/dataset_meta_info/droid/stat.json`, gripper p01=0.0 p99=0.9912).
For each traj: normalize the 7-DoF state sequence to [-1,1] (per-channel min-max,
exactly as `FeatureExtractor._normalize_bound`), then measure
(Q1) per-channel |Δ| between the demo input and the `sign_flip(ch6)` perturbed input,
and (Q2) per-channel normalized in-window std. Cross-referenced against wtsrg's
weight-column norms and cosxwm's cross-WM cosine.

## Results
Two competing mechanistic hypotheses, both FALSIFIED:

| Hypothesis | Prediction | Measurement | Verdict |
|---|---|---|---|
| Weight suppression (wtsrg) | gripper col-norm ≪ xyz | 16.20 vs 16.28 (ratio 1.02) | FALSIFIED |
| Low input variance | gripper norm-std ≪ xyz | **0.81 = 3.82× xyz** (highest of all 7 channels) | FALSIFIED |

Q1 — input genuinely changes: the `sign_flip` on the non-negative gripper channel
(g→−g, then normalized + clipped) moves the gripper input by **1.06 units**; all
other channels move 0 (flip touches only ch6). So the perturbation is NOT a no-op.

Q2 — gripper is the highest-variance channel in normalized space (std 0.81 vs xyz
0.21, roll 0.50, yaw 0.11).

Yet the frozen WM produces cos(demo, flip) = 0.998 (Cosmos 0.9999). A full-unit input
change on the highest-variance channel produces a ~0 feature change.

## Plots
<!-- results/rootcause_input_variance.json -->

## Conclusion
The two obvious "the WM can't see gripper" explanations are both wrong: the gripper
weight column is normal-magnitude and the gripper input carries the largest normalized
variance of any channel and genuinely changes under the perturbation. The only remaining
explanation is **learned invariance**: during pixel/latent-reconstruction pretraining the
gripper barely affects pixels (small, often occluded, no scene motion), so the objective
delivers near-zero gradient to represent it and the network learns ∂(features)/∂(gripper)≈0.
This is **objective misalignment, not architectural deficiency** — the capacity is present
(weights and input are fine) but unused. The cross-WM trend confirms it: Cosmos, the
stronger pixel predictor, is MORE gripper-blind (0.9999 > 0.9984) — a sharper pixel
objective yields stronger learned invariance. Consequence: the blindness cannot be removed
by reweighting or rescaling inputs; it requires either a model-derived sensitivity direction
([[2026-05-jacob-... ]], training-free) or re-injecting a gripper gradient via a tiny
fine-tune that fixes the locus identified in [[2026-05-j3lyr-per-layer-gripper-probe]].

## Refinement (post-hoc, honest)
The literal phrasing "∂(features)/∂(gripper) ≈ 0 (dead gradient)" above is **refined by
[[2026-05-64t68p-jacobian-gripper-sensitivity]]**: the gradient is NOT zero — the encoder
MLP responds to gripper at 0.35× the xyz gradient and mid_block features at 0.47× the xyz
sensitivity. The correct mechanism is **under-representation + a saturating/compressive
encoder response** (FD sensitivity falls 0.63→0.46→0.25 as eps grows), so a full sign-flip
yields only a bounded feature displacement (cos≈0.998) while the latent sensitivity is real.
The objective-misalignment thesis (the *why*) stands; "dead gradient" (a *how*) is replaced by
"saturation". This is confirmed constructively by [[2026-05-btwgsb-lora-action-encoder-resensitize]]:
a 41K-param LoRA un-saturates the latent capacity, collapsing mid_block cos 0.998 → −0.34.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
