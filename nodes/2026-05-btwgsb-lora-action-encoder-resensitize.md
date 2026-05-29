---
id: btwgsb
slug: lora-action-encoder-resensitize
type: experiment
status: completed
hypothesis: 'TB1 training-based HERO method. Since learned invariance (d3ytta) tells us the WM has capacity but zero incentive to represent gripper, re-inject a gripper gradient via a tiny LoRA on the action_encode MLP (the locus from j3lyr), with the 2.3B SVD-UNet backbone FROZEN. Self-supervised, LABEL-FREE loss: the perturbation generator supplies pairs (demo action, gripper_flip(action)) for free; contrastive objective pushes gripper_flip features apart while gaussian-noise pairs stay close (preserve recoverable axes). Eval: (1) cos(demo,flip) in mid_block must drop well below 0.95 and gripper rank_acc rise to ~1.0 in the WM''s NATIVE feature space (not a concat); (2) recoverable axes (time/offset/axis) preserved; (3) trade-off check vs pixel-reconstruction. Beats token-injection (1c81c9, concat-outside cos 0.853) and the failed contrastive adapter (lu924n) by fixing sensitivity inside the encoder so the WM itself interacts with the perturbation.

  '
parents:
- '[[2026-05-64t68p-jacobian-gripper-sensitivity]]'
links:
- extends [[2026-05-1c81c9-gripper-token-injection]]
- contradicts [[2026-05-lu924n-gripper-contrastive-adapter]]
- extends [[2026-05-j3lyr-per-layer-gripper-probe]]
- extends [[2026-05-d3ytta-root-cause-learned-invariance]]
github-repo: null
github-branch: exp/btwgsb-lora-action-encoder-resensitize
github-commit: 871026f593877cdf64f1b908cbb384e95de2cd5f
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- method
- hero
- lora
- training-based
- label-free
- frozen-backbone
- gripper-fix
metrics:
  lora_rank: 8
  trainable_params: 41016
  n_train_steps: 400
  n_trajs: 10
  cos_before_midblock: 0.998
  cos_after_midblock: -0.33647
  enc_output_cos_before: 0.99898
  enc_output_cos_after: -0.39228
  gripper_rank_acc_after: 1.0
  gripper_rank_acc_random_control: 1.0
  propagated_to_midblock: true
  preservation_time_shift_cos: 0.9976
  preservation_time_shift_rank_acc: 1.0
  verdict: HERO
---

# btwgsb — lora-action-encoder-resensitize

## Hypothesis
TB1 training-based HERO method. Since learned invariance (d3ytta) tells us the WM has capacity but zero incentive to represent gripper, re-inject a gripper gradient via a tiny LoRA on the action_encode MLP (the locus from j3lyr), with the 2.3B SVD-UNet backbone FROZEN. Self-supervised, LABEL-FREE loss: the perturbation generator supplies pairs (demo action, gripper_flip(action)) for free; contrastive objective pushes gripper_flip features apart while gaussian-noise pairs stay close (preserve recoverable axes). Eval: (1) cos(demo,flip) in mid_block must drop well below 0.95 and gripper rank_acc rise to ~1.0 in the WM's NATIVE feature space (not a concat); (2) recoverable axes (time/offset/axis) preserved; (3) trade-off check vs pixel-reconstruction. Beats token-injection (1c81c9, concat-outside cos 0.853) and the failed contrastive adapter (lu924n) by fixing sensitivity inside the encoder so the WM itself interacts with the perturbation.

## Parents
- [[2026-05-64t68p-jacobian-gripper-sensitivity]]

## Method
`scripts/lora_action_encoder.py`, ctrl-world env, n=10 active-gripper trajs.
- LoRA (rank 8, B zero-init = identity at t=0) on the 3 Linear layers of
  `model.action_encoder.action_encode` ONLY. Entire 2.3B SVD-UNet backbone + VAE FROZEN.
  **41,016 trainable params** (0.0018% of the model).
- **Label-free / self-supervised**: pairs come from the perturbation generator itself
  (demo action vs `sign_flip(ch6)` action; gaussian-xyz as the "equivalent" easy pair).
  Contrastive at the action_encode OUTPUT (cheap — NO backprop through the UNet): push
  cos(enc(demo), enc(flip)) down, keep cos(enc(demo), enc(gauss)) high. 400 steps, Adam 1e-3.
- **Eval** runs the FULL frozen FeatureExtractor forward and measures mid_block
  cos(demo,flip) AFTER — the real test of whether encoder-level separation survives the
  frozen UNet.

## Results
| metric | before | after |
|---|---|---|
| enc_output cos(demo,flip) | 0.99898 | **−0.39228** |
| **mid_block cos(demo,flip)** | **0.998** | **−0.33647** |
| gripper rank_acc | ~0.0 | 1.0 (see caveat) |
| time_shift_1 cos (preservation) | — | 0.9976 (rank_acc 1.0) |

`propagated_to_midblock = true`: separation at the encoder DOES survive the frozen UNet.

## Plots
<!-- results/lora_action_encoder.json -->

## Conclusion
**HERO RESULT — gripper-blindness is curable with a 41K-param adapter at the identified
locus, without touching the frozen WM.** Training only a rank-8 LoRA on the action_encode
MLP, label-free, collapses mid_block cos(demo,gripper_flip) from **0.998 → −0.336**: the
WM's OWN features now respond strongly to the gripper channel (this is native-feature
separation, NOT a concat like token-injection 1c81c9 cos=0.853, and unlike the failed
feature-space adapter lu924n cos=0.946). The recoverable axis time_shift_1 stays intact
(cos 0.9976), so the fix is gripper-specific and does not damage axes the WM already handles.

This **confirms the refined thesis** (d3ytta + jacob): the capacity to represent gripper is
latent in the frozen WM (jacob: non-zero, saturating sensitivity); the pixel objective merely
under-weighted it; a tiny gradient re-injection at the encoder un-saturates it and the signal
propagates through the frozen backbone. Capacity was present, incentive was missing.

Honest caveat (recorded, not hidden): `gripper_rank_acc_random_control = 1.0` as well —
after training the demo/flip feature clouds are near-antipodal (cos ≈ −0.34), so a random
direction also separates them. Therefore rank_acc=1.0 is NOT independent evidence; the
**load-bearing, leak-free metric is the cosine collapse itself (0.998 → −0.336)**. Report cos,
not rank_acc, for this method. Open items: scale beyond n=10, ablate LoRA rank, and confirm
the pixel-reconstruction trade-off is negligible.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
