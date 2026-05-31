---
id: i4ptty
slug: h1d-dropout-removes-shortcut
type: experiment
status: negative
hypothesis: |
  Action-dropout + counterfactual hinge break the visual->gripper shortcut and induce genuine command-following, when the propagation path is a small cross-attn LoRA adapter (UNet weights frozen) trained with a SINGLE-timestep diffusion forward (no rollout backprop). Train grip_mlp + cross-attn LoRA adapter + aux_head with (a) aux loss (signal), (b) counterfactual hinge forcing aux/mid_block readout to diverge under flipped gripper command, (c) action-dropout (learned null embedding) + optional gripper-region context mask to remove the visual proxy. Predicts cos(demo,flip) drops substantially (toward btwgsb -0.34) AND, unlike pure contrastive LoRA, the aux readout flips correctly under command flip on held-out (command-following, not memorization). Falsifiable: if masking the visual proxy yields NO improvement in command-following, the mechanism is not causal-confusion (H1d false); if cos stays ~0.998 the frozen-adapter path cannot propagate command signal.
parents: ["[[2026-05-191e7h-h1c-aux-alone-not-command]]"]
links: []
github-repo: null
github-branch: exp/i4ptty-h1d-dropout-removes-shortcut
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: 2026-05-31
tags: [negative-result, causal-confusion-falsified, counterfactual, action-dropout, lora-adapter]
metrics:
  baseline_cos: 0.99905
  c1_full_cos_demo_flip: 0.99735
  c1_command_following_acc: 0.0
  c2_visualmask_cos_demo_flip: 0.99341
  c2_command_following_acc: 0.0
  c3_nocf_cos_demo_flip: 0.89395
  c3_command_following_acc: 0.25
  proxy_mask_command_following_delta: 0.0
  c1_psnr_proxy_db: 17.18
  c3_psnr_proxy_db: 7.0
  lora_params: 41016
  verdict: NEGATIVE_causal-confusion-falsified
---

# i4ptty — h1d-dropout-removes-shortcut

## Hypothesis
Action-dropout + counterfactual hinge break the visual->gripper shortcut and induce genuine command-following, when the propagation path is a small cross-attn LoRA adapter (UNet weights frozen) trained with a SINGLE-timestep diffusion forward (no rollout backprop). Train grip_mlp + cross-attn LoRA adapter + aux_head with (a) aux loss (signal), (b) counterfactual hinge forcing aux/mid_block readout to diverge under flipped gripper command, (c) action-dropout (learned null embedding) + optional gripper-region context mask to remove the visual proxy. Predicts cos(demo,flip) drops substantially (toward btwgsb -0.34) AND, unlike pure contrastive LoRA, the aux readout flips correctly under command flip on held-out (command-following, not memorization). Falsifiable: if masking the visual proxy yields NO improvement in command-following, the mechanism is not causal-confusion (H1d false); if cos stays ~0.998 the frozen-adapter path cannot propagate command signal.

## Parents
- [[2026-05-191e7h-h1c-aux-alone-not-command]]

## Method
`scripts/gripper_aux_h1d.py` (commit 1f20dc3, env `ctrl-world`, GPU 0). Rank-8 LoRA (41,016
params) on the three `action_encode` Linear layers (UNet base / VAE / text FROZEN — adapters
only, constraint-respecting) + grip_mlp + aux_head. Faithful single-timestep EDM forward lifted
from `CrtlWorld.forward` (sample σ, noise the real future-latent target, ONE differentiable UNet
forward, mid_block hook; backward verified to reach LoRA, grad-norm 0.41). Loss = λ_diff·L_diff +
λ_aux·L_aux + λ_cf·counterfactual_hinge(aux_oc demo vs flipped cmd, shared σ+noise) + action-
dropout (NullActionEmbed, p=0.3). Three conditions on held-out {86,17}: **C1** full; **C2** +mask
gripper visual proxy (wrist rows 48–71); **C3** no-counterfactual. Eval via the REAL frozen-UNet
autoregressive rollout (`extract_per_chunk`) with LoRA active.
Approximated (honest): single-timestep history seed = first-eef-repeated (not full AR history
buffer); PSNR = pooled-mid_block representational-drift proxy, not pixel-space VAE PSNR.

## Results
Held-out {86,17}, measured baseline cos = 0.99905:

| condition | cos(demo,flip) | command_following_acc | PSNR-proxy Δ (dB) |
|---|---|---|---|
| C1 full (aux+cf+dropout) | 0.99735 | **0/8 = 0.00** | 17.18 |
| C2 + visual-mask | 0.99341 | **0/8 = 0.00** | 16.89 |
| C3 no-counterfactual | 0.89395 | 0.25 | 7.00 |

- **cos stays at baseline** for C1/C2 (≫0.95) → the command does NOT reach mid_block through a
  frozen-UNet adapter under this objective. Per-chunk readouts identical under flip (C1 traj17
  oc_demo≈oc_flip to 2 decimals), reproducing the H1c signature.
- **Proxy-mask contrast = +0.000** (C2 − C1) → masking the visual proxy gives NO command-following
  improvement → **the causal-confusion / shortcut hypothesis is FALSIFIED.**
- C3's cos drop (0.894) is degenerate: weak near-zero aux logits flip sign by noise, at 7 dB cost.
- During training L_aux collapsed to ~0.002 and L_cf oscillated 0↔0.99 (never stably minimized).

## Plots
<!-- results/gripper_aux_h1d.{json,md} -->

## Conclusion
**NEGATIVE — H1d (and the build-plan's causal-confusion / supervisory-pressure mechanism) is not
supported.** Removing the visual proxy changed nothing, so gripper-blindness is NOT a
visual->gripper shortcut that aux+counterfactual+dropout can break. This cleanly falsifies a
hypothesis the build plan treated as load-bearing. It also sharpens the positive story: the
WORKING fix remains [[2026-05-btwgsb-lora-action-encoder-resensitize]]'s DIRECT contrastive
feature separation — the aux+counterfactual recipe does not reproduce it, because L_aux trivially
satisfies and provides no separating gradient. Pairs with [[2026-05-191e7h-h1c-aux-alone-not-command]]
(aux signal alone insufficient): adding signal — by aux OR by counterfactual — is not the lever;
direct feature-space separation pressure is. Caveat: the cos-no-drop arm is partly confounded by
L_aux collapse / single-timestep history-seed approximation; the proxy-mask falsification is the
robust, primary result. Recorded as an honest negative (cf. Phase-H discipline).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
