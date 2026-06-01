---
id: 5x1tps
slug: cfg-amplification
type: experiment
status: completed
hypothesis: |
  The 6-run itlzrc "Pareto" was measured with classifier-free guidance HARD-CODED OFF (guidance_scale=1.0 in every config/eval — config.py:57, pipeline gates CFG on >1.0). Standard controllable video-gen gets sharp following by AMPLIFYING the conditioning at inference (CFG), which we never did for the gripper. BUT a critique caught the trap: btwgsb's cos -0.34 is at mid_block (input side); CFG multiplies the difference at noise_pred (OUTPUT latent), and pau6or measured THAT as div~1.0 (frozen UNet re-converges it) — so CFG on the FROZEN UNet amplifies ~0. Test CONTRASTIVE gripper-CFG (pred = pred_flip + w*(pred_true-pred_flip), both in-distribution, no OOD null) ON the OUTPUT-UNFROZEN gjcujd model (where div breaks at output). Predict: amplifies the real output-ROI difference -> stronger SHARP following, refuting the Pareto on the quality axis.
parents: ["[[2026-06-gjcujd-unfreeze-thin-output]]"]
links: ["[[2026-06-itlzrc-gated-residual]]"]
github-repo: null
github-branch: exp/itlzrc-gated-residual
github-commit: 7d919a1
date-created: 2026-06-02
date-started: 2026-06-02
date-completed: 2026-06-02
tags: [classifier-free-guidance, inference-time, pareto-refuted-on-cost, direction-is-the-gap]
metrics:
  r_out_frozen: 0.123
  r_out_gjcujd: 0.22
  sharpness_ratio_all_w: 1.5
  psnr_delta_w8: 0.19
  sep86_w1: 0.5
  sep86_w6: 2.76
  sep86_w4: -0.19
  verdict: PARETO_REFUTED_ON_COST_amplification_free_but_direction_unstable
---

# 5x1tps — cfg-amplification

## Hypothesis
(see frontmatter) Contrastive gripper-CFG on the output-unfrozen model amplifies the real output-ROI
gripper difference; test whether it gives sharp following with no quality cost (refuting the itlzrc Pareto).

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]

## Method
`scripts/gripper_cfg_rollout.py` — a standalone autoregressive rollout (NO UNet monkeypatch, no pipeline
forward edit) that mirrors the Ctrl-World denoising loop but replaces the per-frame CFG ramp with a constant
CONTRASTIVE combine `pred = pred_neg + w*(pred_pos - pred_neg)`, pos = commanded gripper, neg = flipped
gripper — the two halves of one CFG-doubled batch, so noise/history/image-cond are provably shared and they
differ ONLY in the gripper channel. Model = gjcujd output-unfrozen (patch_lora_upblocks(16,(1,2)) +
patch_lora_action_encoder(8) + unfreeze_output_slice + load results/gjcujd/adapter_state.pt, 0 unexpected
keys). `--frozen` control = no adapter. Decisive PROBE first: output-ROI relative residual
`r = ||(pred_true-pred_flip)*M|| / ||pred_true*M||` (full 50-step denoise). Then a w-sweep on held-out
traj86 (follows) and traj21 (blind), measuring (A) constant-cmd sep, (B) gripper-ROI Laplacian-var sharpness
ratio vs GT, (C) passive PSNR.

## Results
**PROBE:** single-step residual is non-discriminative (~0.0046 both, GT-anchored x_t artifact). The honest
discriminator — the full-denoise OUTPUT-latent residual — gives **r_out_frozen=0.123 vs r_out_gjcujd=0.19-0.25**
(+58% with the output slice): the gripper difference at the output is non-zero and the slice raises it, so CFG
has something to amplify (gate passed).

**SWEEP (traj86 / traj21):**

| w | sep86 | sep21 | sharpR86 | PSNR | ΔPSNR |
|---|---|---|---|---|---|
| 1 | +0.53 | +0.12 | 1.50 | 17.70 | +0.00 |
| 3 | +0.13 | +0.07 | 1.54 | 17.73 | +0.03 |
| 6 | +2.76 | +0.85 | 1.58 | 17.89 | +0.19 |

Fine (traj86) w=1,2,4,8: sep = +0.39, +0.83, **−0.19**, +2.66.

**Two robust facts + one caveat:** (B)+(C) — **sharpness ~1.5×GT at EVERY w (no blur) and PSNR FLAT (|Δ|≤0.2dB
up to w=8).** Amplification is free — there is NO PSNR↔following cost on the inference knob. (A) — following
MAGNITUDE grows with w (sep +2.7 at w=6 vs +0.5 at w=1) but is **NON-MONOTONIC and SIGN-UNSTABLE** (sep=−0.19
at w=4): the output slice produces a gripper-dependent difference whose magnitude amplifies but whose DIRECTION
does not robustly track the command (matches gjcujd's training follow_flip_corr_box ending NEGATIVE).

## Plots
<!-- results/itlzrc_cfg_demo/cfg_sweep_summary.png, 86_frames_w_sweep.png, 86_wrist_w{1,3,6}.mp4 -->

## Conclusion
**The strict PSNR↔following Pareto is REFUTED ON THE COST AXIS: amplifying the gripper command at inference is
free (no blur, ~1.5×GT sharpness; PSNR flat to w=8).** The user was right — quality and following are not
antagonistic. BUT inference-time CFG alone does NOT deliver clean controllable following: it amplifies MAGNITUDE,
not DIRECTION, and the output-slice's gripper difference is not reliably sign-correct, so sep is non-monotonic.
**The missing ingredient is DIRECTION (sign-correct supervision), not magnitude, freedom, or quality.** This
routes directly to signed REAL-TARGET supervision: replace the magnitude-blind cosine steer (toward a rank-1
mean-difference direction) with an L2 target = the real openness-matched GT latent for the commanded gripper
state (exemplar-anchor, [[2026-06-p8p3u3-exemplar-anchor]]). CFG then amplifies a now-directional signal for free.

## Next directions
- [ ] Exemplar-anchor retrain (p8p3u3), then layer CFG amplification on top at eval (free following boost).
- [ ] Note the OOD-null caveat: gripper-neutral null is off-distribution; contrastive true-vs-flip null avoids it.
