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
date-completed: 2026-06-02
tags: [gated-residual, roi-mask, psnr-decouple, frozen-anchor, irreducible-tradeoff, negative]
metrics:
  baseline_box: -0.64
  baseline_psnr: 19.4
  gjcujd_ref_box: -0.14
  gjcujd_ref_psnr_delta: -1.51
  nxswl9_ref_box: -0.68
  nxswl9_ref_psnr_delta: 0.11
  B_box: -0.65
  B_psnr_delta: -1.81
  A_box: -0.62
  A_psnr_delta: -2.81
  B2_box: -0.61
  B2_psnr_best: -0.77
  combo_box: -0.73
  combo_psnr_best: -1.18
  follow_flip_rate: 0.0
  B2_demo_traj86_sep: 3.53
  B2_demo_traj21_sep: -0.72
  verdict: NEGATIVE_aggregate_irreducible_tradeoff_BUT_per_init_following_at_lower_psnr_cost
---

# itlzrc — gated-residual

## Hypothesis
(see frontmatter) Decouple pixel-level gripper-following from PSNR by confining the
re-suppression-breaking output freedom (gjcujd) to the gripper ROI in latent space.
Variant B (frozen-anchor preservation loss) first, Variant A (gated tail blend) second.

## Parents
- [[2026-06-gjcujd-unfreeze-thin-output]]

