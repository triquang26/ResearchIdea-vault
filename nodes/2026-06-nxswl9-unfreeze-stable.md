---
id: nxswl9
slug: unfreeze-stable
type: experiment
status: active
hypothesis: |
  Stabilize gjcujd's breakthrough. gjcujd proved unfreezing the thin output slice breaks re-suppression (div 1.0->negative, peak box -0.14, rate 1/3, traj86 +0.68) but it OSCILLATES and crashes by s500 because the unfrozen real conv weights drift at lr=1e-4 (recon blew up 0.17->0.90). Fix: separate AdamW param group with --output-lr=1e-5 (10x lower) for the unfrozen conv_out+resnet, LoRA stays 1e-4. Predict: the s250-style peak (box near/above 0, div negative, traj86 following) becomes STABLE across the last checkpoints instead of a transient, with PSNR cost bounded (<2dB). Everything else identical to gjcujd.
parents: ["[[2026-06-gjcujd-unfreeze-thin-output]]"]
links: []
github-repo: null
github-branch: exp/nxswl9-unfreeze-stable
github-commit: f4dce86
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags: [stabilize, negative, re-suppression, psnr-dof-entanglement]
metrics:
  baseline_box: -0.665
  s250_box: -0.681
  s500_box: -0.725
  s250_traj86_box: -0.755
  s500_traj86_box: -0.855
  follow_flip_rate: 0.0
  div_train_pinned: 0.97
  recon_s0: 0.123
  recon_s500: 0.498
  psnr_delta_s500: 0.06
  verdict: NEGATIVE_lowlr_resuppresses_and_still_degrades
---

# nxswl9 — unfreeze-stable

## Hypothesis
Stabilize gjcujd's breakthrough. gjcujd proved unfreezing the thin output slice breaks re-suppression (div 1.0->negative, peak box -0.14, rate 1/3, traj86 +0.68) but it OSCILLATES and crashes by s500 because the unfrozen real conv weights drift at lr=1e-4 (recon blew up 0.17->0.90). Fix: separate AdamW param group with --output-lr=1e-5 (10x lower) for the unfrozen conv_out+resnet, LoRA stays 1e-4. Predict: the s250-style peak (box near/above 0, div negative, traj86 following) becomes STABLE across the last checkpoints instead of a transient, with PSNR cost bounded (<2dB). Everything else identical to gjcujd.

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]

## Method
`scripts/train_rollout_steered.py --unfreeze-output --output-lr 1e-5` (separate AdamW group:
LoRA + encoder-LoRA at 1e-4, the unfrozen conv slice conv_norm_out+conv_out+up_blocks[3].resnets[-1]
at 1e-5 = 10× lower). Everything else identical to gjcujd (on-policy DAgger history, signed
steering, clean gripper-ROI, action_encode LoRA). 2000 steps planned; killed at s550 once the
verdict was decisive. Eval/select on `follow_flip_corr_box`; PSNR on 8 passive trajs.

## Results
| step | follow_flip_corr_box | traj86 box | rate | div (train) | recon (train) | PSNR Δ |
|---|---|---|---|---|---|---|
| baseline | −0.665 | — | — | — | 0.123 | — |
| s250 | −0.681 | −0.755 | 0/3 | ~0.97 | — | +0.11 |
| s500 | −0.725 | −0.855 | 0/3 | 0.972 | 0.498 | +0.06 |

**Re-suppression RETURNED.** With the conv at lr=1e-5, train-time `div=cos(pf,pt|grip)` stayed
pinned high (0.94–0.9997 across s0–s500), NEVER going negative the way gjcujd did at lr=1e-4
(−0.44). So the breakthrough is LOST: the held-out box metric is WORSE than baseline (−0.73 vs
−0.665), traj86 box goes strongly NEGATIVE (−0.86, opposite of gjcujd's +0.68), rate 0/3. PSNR Δ is
~0 — but only because the weights barely moved; the low lr that "protects" PSNR is the same low lr
that fails to break invariance. AND recon STILL degraded (0.123→0.498 by s500) — low lr did not even
buy stability.

## Plots
<!-- train_log: results/nxswl9/run_full.log (div pinned ~0.97, recon 0.12→0.50) -->

## Conclusion
**NEGATIVE — the PSNR↔following tradeoff is a single shared degree of freedom, not separable by
lr.** Lowering the output-lr 10× to "stabilize" gjcujd's peak instead REVERTS it: the conv-weight
movement that broke re-suppression (div→negative) IS the same movement that costs PSNR, so damping
it re-pins div at ~0.97 and kills following, while recon degrades anyway. This falsifies the
"stabilize-by-lower-lr" hypothesis and sharpens the real problem: you must constrain WHERE the new
output freedom can write (confine it to the gripper ROI in latent space, so non-ROI pixels stay
exactly frozen → PSNR preserved by construction), not HOW FAST it learns. → motivates the
gated-residual line (children of gjcujd).

## Next directions
- [ ] Gated-residual: mask the unfrozen slice's net effect on the output latent to the gripper ROI
      (Variant A architecture blend / Variant B frozen-anchor preservation loss) — children of gjcujd.
