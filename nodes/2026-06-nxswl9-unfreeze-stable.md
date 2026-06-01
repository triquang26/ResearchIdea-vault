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
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# nxswl9 — unfreeze-stable

## Hypothesis
Stabilize gjcujd's breakthrough. gjcujd proved unfreezing the thin output slice breaks re-suppression (div 1.0->negative, peak box -0.14, rate 1/3, traj86 +0.68) but it OSCILLATES and crashes by s500 because the unfrozen real conv weights drift at lr=1e-4 (recon blew up 0.17->0.90). Fix: separate AdamW param group with --output-lr=1e-5 (10x lower) for the unfrozen conv_out+resnet, LoRA stays 1e-4. Predict: the s250-style peak (box near/above 0, div negative, traj86 following) becomes STABLE across the last checkpoints instead of a transient, with PSNR cost bounded (<2dB). Everything else identical to gjcujd.

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
<điền khi /exp-record>

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
