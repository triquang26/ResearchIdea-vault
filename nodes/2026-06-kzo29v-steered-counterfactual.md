---
id: kzo29v
slug: steered-counterfactual
type: experiment
status: completed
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
metrics:
  baseline_follow_flip_corr: -0.87
  best_step: 500
  best_follow_flip_corr: -0.73
  best_traj86: -0.65
  verdict: PARTIAL_most_stable_but_regresses_train_eval_mismatch
---

# kzo29v — steered-counterfactual

## Hypothesis
Steered counterfactual: pin the DIRECTION. jgsq0i (grasp-reweighted cosine, batch=1 and batch=4) showed mad GROWS (model can diverge strongly) but follow_flip_corr OSCILLATES -> the bottleneck is the unsigned cosine has no preferred direction, not optimization noise. Fix: keep the cosine divergence ENGINE (creates movement) + add a grasp-weighted SIGNED STEERING term that aligns the difference delta=(flip-true.detach()) with sign(g_flip-g_demo)*d_gripper (d = GT high-g minus low-g latent direction) via cosine alignment (bounded, non-vanishing once delta exists). loss = recon + lam_div*wcos(pf,pt) + lam_steer*(-wcos(delta, s*d)) + lam_reg*reg, batch=4 + cosine LR decay. signed-MSE (0a0jgo) failed because it couldn't create divergence; here divergence comes from the cosine engine and steering only points it. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs, PSNR preserved => first stable frozen-backbone pixel-level gripper command-following.

## Parents
- [[2026-06-jgsq0i-antimem-grasp-reweight]]

## Method
Cosine divergence ENGINE + grasp-weighted SIGNED STEERING. loss = recon + lam_div*w*cos(pf|M,pt|M) + lam_steer*w*(-cos(delta|M, s*d|M)) + lam_reg*reg, where delta=(flip-true.detach()), s=sign(g_flip-g_demo), d=GT(high-g - low-g) latent dir, w=|g_flip-g_demo| grasp weight. batch=4 + cosine LR decay. lam_div=1, lam_steer=2, lam_reg=0.5. scripts/train_counterfactual_steered.py.

## Results
The steering term worked at the LATENT level (steer cos-alignment grew -0.06 -> -0.11 by step 200 = delta aligning with s*d). Held-out follow_flip_corr (base -0.87): 250 -0.74 · 500 -0.73 · 750 -0.73 · 1000 -0.84. The MOST STABLE run by far (held -0.73 for ~750 steps, no wild swings) but ultimately regressed toward baseline; peak -0.73 is WEAKER than y9i3am (-0.36) and antimem (-0.48). mad rose 0.029->0.044. PSNR preserved.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
PARTIAL — steering buys STABILITY at the cost of MAGNITUDE, and still regresses. The signed steering successfully damped the wild oscillation (the most stable run), confirming the direction diagnosis from [[2026-06-jgsq0i-antimem-grasp-reweight]]. But constraining delta to the single direction d limited how much the flip could diverge -> weaker peak following, and it still drifted back to baseline by s1000 with mad rising. Across ALL counterfactual variants (y9i3am unsigned, 0a0jgo signed-MSE, jgsq0i grasp-reweight, this) the SAME pattern holds: transient following that does not lock in, mad always rising. This points past loss design to a TRAIN-EVAL MISMATCH: training optimizes single 5-frame-window predict_x0, but eval is a multi-step autoregressive rollout (the u31z7y barrier) — per-window following does not compound through the rollout, which reverts to the demo-like attractor. Next: train THROUGH the rollout (backprop through K autoregressive steps, or distill the per-window-following model into a rollout-consistent one).

## Next directions
- [ ] Train through the multi-step rollout (backprop through K steps) or distill — the likely real fix (u31z7y barrier).
- [ ] If rollout-training too costly: scheduled-sampling / teacher-forcing curriculum on the flip command during the window chain.
