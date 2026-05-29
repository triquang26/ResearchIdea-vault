---
id: 64t68p
slug: jacobian-gripper-sensitivity
type: experiment
status: completed
hypothesis: 'TF1 training-free probe + method. If gripper-blindness is learned invariance (d3ytta), the model-internal gradient d(features)/d(gripper_input) reveals the WM''s TRUE gripper-sensitivity direction without any label (unlike GDA which is label-leak, iter2a/laleak). Compute the sensitivity of action_encode output and mid_block features w.r.t. the gripper input channel (autograd on the tiny action MLP; finite-difference forward-only for mid_block to avoid OOM). Rank demo vs gripper_flip by projecting onto this model-derived direction. Hypothesis: ||sensitivity_gripper|| is near-zero (dead gradient) => training-free recovery impossible => cleanest proof of learned invariance and motivation for TB1. If non-trivial => a training-free leak-free gripper scorer.

  '
parents:
- '[[2026-05-d3ytta-root-cause-learned-invariance]]'
links:
- refines [[2026-05-d3ytta-root-cause-learned-invariance]]
- contradicts [[2026-05-iter2a-gripper-nullspace-amplifier]]
- extends [[2026-05-mxaxis-multiaxis-honest-audit]]
github-repo: null
github-branch: exp/64t68p-jacobian-gripper-sensitivity
github-commit: 4a56c2ef4793481ec89abb7be0a5b96499f9d6ea
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- training-free
- jacobian
- finite-difference
- sensitivity
- learned-invariance
- refinement
metrics:
  partA_grad_gripper_norm: 0.7911
  partA_grad_xyz_norm: 2.2362
  partA_grad_ratio: 0.3538
  partB_midblock_sens_ratio_mean: 0.4681
  partB_sens_ratio_eps005: 0.6297
  partB_sens_ratio_eps010: 0.4584
  partB_sens_ratio_eps020: 0.251
  partC_rank_acc_model: 0.1
  partC_rank_acc_random: 0.475
  n_active: 10
  verdict: TRAINING_FREE_SIGNAL_FOUND_but_saturating
---

# 64t68p — jacobian-gripper-sensitivity

## Hypothesis
TF1 training-free probe + method. If gripper-blindness is learned invariance (d3ytta), the model-internal gradient d(features)/d(gripper_input) reveals the WM's TRUE gripper-sensitivity direction without any label (unlike GDA which is label-leak, iter2a/laleak). Compute the sensitivity of action_encode output and mid_block features w.r.t. the gripper input channel (autograd on the tiny action MLP; finite-difference forward-only for mid_block to avoid OOM). Rank demo vs gripper_flip by projecting onto this model-derived direction. Hypothesis: ||sensitivity_gripper|| is near-zero (dead gradient) => training-free recovery impossible => cleanest proof of learned invariance and motivation for TB1. If non-trivial => a training-free leak-free gripper scorer.

## Parents
- [[2026-05-d3ytta-root-cause-learned-invariance]]

## Method
`scripts/jacobian_gripper_sensitivity.py`, ctrl-world env, n=10 active-gripper trajs.
LABEL-FREE, model-derived (no winner label → not a GDA-style leak).
- **Part A** — exact autograd on the action_encode MLP only (7→1024→…): ‖∂out/∂gripper_in‖ vs ‖∂out/∂xyz_in‖.
- **Part B** — mid_block sensitivity by FORWARD-ONLY finite differences (memory-safe, no UNet autograd): shift only the gripper input by eps∈{0.05,0.1,0.2}, re-extract, S=‖Δf‖/eps; same for an xyz channel as reference.
- **Part C** — rank demo vs gripper_flip by projecting onto the FD direction d_model; compare to a random direction (20 seeds).

## Results
| probe | gripper | xyz | ratio |
|---|---|---|---|
| Part A (encoder MLP grad) | 0.791 | 2.236 | **0.354** |
| Part B mid_block FD eps=0.05 | 55.0 | 87.4 | 0.630 |
| Part B mid_block FD eps=0.10 | 33.0 | 72.0 | 0.458 |
| Part B mid_block FD eps=0.20 | 15.5 | 61.8 | 0.251 |
| Part B mean | 34.5 | 73.7 | **0.468** |

Part C: rank_acc_model = 0.10, rank_acc_random = 0.475 (|gap| 0.375; the FD direction is
informative but sign-inverted/ambiguous w.r.t. demo>flip — see caveat).

## Plots
<!-- results/jacobian_sensitivity.json -->

## Conclusion
**The gripper gradient is NOT dead — this REFINES (and partly contradicts) d3ytta's
literal "∂features/∂gripper ≈ 0" phrasing.** The encoder MLP responds to gripper at
0.35× the xyz gradient, and a small gripper input perturbation moves the frozen mid_block
features at 0.47× the xyz sensitivity. So the WM *does* carry gripper information.

The honest reconciliation with the cos(demo,flip)=0.998 blindness: the response **saturates**
— the FD ratio falls monotonically with eps (0.63 → 0.46 → 0.25), so a large/full sign-flip
produces only a bounded, sub-linear feature displacement that is tiny relative to the feature
norm (hence cos≈0.998), while small local perturbations reveal the latent sensitivity. The
mechanism is therefore **under-representation + a saturating/compressive encoder response**,
not a zero gradient. Objective-misalignment (d3ytta) still holds as the *why*; the *how* is
saturation, not death.

Caveat (do not overclaim): Part C ranking by the raw FD direction lands at 0.10 (below
chance), i.e. the direction separates demo/flip but its sign is not fixed leak-free here, so
this is NOT a turnkey training-free scorer. The load-bearing, robust evidence is Parts A/B
(non-zero, saturating sensitivity). The constructive consequence — that the latent capacity
can be amplified at the locus — is realized by the LoRA fix in
[[2026-05-btwgsb-lora-action-encoder-resensitize]].

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
