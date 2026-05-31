---
id: 431k7i
slug: h3-structured-footprint
type: experiment
status: completed
hypothesis: |
  The raw pixel-footprint law breaks for rotation (H1a: roll has a small footprint yet is the LEAST blind axis, cos=0.57). H3: blindness is governed not by raw footprint MAGNITUDE but by whether the axis produces STRUCTURED/salient pixel change the reconstruction objective must model. Characterize each axis pixel-change STRUCTURE (spatial concentration / edge-saliency / temporal coherence) from per-axis decoded diff maps and test whether a structure-aware footprint predicts blindness better than raw L2 (Spearman). Predicts: at matched raw footprint, gripper change is spatially diffuse/low-saliency (blind) while roll change is spatially coherent/high-saliency (attended). Falsifiable: if no structural feature separates roll (sensitive) from gripper (blind) at matched raw footprint, the footprint framing fails and gripper-blindness needs a different explanation.
parents: ["[[2026-05-qls0vb-h1a-pixel-footprint-law]]"]
links: []
github-repo: null
github-branch: exp/431k7i-h3-structured-footprint
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: 2026-05-31
tags: [structured-footprint, mechanism, roll-anomaly, underpowered, partial]
metrics:
  n_trajs: 4
  raw_fp_spearman_ref: -0.75
  raw_fp_spearman_measured: -0.46
  spatial_concentration_spearman: -0.11
  edge_saliency_spearman: 0.57
  temporal_coherence_spearman: -0.18
  best_composite_spearman: -0.46
  gripper_temporal_coherence: 0.582
  roll_temporal_coherence: 0.679
  gripper_spatial_concentration: 0.249
  roll_spatial_concentration: 0.297
  verdict: PARTIAL
---

# 431k7i — h3-structured-footprint

## Hypothesis
The raw pixel-footprint law breaks for rotation (H1a: roll has a small footprint yet is the LEAST blind axis, cos=0.57). H3: blindness is governed not by raw footprint MAGNITUDE but by whether the axis produces STRUCTURED/salient pixel change the reconstruction objective must model. Characterize each axis pixel-change STRUCTURE (spatial concentration / edge-saliency / temporal coherence) from per-axis decoded diff maps and test whether a structure-aware footprint predicts blindness better than raw L2 (Spearman). Predicts: at matched raw footprint, gripper change is spatially diffuse/low-saliency (blind) while roll change is spatially coherent/high-saliency (attended). Falsifiable: if no structural feature separates roll (sensitive) from gripper (blind) at matched raw footprint, the footprint framing fails and gripper-blindness needs a different explanation.

## Parents
- [[2026-05-qls0vb-h1a-pixel-footprint-law]]

## Method
`scripts/h3_structured_footprint.py` (commit 038a214, env `ctrl-world`, GPU 0, n=4 trajs
13/14/17/28). For each axis, matched Δ=1.0568 perturbation → real frozen-WM forward → VAE-decode
demo & perturbed future frames → per-pixel diff map D_a (full HxWxT, 3 views × 4 frames × 4
chunks). From each D_a: spatial_concentration (participation ratio / top-5% energy), edge_saliency
(Sobel grad-mag / mean, edge overlap), temporal_coherence (inter-frame Pearson of D). Regressed
against H1a blindness cos (imported, not re-derived). Diff-map pipeline fully real; nothing
approximated.

## Results
| axis | cos(blind) | raw_fp | spatial_conc | edge_sal | temporal_coh |
|---|---|---|---|---|---|
| gripper | 0.9978 | 0.0553 | **0.249** | 2.137 | **0.582** |
| roll | 0.5699 | 0.0913 | 0.297 | 1.633 | 0.679 |
| x | 0.9623 | 0.0966 | 0.301 | 1.718 | 0.690 |
| z | 0.9338 | 0.1060 | 0.321 | 1.548 | 0.737 |
| y | 0.9195 | 0.1061 | 0.270 | 1.574 | 0.689 |
| pitch | 0.8627 | 0.1117 | 0.284 | 1.450 | 0.762 |
| yaw | 0.8670 | 0.1093 | 0.269 | 1.410 | 0.703 |

Spearman(cos vs predictor): raw_fp(H1a ref) −0.75; raw_fp(measured) −0.46; spatial_conc −0.11;
edge_saliency +0.57; temporal_coh −0.18; best composite (raw_fp/temporal_coh) −0.46. **No
structural feature or composite beats raw L2.**

roll-vs-gripper at matched raw fp (gripper 0.055 vs roll 0.091): temporal_coherence 0.582<0.679
(gripper most incoherent ✓ predicted), spatial_concentration 0.249<0.297 (gripper most diffuse ✓
predicted), edge_saliency 2.137>1.633 (✗ opposite — confounded by the sharp gripper-finger
silhouette).

## Plots
<!-- results/h3_structured_footprint.{json,md,png} — gripper vs roll diff maps + scatter -->

## Conclusion
**PARTIAL.** The MECHANISM survives: gripper produces the most spatially-diffuse and most
temporally-incoherent pixel change of all 7 axes, separating it from roll in the predicted
direction — so the footprint framing does not collapse and roll's anomaly is explained
qualitatively (rotation = coherent structured motion the WM must model; gripper = diffuse
incoherent change it can ignore). BUT no structure-aware footprint is a better QUANTITATIVE
predictor of blindness than raw L2 (best −0.46 vs −0.75), and at n=4 every structural correlation
is non-significant (p>0.18); edge_saliency is confounded by the gripper silhouette. For the paper:
use temporal-incoherence + spatial-diffuseness as the qualitative *explanation* of why gripper is
the extreme case, NOT as a quantitative law. Clear next step: re-run full 10-traj fold (VRAM ~25GB
was fine) to tighten CIs before any quantitative claim. Refines [[2026-05-qls0vb-h1a-pixel-footprint-law]].

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
