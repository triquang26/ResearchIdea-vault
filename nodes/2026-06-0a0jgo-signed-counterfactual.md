---
id: 0a0jgo
slug: signed-counterfactual
type: experiment
status: completed
hypothesis: |
  Signed counterfactual target: fix the instability of y9i3am (unsigned cosine-divergence moved follow_flip_corr -0.84->-0.36 with 1/3 held-out following, but oscillated because it pushed flip AWAY from true without pinning the DIRECTION). Replace the divergence with a SIGNED MSE target: per future frame, the flip prediction minus the true prediction must match sign(g_flip-g_demo) * d_gripper, where d_gripper = GT (high-g minus low-g) latent direction in the gripper region M (per traj). This converts 'differ' into 'differ the correct way' and directly optimizes the eval metric (corr(proxy(pred_flip), g_flip)). loss = recon(true) + lam_sign*((flip-true.detach()) - s*d)^2 * M + lam_reg*(flip-true.detach())^2*(1-M). Same LoRA scope (up_blocks[1:3], 1.5M params). Success = held-out follow_flip_corr converges STABLY above 0 (>=2/3 trajs follow) with PSNR preserved => first frozen-backbone method that makes a WM follow a gripper command at the PIXEL level, stably.
parents: ["[[2026-06-y9i3am-counterfactual-command-loss]]"]
links: []
github-repo: null
github-branch: exp/0a0jgo-signed-counterfactual
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics:
  verdict: NEGATIVE_signed_MSE_alone_stuck
  follow_flip_corr_s750: -0.85
---

# 0a0jgo — signed-counterfactual

## Hypothesis
Signed counterfactual target: fix the instability of y9i3am (unsigned cosine-divergence moved follow_flip_corr -0.84->-0.36 with 1/3 held-out following, but oscillated because it pushed flip AWAY from true without pinning the DIRECTION). Replace the divergence with a SIGNED MSE target: per future frame, the flip prediction minus the true prediction must match sign(g_flip-g_demo) * d_gripper, where d_gripper = GT (high-g minus low-g) latent direction in the gripper region M (per traj). This converts 'differ' into 'differ the correct way' and directly optimizes the eval metric (corr(proxy(pred_flip), g_flip)). loss = recon(true) + lam_sign*((flip-true.detach()) - s*d)^2 * M + lam_reg*(flip-true.detach())^2*(1-M). Same LoRA scope (up_blocks[1:3], 1.5M params). Success = held-out follow_flip_corr converges STABLY above 0 (>=2/3 trajs follow) with PSNR preserved => first frozen-backbone method that makes a WM follow a gripper command at the PIXEL level, stably.

## Parents
- [[2026-06-y9i3am-counterfactual-command-loss]]

## Method
Signed MSE target (flip-true.detach() == sign(g_flip-g_demo)*d_gripper in region M). See scripts/train_counterfactual_signed.py.

## Results
Stuck at baseline: follow_flip_corr -0.85 -> -0.84/-0.85 through s250/500/750, mad flat ~0.025 (no divergence). Training loss noisy (sign 0.005-0.095, batch=1), recon occasionally spiked. The shared-LoRA dual-forward + detached-true MSE-to-target lands in a local min where pf≈pt (recon pulls back).

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
NEGATIVE for signed-MSE-alone: a fixed MSE target on (flip-true) does not create divergence because pushing toward the target also moves the shared true-forward, which recon pulls back. The UNSIGNED cosine divergence (y9i3am) reliably creates divergence; the right fix steers THAT, not replaces it. Superseded by grasp-frame-reweighted cosine (anti-memorization).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