## Method
`scripts/train_rollout_gated.py` (extends gjcujd's `train_rollout_steered.py`) + `scripts/gated_tail.py`
(monkeypatch). Goal: decouple held-out gripper-ROI following (`follow_flip_corr_box`) from passive-rollout
PSNR by confining the re-suppression-breaking output-slice freedom (conv_norm_out+conv_out+up_blocks[3].resnets[-1],
4.42M) to the gripper ROI in latent space. Two mechanisms, run as a 4-rung ablation on top of the gjcujd
stack (on-policy DAgger + signed steering + clean gripper-ROI + action_encode LoRA, output-lr 1e-4), each
designed by a plan subagent and implemented by parallel impl subagents (3 disjoint files; reviewer-fixed one
autograd version-counter bug by reordering the frozen-reference forward before the trained graph):
- **B (`--preserve-anchor`)**: replace `loss_reg` with a frozen-WM preservation loss `||pred−pred_frozen||²(1−ROI)`,
  anchoring BOTH pt,pf OUTSIDE the ROI. `pred_frozen` = a SHARED-NOISE weight-swap forward (snapshot trainable
  params at init; per step swap→frozen, forward on the SAME EDM noise via `forward_two_commands_shared`, swap back).
- **A (`--gated-blend`)**: monkeypatch `unet.forward` to blend `out = M_bin·trained_tail + (1−M_bin)·frozen_tail`
  (deep-copied frozen `{up_blocks[3],conv_norm_out,conv_out}`), so OUTSIDE the ROI the output is bitwise-frozen at
  EVERY rollout step (PSNR rollout-safe by construction). Verified init-equality: baseline PSNR with blend = 19.38 dB.
- **B2 (`--anchor-pt-all`)**: pin the TRUE-command pt to the frozen WM EVERYWHERE (inside+outside ROI), let only pf
  diverge inside the ROI (PSNR is measured with the true command → pinning pt preserves it).
- **combo (A+B2)**: gated blend (outside-ROI frozen) + pt-anchor inside ROI.
Eval/select on held-out gripper-ROI `follow_flip_corr_box`; PSNR on 8 passive trajs via 25-step autoregressive
rollout. `scripts/plot_itlzrc_tradeoff.py` builds the Pareto figure.

## Results
The invariance↔quality tradeoff at the frozen-WM output is **irreducible** — no configuration reaches the win
region (following ↑ AND PSNR Δ ≈ 0):

| run | mechanism | peak box (follow) | PSNR Δ there | best PSNR Δ | div (in-ROI) |
|---|---|---|---|---|---|
| frozen baseline | — | −0.64 | 0 | 0 | 1.0 |
| **gjcujd** (ref) | unfreeze, no constraint | **−0.14** | −1.51 | −1.51 | →−0.44 (breaks) |
| **nxswl9** (ref) | output-lr 1e-5 | −0.68 | +0.11 | **+0.11** | pinned 0.97 |
| B | anchor outside-ROI | −0.65 | −1.81 | −1.81 | breaks then crashes |
| A | gated blend, ROI free | −0.62 | −2.81 | −2.81 | breaks, recon blows up |
| B2 | anchor pt everywhere | −0.61 | −1.72 | −0.77 | re-pins ~1.0 |
| combo | gated + pt-anchor | −0.73 | −2.29 | −1.18 | re-pins 1.0000 |

Two horns, no escape: (1) **break re-suppression** (gjcujd/B/A: div→negative, following flickers) → PSNR
−1.5..−2.8 dB + eventual recon blow-up; (2) **preserve PSNR** (nxswl9/B2/combo: strong anchor or low lr) →
div re-pins to ~1.0 → following stays at the −0.65 baseline. The anchored runs (B2/combo) slowly recover PSNR
(−1.7→−0.8) but only by holding the weights near-frozen, which also kills the flip divergence.

Decisive diagnostics:
- **combo s200**: `preserve`=0.003 (pt pinned to frozen on single-step windows) yet rollout **PSNR=−2.3 dB** — the
  single-step training anchor CANNOT control the 25-step autoregressive passive rollout (the `u31z7y`
  train-proxy≠rollout barrier, now at the pixel level).
- **A**: gated blend preserves PSNR outside the ROI by construction, but the anatomical gripper ROI is ~35% of the
  latent and its tail degrades (+ decode spread) → −2.8 dB; the tail also blew up recon by s400.
- The mechanism is structural: pf (flip) and pt (true) are the SAME weights with different inputs, so the flip
  cannot be given freedom independent of the true rendering.

## Plots
![[attachments/itlzrc-tradeoff.png]]
<!-- demo: results/itlzrc_demo/86_cam1-wrist_itlzrc_b2_anchor.mp4 (B2: PSNR-recovered, following flat) vs
     results/gjcujd_demo/ (gjcujd: transient following, sep +0.89) -->

## Conclusion
**NEGATIVE for stable PSNR-preserving pixel-level following — the invariance↔quality tradeoff is irreducible at
the frozen-WM output.** Confining the re-suppression-breaking freedom to the gripper ROI (architecturally via a
gated tail blend, or via a frozen-anchor loss) does NOT decouple following from PSNR: (1) breaking the frozen
tail's re-suppression requires output-weight movement that degrades the 25-step passive rollout by ≥1.5 dB, and
single-step latent anchors cannot control that rollout (u31z7y barrier); (2) preserving PSNR (anchor/low-lr)
re-pins re-suppression and kills the flip divergence, because pf and pt share weights. gjcujd's transient
single-init following (traj86 box +0.68, demo sep +0.89) stands as the existence proof that the blindness is
breakable, but NOT stably, universally, or quality-preservingly under the frozen-WM constraint.

**Per-init caveat (the constant-command demo reveals more than the aggregate flip metric).** The strict per-frame
`follow_flip_corr_box` is noisy and dominated by non-following trajs (rate 0/3). The cleaner constant-command demo
(`demo_following.py`: roll out gripper=OPEN-all vs CLOSE-all, project the ROI onto the GT openness template) shows
the B2 adapter DOES follow on traj86 — `sep(closedness_CLOSE−OPEN) = +3.53` (wrist) — at only **−0.77 dB PSNR**,
the best PSNR↔following point of the whole line (gjcujd's traj86 was +0.89 at −1.5 dB and crashed). traj21 stays
blind (`sep = −0.72`), confirming the following is **per-init, not universal** (same split as pau6or). So the
honest statement is: per-init pixel-level command-following is achievable at a modest, stable PSNR cost (B2,
−0.77 dB), but UNIVERSAL following is not, and the aggregate metric stays at baseline.

This EXTENDS pau6or and closes the pixel-level output-unfreezing line, and it RE-ANCHORS the paper on the existing
A* result: the **feature-space** fix (cross-WM token injection, `xn0hwc`, cos −0.956, PSNR 0 dB) works precisely
because it never touches the frozen generative path — the wall this pixel-line maps is the one the feature-line
walks around. For the paper: report the tradeoff Pareto (this node) as the quantitative characterization of why
pixel-level command-following needs either generative-path unfreezing (quality cost) or feature-space oracle
injection (the chosen fix).

## Next directions
- [ ] <fill khi /exp-plan>
