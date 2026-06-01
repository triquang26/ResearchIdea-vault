---
id: itlzrc
slug: gated-residual
type: experiment
status: active
hypothesis: |
  gjcujd proved the FROZEN UNet's re-suppression is breakable by unfreezing the thin output slice (conv_norm_out+conv_out+up_blocks[3].resnets[-1]) — div 1.0->-0.44, traj86 box +0.68 — but at -1.5dB PSNR, and nxswl9 proved the PSNR<->following tradeoff is a SINGLE shared degree of freedom (lowering output-lr 10x re-pins div~0.97 AND still degrades recon). So the fix is not HOW FAST the new freedom learns but WHERE it can write: confine the unfrozen slice's NET EFFECT on the output latent to the gripper ROI in latent space, so OUTSIDE the ROI the prediction equals the frozen WM EXACTLY (PSNR preserved by construction) while INSIDE the ROI the re-suppression-breaking freedom is retained. Two implementations, B first then A:
  - Variant B (frozen-anchor preservation loss): keep gjcujd's unfreeze; add loss_preserve=lam*||pred_trained-pred_frozen.detach()||^2*(1-ROI) with pred_frozen a shared-noise weight-swapped forward. Inference unchanged. Predict: held-out follow_flip_corr_box >= gjcujd peak (-0.14) but PSNR delta within +/-0.3dB (vs gjcujd -1.5dB) and STABLE across checkpoints (no s500 crash).
  - Variant A (gated tail blend): monkeypatch unet.forward, deep-copy {up_blocks[3],conv_norm_out,conv_out}, blend out = M_bin*trained + (1-M_bin)*frozen at the final latent. PSNR preserved by construction even at inference. Predict: PSNR delta ~0dB with following retained inside ROI.
  Falsifiable: if confining the freedom to the ROI ALSO kills following (div re-pins to 1.0 inside ROI too), then re-suppression is not spatially separable and the frozen-WM pixel-following ceiling is fundamental.
parents: ["[[2026-06-gjcujd-unfreeze-thin-output]]"]
links: ["[[2026-06-nxswl9-unfreeze-stable]]"]
github-repo: null
github-branch: exp/itlzrc-gated-residual
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: [gated-residual, roi-mask, psnr-decouple, frozen-anchor]
metrics: {}
---

# itlzrc — gated-residual

## Hypothesis
(see frontmatter) Decouple pixel-level gripper-following from PSNR by confining the
re-suppression-breaking output freedom (gjcujd) to the gripper ROI in latent space.
Variant B (frozen-anchor preservation loss) first, Variant A (gated tail blend) second.

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- demos: results/itlzrc_demo/ -->

## Conclusion
<điền khi /exp-record>

## Next directions
- [ ] <fill khi /exp-plan>
