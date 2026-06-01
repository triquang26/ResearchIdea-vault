---
id: pau6or
slug: onpolicy-steered
type: experiment
status: completed
hypothesis: 'On-policy history (5fjdvq) removes the regression but plateaus at follow_flip_corr ~ -0.70 because the unsigned cosine divergence has no preferred DIRECTION (mad rises while corr stays negative). kzo29v''s signed steering term -cos(pf-pt.detach() | M, sign(g_flip-g_demo)*d | M) gives the divergence a direction but oscillates on GT (teacher-forced) history. COMPOSE both: on-policy drifted history (stability) + signed steering (direction). Predict: held-out gripper-localized follow_flip_corr_box (the un-confounded metric from 7gaqg3) converges STABLY above 0 on >=2/3 trajs, PSNR preserved. The ONLY change vs 5fjdvq is the added lam_steer term; the only change vs kzo29v is the history distribution.

  '
parents:
- '[[2026-06-7gaqg3-metric-confound-audit]]'
links: []
github-repo: null
github-branch: exp/pau6or-onpolicy-steered
github-commit: 43a7ab1
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags: []
metrics:
  H1_box_last: -0.73
  H2_box_last: -0.64
  H3_box_last: -0.75
  follow_flip_rate: 0.0
  div_pinned: 1.0
  demo_traj86_sep: 0.84
  verdict: NEGATIVE_frozen_unet_resuppression_pixel_level
---

# pau6or — onpolicy-steered

## Hypothesis
On-policy history (5fjdvq) removes the regression but plateaus at follow_flip_corr ~ -0.70 because the unsigned cosine divergence has no preferred DIRECTION (mad rises while corr stays negative). kzo29v's signed steering term -cos(pf-pt.detach() | M, sign(g_flip-g_demo)*d | M) gives the divergence a direction but oscillates on GT (teacher-forced) history. COMPOSE both: on-policy drifted history (stability) + signed steering (direction). Predict: held-out gripper-localized follow_flip_corr_box (the un-confounded metric from 7gaqg3) converges STABLY above 0 on >=2/3 trajs, PSNR preserved. The ONLY change vs 5fjdvq is the added lam_steer term; the only change vs kzo29v is the history distribution.

## Parents
- [[2026-06-7gaqg3-metric-confound-audit]]

## Method
`scripts/train_rollout_steered.py`. A 3-rung ablation, each adding ONE fix to the on-policy DAgger recipe (5fjdvq), all sharing: LoRA rank-16 up_blocks[1,2] cross-attn, on-policy drifted history refreshed every 150 steps, shared-noise counterfactual loss `recon(GT-fut) + lam_div·Σ w_t cos(pf|M,pt|M) + lam_steer·Σ w_t (−cos(delta|M, s_t·d|M)) + lam_reg·||pf−pt||²(1−M)`, signed steering `delta=pf−pt.detach()`, `s_t=sign(g_flip−g_demo)`, `d`=per-traj GT high-g−low-g latent dir, lam_div=1 lam_steer=2 lam_reg=0.5, 2000 steps. **Eval = the un-confounded gripper-ROI `follow_flip_corr_box` (7gaqg3), the selection metric.**

- **H1** `results/rollout_steered/`: on-policy + signed steering, ORIGINAL mask `M=gripper_region_weight` (the arm-confounded |mean(g-hi)−mean(g-lo)| latent).
- **H2** `--clean-roi` `results/rollout_steered_cleanroi/`: replaces M with `latent_gripper_box` (per-view lower-center anatomical ROI AND-ed with the data-adaptive template) → kills the arm confound IN THE LOSS (steering+div both `*M`).
- **H3** `--clean-roi --lora-encoder` `results/rollout_steered_h3/`: ALSO LoRA the `action_encoder.action_encode` (the btwgsb hero locus, +41,016 params) so demo-vs-flip CONDITIONING can diverge end-to-end — testing the encoder-bottleneck hypothesis. UNet frozen throughout.

Also `scripts/demo_following.py`: constant-OPEN vs constant-CLOSE rollout on held-out traj86 (corrected DROID labels 0=open/0.991=closed), projecting frames in the gripper ROI onto the GT openness template → per-frame closedness; `sep=mean(closedness_CLOSE−closedness_OPEN)`, >0 = follows.

