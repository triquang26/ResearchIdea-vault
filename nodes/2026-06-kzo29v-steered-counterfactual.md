---
id: kzo29v
slug: steered-counterfactual
type: experiment
status: active
hypothesis: |
  Steered counterfactual: pin the DIRECTION. jgsq0i (grasp-reweighted cosine, batch=1 and batch=4) showed mad GROWS (model can diverge strongly) but follow_flip_corr OSCILLATES -> the bottleneck is the unsigned cosine has no preferred direction, not optimization noise. Fix: keep the cosine divergence ENGINE (creates movement) + add a grasp-weighted SIGNED STEERING term that aligns the difference delta=(flip-true.detach()) with sign(g_flip-g_demo)*d_gripper (d = GT high-g minus low-g latent direction) via cosine alignment (bounded, non-vanishing once delta exists). loss = recon + lam_div*wcos(pf,pt) + lam_steer*(-wcos(delta, s*d)) + lam_reg*reg, batch=4 + cosine LR decay. signed-MSE (0a0jgo) failed because it couldn't create divergence; here divergence comes from the cosine engine and steering only points it. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs, PSNR preserved => first stable frozen-backbone pixel-level gripper command-following.
parents: ["[[2026-06-jgsq0i-antimem-grasp-reweight]]"]
links: []
github-repo: null
github-branch: exp/kzo29v-steered-counterfactual
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# kzo29v — steered-counterfactual

## Hypothesis
Steered counterfactual: pin the DIRECTION. jgsq0i (grasp-reweighted cosine, batch=1 and batch=4) showed mad GROWS (model can diverge strongly) but follow_flip_corr OSCILLATES -> the bottleneck is the unsigned cosine has no preferred direction, not optimization noise. Fix: keep the cosine divergence ENGINE (creates movement) + add a grasp-weighted SIGNED STEERING term that aligns the difference delta=(flip-true.detach()) with sign(g_flip-g_demo)*d_gripper (d = GT high-g minus low-g latent direction) via cosine alignment (bounded, non-vanishing once delta exists). loss = recon + lam_div*wcos(pf,pt) + lam_steer*(-wcos(delta, s*d)) + lam_reg*reg, batch=4 + cosine LR decay. signed-MSE (0a0jgo) failed because it couldn't create divergence; here divergence comes from the cosine engine and steering only points it. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs, PSNR preserved => first stable frozen-backbone pixel-level gripper command-following.

## Parents
- [[2026-06-jgsq0i-antimem-grasp-reweight]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
<điền khi /exp-record>

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
