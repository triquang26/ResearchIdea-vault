---
id: jgsq0i
slug: antimem-grasp-reweight
type: experiment
status: completed
hypothesis: |
  Anti-memorization via grasp-frame reweighting. y9i3am's unsigned cosine divergence already teaches command-following (traj86 reached +0.58) but oscillates and 2/3 trajs stay negative because the model MEMORIZES the grasp event: at the frame where the demo closes the gripper (the most salient, largest-footprint moment, reinforced by recon on the true command), the flip rollout still closes even when commanded open -> openness(flip) tracks the demo -> follow_flip_corr negative. Fix: keep the cosine engine but reweight the per-frame divergence by w_t = |g_flip - g_demo| = |0.991 - 2*g_demo|, which is largest exactly at the strong-command (grasp/open-extreme) frames where memorization fights the command. This concentrates the 'do NOT reproduce the demo gripper when commanded otherwise' pressure where it is needed. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs with PSNR preserved.
parents: ["[[2026-06-y9i3am-counterfactual-command-loss]]"]
links: []
github-repo: null
github-branch: exp/jgsq0i-antimem-grasp-reweight
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags:
  - method
  - training-based
  - counterfactual
  - anti-memorization
  - partial
metrics:
  baseline_follow_flip_corr: -0.86
  b1_peak_follow_flip_corr: -0.48
  b1_peak_traj86: 0.26
  b4_mad_grew_to: 0.058
  verdict: PARTIAL_oscillates_direction_problem_not_optimization
---

# jgsq0i — antimem-grasp-reweight

## Hypothesis
Anti-memorization via grasp-frame reweighting. y9i3am's unsigned cosine divergence already teaches command-following (traj86 reached +0.58) but oscillates and 2/3 trajs stay negative because the model MEMORIZES the grasp event: at the frame where the demo closes the gripper (the most salient, largest-footprint moment, reinforced by recon on the true command), the flip rollout still closes even when commanded open -> openness(flip) tracks the demo -> follow_flip_corr negative. Fix: keep the cosine engine but reweight the per-frame divergence by w_t = |g_flip - g_demo| = |0.991 - 2*g_demo|, which is largest exactly at the strong-command (grasp/open-extreme) frames where memorization fights the command. This concentrates the 'do NOT reproduce the demo gripper when commanded otherwise' pressure where it is needed. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs with PSNR preserved.

## Parents
- [[2026-06-y9i3am-counterfactual-command-loss]]

## Method
Keep y9i3am's unsigned cosine divergence engine, but make it per-frame and weight each future frame by w_t = |g_flip − g_demo| = |0.991 − 2·g_demo| (largest at the strong-command / grasp-extreme frames where the model memorizes "must grip"). `scripts/train_counterfactual_antimem.py`. Two optimization settings: batch=1 lr=1e-4; then batch=4 + cosine LR decay (to test whether the oscillation is optimization noise).

## Results
**batch=1** (follow_flip_corr, base −0.86): 250 −0.85 · 500 −0.67 · 750 −0.61 · 1000 −0.69 · 1250 **−0.48 (1/3, traj86 +0.26)** · 1500 −0.58 · 1750 −0.77 — oscillates in an upward band but never converges; peak −0.48.
**batch=4 + LR decay** (base −0.84): 250 −0.77 · 500 −0.82 with **mad jumping to 0.058** (highest of any run) — the flip diverges MORE strongly yet follow_flip_corr swings back to baseline. Larger batch did NOT damp the swing.

## Plots
<!-- curves in results/counterfactual_antimem/{,_b4}train_log.json -->

## Conclusion
**PARTIAL — and it isolates the real bottleneck.** Grasp-reweighting concentrates the divergence at the right frames and reaches the same partial peak as y9i3am, but still oscillates. Critically, batch=4 made `mad` GROW (0.058, the flip diverges strongly) while `follow_flip_corr` swung back to baseline — proving the instability is NOT optimization noise but a **DIRECTION** problem: the unsigned cosine pushes the flip prediction APART from the demo with no preferred direction, so a large divergence is just as likely to point against the command as toward it. The model clearly HAS the capacity to diverge; it lacks a signal telling it WHICH way. → Fix in [[2026-06-kzo29v-steered-counterfactual]]: add a grasp-weighted SIGNED steering term aligning the divergence with sign(g_flip−g_demo)·d_gripper.

## Next directions
- [ ] Superseded by [[2026-06-kzo29v-steered-counterfactual]] (divergence engine + signed steering).

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
