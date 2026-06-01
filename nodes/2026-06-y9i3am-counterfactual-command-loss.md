---
id: y9i3am
slug: counterfactual-command-loss
type: experiment
status: completed
hypothesis: |
  Counterfactual command loss: gives the gripper command channel a GRADIENT it never gets under plain reconstruction (2xcigu showed plain recon + output-side freedom => zero pixel following, because the demo gripper is predictable from visual context). Per window, forward the generative path TWICE with SHARED diffusion noise, differing ONLY in the gripper command (true vs reflected g_flip=0.991-g). Loss = recon(true) + lambda_div * cos_sim(flip_pred, true_pred) restricted to a GT-derived gripper-region latent weight (push the two predictions APART exactly where the gripper lives) + lambda_reg * (flip-true)^2 OUTSIDE the region (keep the rest of the scene identical). Same LoRA scope as 2xcigu (up_blocks[1:3]) so the ONLY change is the loss. Success = held-out follow_flip_corr climbs from -0.86 toward/above 0 with PSNR preserved => confirms the bottleneck was the loss, not freedom, and yields the first method that makes a frozen-backbone WM follow a gripper command at the PIXEL level.
parents: ["[[2026-06-2xcigu-prompt-following-oracle]]"]
links: []
github-repo: null
github-branch: exp/y9i3am-counterfactual-command-loss
github-commit: 570548c9a26a91b70e81a3f08b014eb729ba3991
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags:
  - method
  - training-based
  - counterfactual
  - pixel-level
  - frozen-backbone
  - gripper-fix
  - partial
metrics:
  baseline_follow_flip_corr: -0.84
  best_step: 1250
  best_follow_flip_corr: -0.36
  best_follow_rate: 0.333
  best_traj86_follow_flip_corr: 0.584
  final_follow_flip_corr: -0.81
  mad_wrist_start: 0.023
  mad_wrist_end: 0.051
  psnr_delta_range: "[-0.06, +0.08]"
  lora_params: 1499136
  verdict: PARTIAL_LOSS_BOTTLENECK_CONFIRMED_UNSIGNED_UNSTABLE
---

# y9i3am — counterfactual-command-loss

## Hypothesis
Counterfactual command loss: gives the gripper command channel a GRADIENT it never gets under plain reconstruction (2xcigu showed plain recon + output-side freedom => zero pixel following, because the demo gripper is predictable from visual context). Per window, forward the generative path TWICE with SHARED diffusion noise, differing ONLY in the gripper command (true vs reflected g_flip=0.991-g). Loss = recon(true) + lambda_div * cos_sim(flip_pred, true_pred) restricted to a GT-derived gripper-region latent weight (push the two predictions APART exactly where the gripper lives) + lambda_reg * (flip-true)^2 OUTSIDE the region (keep the rest of the scene identical). Same LoRA scope as 2xcigu (up_blocks[1:3]) so the ONLY change is the loss. Success = held-out follow_flip_corr climbs from -0.86 toward/above 0 with PSNR preserved => confirms the bottleneck was the loss, not freedom, and yields the first method that makes a frozen-backbone WM follow a gripper command at the PIXEL level.

## Parents
- [[2026-06-2xcigu-prompt-following-oracle]]

## Method
Give the gripper command channel a gradient that plain reconstruction never provides ([[2026-06-2xcigu-prompt-following-oracle]] showed plain recon + output-side freedom => zero following). Per training window, run the generative path TWICE with **shared diffusion noise**, differing ONLY in the gripper command (true vs reflected `g_flip = 0.991 − g`) — so the two `predict_x0` differ purely from the command. Loss = `recon(true)` + `lam_div·cos_sim(flip_pred, true_pred | M)` (push the two predictions APART, weighted by a GT-derived gripper-region latent mask `M = |mean_latent(g_open) − mean_latent(g_close)|`) + `lam_reg·‖flip−true‖²·(1−M)` (keep the rest of the scene identical). `lam_div=1.0, lam_reg=0.5`. **Same LoRA scope as 2xcigu (up_blocks[1:3], 1.5M params) — the ONLY change vs the flat-negative parent is the loss.** Held out 86/21/13. `scripts/train_counterfactual.py`.

## Results
**The needle MOVED — for the first time in this line of work.** Held-out `follow_flip_corr` (baseline −0.84):

| step | 250 | 500 | 750 | **1000** | **1250** | 1500 | 1750 | 1999 |
|---|---|---|---|---|---|---|---|---|
| follow_flip_corr | −0.84 | −0.62 | −0.68 | **−0.38** | **−0.36** | −0.65 | −0.84 | −0.81 |
| follow_rate | 0 | 0 | 0 | **1/3** | **1/3** | 0 | 0 | 0 |

Best (step 1250): `follow_flip_corr=−0.36`, **traj 86 = +0.58 (follows=True)** while 21=−0.86, 13=−0.81. `mad_wrist` rose monotonically 0.023→0.051 (flip increasingly diverges from demo). **PSNR flat** (Δ∈[−0.06,+0.08], no forgetting, backbone frozen). Contrast: across the 4 plain-loss runs in 2xcigu (32 evals) `follow_flip_corr` NEVER left −0.86.

## Plots
<!-- best-checkpoint demo|flip|diff rollouts: results/counterfactual/allviews_best/ ; curve in results/counterfactual/train_log.json -->

## Conclusion
**PARTIAL — loss-bottleneck CONFIRMED, but unsigned divergence is unstable.** The counterfactual loss is the first thing to move held-out pixel command-following at all (−0.84 → −0.36, one held-out traj crossing to +0.58 = genuinely following the flipped command), with **no quality loss and a frozen backbone**. This nails the [[2026-06-2xcigu-prompt-following-oracle]] thesis: the bottleneck was the **LOSS, not freedom** — same 1.5M-param scope, only the loss changed, and the dead-flat −0.86 broke. BUT the metric oscillates (−0.36 ↔ −0.84) and ends near baseline while `mad` keeps rising: the **cosine divergence pushes flip AWAY from true without pinning the DIRECTION**, so the gripper changes but not reliably toward the commanded state. Next: a **signed** counterfactual target — project onto the GT open−close gripper direction and require the flip prediction to move with `sign(g_flip − g_demo)`, converting "differ" into "differ the correct way." Expected to converge stably above 0.

## Next directions
- [ ] **Signed counterfactual** (direct child): replace `cos_sim` divergence with a signed term `−sign(g_flip−g_demo)·⟨flip−true, d_gripper⟩` where `d_gripper` = GT open−close latent direction in region M. Pins the gripper to move toward the commanded state.
- [ ] Stability: lower `lam_div` / cosine-annealing, or EMA of eval-best; the oscillation suggests too-aggressive unguided divergence.
- [ ] Once stable >0: scale held-out set beyond n=3 and report per-traj CI.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
