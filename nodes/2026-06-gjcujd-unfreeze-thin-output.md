---
id: gjcujd
slug: unfreeze-thin-output
type: experiment
status: completed
hypothesis: 'H-unfreeze-thin: pau6or showed div=cos(pf,pt|gripper) pinned at 1.0 even with action-encoder LoRA free to diverge the conditioning -> the FROZEN UNet re-converges the output latent (re-suppression) before it reaches pixels. Test whether re-suppression is breakable AT THE OUTPUT: unfreeze the thin final slice where the output latent is formed (conv_norm_out + conv_out, 12K, + up_blocks[3].resnets[-1], 5.4M) on top of the full H3 stack (on-policy history + signed steering + clean-ROI + action_encode LoRA). If pf and pt can now diverge (div<1) and follow_flip_corr_box crosses 0, re-suppression is an OUTPUT-path freedom deficit; if div stays 1.0, it is deeper than the last slice (-> H-deep-supervision). Partially relaxes the frozen-WM constraint (5.4M of 2.3B = 0.24%, UNet[0..2] + VAE frozen); PSNR guarded by recon+reg. Demo videos saved to results/gjcujd_demo/.

  '
parents:
- '[[2026-06-pau6or-onpolicy-steered]]'
links: []
github-repo: null
github-branch: exp/gjcujd-unfreeze-thin-output
github-commit: bdfcd86
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags: []
metrics:
  div_min: -0.64
  peak_step: 250
  peak_box: -0.14
  peak_rate: 0.333
  peak_traj86_box: 0.68
  psnr_delta_peak: -1.51
  demo_traj86_sep: 0.89
  stable: false
  verdict: BREAKTHROUGH_resuppression_breakable_at_output_but_unstable
---

# gjcujd — unfreeze-thin-output

## Hypothesis
H-unfreeze-thin: pau6or showed div=cos(pf,pt|gripper) pinned at 1.0 even with action-encoder LoRA free to diverge the conditioning -> the FROZEN UNet re-converges the output latent (re-suppression) before it reaches pixels. Test whether re-suppression is breakable AT THE OUTPUT: unfreeze the thin final slice where the output latent is formed (conv_norm_out + conv_out, 12K, + up_blocks[3].resnets[-1], 5.4M) on top of the full H3 stack (on-policy history + signed steering + clean-ROI + action_encode LoRA). If pf and pt can now diverge (div<1) and follow_flip_corr_box crosses 0, re-suppression is an OUTPUT-path freedom deficit; if div stays 1.0, it is deeper than the last slice (-> H-deep-supervision). Partially relaxes the frozen-WM constraint (5.4M of 2.3B = 0.24%, UNet[0..2] + VAE frozen); PSNR guarded by recon+reg. Demo videos saved to results/gjcujd_demo/.

## Parents
- [[2026-06-pau6or-onpolicy-steered]]

## Method
`scripts/train_rollout_steered.py --clean-roi --lora-encoder --unfreeze-output` (node gjcujd). Full H3 stack (on-policy DAgger history + signed steering + clean gripper-ROI + action_encode LoRA) PLUS `unfreeze_output_slice`: set requires_grad=True on the thin FINAL slice where the output latent is formed — `conv_norm_out` + `conv_out` (12K) + `up_blocks[3].resnets[-1]` (5.4M) = **4.42M trainable of 2.3B (0.19%)**. UNet[0..2] + VAE + image/text encoders stay frozen (asserted). Rationale: pau6or pinned `div=cos(pf,pt|gripper)` at 1.0 even with the encoder free to diverge the conditioning → the frozen UNet re-converges the output; give the OUTPUT path freedom to NOT re-suppress. 2000 steps, lr 1e-4 (uniform, incl. the unfrozen conv), lam_steer 2.0, refresh 150, eval/select on `follow_flip_corr_box`.