## Results
held-out follow_flip_corr_box (gripper-ROI, base ≈ −0.6..−0.7), checkpoints s250/500/750:

| rung | fix added | box @s250/500/750 | div (cos pf,pt \|M) |
|---|---|---|---|
| H1 | +confounded mask | −0.66 / −0.65 / −0.73 | ~0.99 |
| H2 | +clean gripper-ROI | −0.67 / −0.68 / −0.64 | ~1.00 |
| H3 | +encoder LoRA (btwgsb) | −0.69 / −0.74 / −0.75 | **1.0000** |

**ALL THREE PLATEAU < 0 — none cross into following, none distinguishable (the 3-traj box metric has ±0.10 run-to-run noise; the identical-init baselines themselves span −0.60..−0.70).** follow_flip_rate=0/3 at every checkpoint; PSNR preserved (Δ within ±0.10 dB, UNet frozen). mad rises then flattens (~0.025–0.035) = diverging in magnitude but NOT in the commanded direction.

**The decisive diagnostic is `div` pinned at ~1.0 (exactly 1.0000 in H3):** even with the action-encoder LoRA FREE to make enc(demo)≠enc(flip), the flip and true predictions stay IDENTICAL in the gripper region. The frozen UNet re-converges the output latent — the same "frozen-UNet re-suppression" barrier the feature-space line hit (u31z7y, lambda-sweep), now confirmed at the PIXEL/output-latent level. The encoder can separate; the output path erases it.

**The one positive following result is the 5fjdvq on-policy adapter itself (NOT the steered rungs):** constant-command demo on held-out traj86, gripper ROI, `sep(closedness_CLOSE − closedness_OPEN) = +0.84` — a large, clean separation (the constant-command readout is far less noisy than the per-frame flip correlation, which read +0.26 on the same adapter/traj). So the WM CAN be driven to render gripper open vs closed on command for a held-out init — but only on a SUBSET of trajs (traj21 stays blind), and adding steering/clean-ROI/encoder-LoRA did NOT make it more universal or stable.

## Plots
![[attachments/pau6or-ablation.png]]
![[attachments/pau6or-demo-traj86-wrist.gif]]

## Conclusion
**NEGATIVE for the stated hypothesis — stable, universal pixel-level command-following is NOT achieved by any LoRA recipe under the frozen-WM constraint.** On-policy history + signed steering + de-confounded loss + encoder re-sensitization (the btwgsb locus) all plateau below 0 on the honest gripper-ROI metric, indistinguishable within 3-traj noise. The mechanism is pinned down: `div`≈1.0 means the FROZEN UNet re-suppresses any open/close separation the conditioning carries before it reaches the output latent — the identical barrier the feature-space ablation chain found (u31z7y / lambda-sweep / ud2vlq), now demonstrated at the pixel level and independent of where you intervene upstream. This RESPECTS and EXTENDS the project thesis: a frozen video WM cannot be made to follow the gripper command in pixels without either unfreezing the generative path (violates the constraint) or oracle-label token injection in feature space (xn0hwc, not pixel-level).

Two genuine positives stand: (1) node 7gaqg3 — the global follow_flip_corr is arm-confounded, so prior −0.70 plateaus were partly a measurement artifact and the honest gripper-ROI metric is the right one; (2) the 5fjdvq on-policy adapter DOES drive a clean +0.84 closedness separation on held-out traj86 (the WM has the latent capacity for THIS init), proving the blindness is not absolute but per-init/per-traj and not stably trainable with a frozen backbone.

## Next directions
- [ ] The frozen-UNet output re-suppression (div≈1.0) is the irreducible barrier — any next pixel-level attempt must touch the generative path (unfreeze a thin output slice) or accept feature-space + oracle token injection. Both already characterized elsewhere in the DAG.
- [ ] Metric power: 3 held-out trajs give ±0.10 noise. To make any small training effect resolvable, need more held-out active-gripper trajs and/or multi-seed rollout averaging.
- [ ] Replace the fixed gripper box with a per-traj command-sensitivity mask (|const-open − const-close|) to fix the WEAK-readout trajs (7gaqg3 follow-up).

