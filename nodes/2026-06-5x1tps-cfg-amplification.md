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

## Follow-up: sign diagnostic + multi-seed box sweep (gripper_cfg_eval.py)
To resolve WHY following is sign-unstable, measured the SIGNED projection of the model's own output
gripper difference `proj = <pred_close-pred_open|ROI, d|ROI>/||d|ROI||` (proj>0 = openness-correct),
3 seeds, two NO-pixel-loss configs:
- **frozen+enc** (frozen UNet + btwgsb action_encode LoRA only, no slice): proj 86=+0.19±0.23, 21=−0.17±0.26,
  13=+1.4±1.3 — **sign-CHAOTIC** (huge per-seed variance) → the frozen model's gripper conditioning is
  scrambled; pure CFG on frozen amplifies noise.
- **gjcujd** (output-slice): proj 86=+0.97±0.26, 21=+0.52±0.25, 13=**−1.07**±0.24 — the slice gives a STRONG,
  STABLE per-init sign, but it is **per-init correct (86,21) or INVERTED (13)**.

Multi-seed box sweep (gjcujd, follow_flip_corr_box, w∈{1,8,16}): box_overall −0.44 / +0.19 / +0.04;
sign_consistency 1/3 → 2/3 → 2/3; **PSNR FLAT (17.90/17.82/17.91, Δ≤0.08); sharpR ~1.0-1.4 (no blur)**.
Per-init box is WILD (86 +0.81 / 21 −0.72 / 13 +0.04 at w=16) AND box (flip-trajectory temporal corr) DISAGREES
with the constant-cmd sep per traj (86 box+0.81/sep−3.9; 21 box−0.72/sep+6.2) — i.e. the high-w response is
**NON-MONOTONE**: the model tracks gripper TRANSITIONS (temporal) but not ABSOLUTE open vs close, and amplifying
extrapolates this unstably. Script auto-verdict = BRANCH 3 (conditioning scrambled at output, CFG amplifies noise).

## Updated conclusion
Two robust facts: **(1) quality is FREE** (PSNR flat to w=16, sharp) — the PSNR↔following Pareto is dead on the
cost axis; **(2) the obstacle is the model's SCRAMBLED, NON-MONOTONE gripper conditioning at the output** —
there is no clean sign-correct signal to amplify (frozen+enc chaotic; slice stable-but-per-init-signed). CFG
amplifies whatever sign exists, including inversions. So pure inference-time amplification does NOT yield clean
controllable following. The remaining NO-pixel-loss lever is a feature-contrastive SIGN/MONOTONICITY fix
(rank the openness readout across g, or align the output difference with the model's sign-correct mid_block).
This converges with the project thesis: the FEATURE-space fix (xn0hwc, cos −0.956, PSNR 0) is robust precisely
because it never relies on the scrambled output path.

## Next directions
- [ ] Feature-contrastive monotonicity supervision (no pixel loss): rank rendered openness vs commanded g.
- [ ] OR consolidate: quality-free + the scrambled-conditioning characterization is a complete paper result.