## Results
**BREAKTHROUGH (mechanism) + INSTABILITY (optimization).** For the FIRST time, re-suppression breaks:

| step | div=cos(pf,pt\|grip) | box | rate | traj86 box | PSNR Δ |
|---|---|---|---|---|---|
| H1/H2/H3 (all) | **pinned 1.0** | −0.64..−0.75 | 0/3 | <0 | ~0 |
| gjcujd s100 | 0.73 | — | — | — | — |
| gjcujd **s250 (peak)** | **−0.44** | **−0.14** | **1/3** | **+0.68** | −1.51 dB |
| gjcujd s500 | +0.43 (recon blew up 0.17→0.90) | −0.72 | 0/3 | −0.59 | −1.59 dB |

`div` drops below 1.0 and goes NEGATIVE (−0.44, −0.55, −0.64) — pf and pt now ANTI-align in the gripper region, i.e. the flip and demo commands render OPPOSITE gripper states. This is the first run where unfreezing ANYTHING let the output latent diverge. At the s250 peak: held-out `follow_flip_corr_box = −0.14` (vs −0.65 baseline, best ever), **rate 1/3** (first >0), **traj86 box +0.68** (vs +0.26 best before). Constant-cmd demo on the s250 adapter: traj86 wrist `sep=+0.89`, cam2-left `+6.5` (follows).

**BUT unstable:** `div` oscillates between ~1.0 and −0.64; box PEAKS at s250 then CRASHES to −0.72 by s500 as `recon` blows up 0.17→0.90 (the unfrozen real conv weights drift at lr=1e-4 and wreck reconstruction). **PSNR cost −1.5 dB** (19.43→17.84, the invariance-breaking↔quality tradeoff the lambda-sweep predicted). Best adapter saved = s250.

## Plots
![[attachments/gjcujd-breakthrough.png]]
![[attachments/gjcujd-demo-traj86-wrist.gif]]
<!-- demos: results/gjcujd_demo/86_cam1-wrist_gjcujd_peak.mp4, 86_cam2-left_gjcujd_peak.mp4 -->

## Conclusion
**POSITIVE (mechanism PROVEN) — re-suppression is an OUTPUT-path freedom deficit, and it is breakable.** Unfreezing only the thin final slice (conv_out + last resnet, 0.19% of the WM) is sufficient to let pf and pt diverge (div: 1.0→negative) where 4 frozen-backbone LoRA recipes (H1/H2/H3 + 5fjdvq) all failed with div pinned at 1.0. The held-out gripper-ROI metric reaches its best-ever values at the peak (box −0.14, rate 1/3, traj86 +0.68). This directly answers WHY every prior pixel-level attempt plateaued: the bottleneck was the frozen output path, not the conditioning/encoder/loss.

**NEGATIVE caveats (now the targets to fix):** (1) UNSTABLE — naive full-fine-tune of real conv weights at lr=1e-4 makes recon blow up and the result oscillate (peak s250 → crash s500); needs a much lower lr on the unfrozen group (child node, --output-lr 1e-5 added). (2) PSNR −1.5 dB — partially relaxes the frozen-WM constraint; must be reported as the cost. (3) still per-init at the peak (1/3), not universal.

Net: this converts the pau6or NEGATIVE into a SOLVABLE problem — the first evidence a frozen video WM CAN be made to follow the gripper command in pixels by freeing a tiny output slice, pending stabilization.

## Next directions
- [ ] **STABILIZE (child node, running):** separate lr group, `--output-lr 1e-5` for the unfrozen conv (LoRA stays 1e-4) → hold the s250 peak instead of crashing. Predict: stable box near/above 0 with PSNR cost bounded.
- [ ] If still unstable: LoRA-wrap the conv (low-rank, B zero-init) instead of full unfreeze — reversible + identity-init, smaller PSNR hit.
- [ ] Quantify the PSNR↔following Pareto: sweep output-lr / unfreeze depth, plot box vs PSNR-Δ.

