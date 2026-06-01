---
id: jgsq0i
slug: antimem-grasp-reweight
type: experiment
status: active
hypothesis: |
  Anti-memorization via grasp-frame reweighting. y9i3am's unsigned cosine divergence already teaches command-following (traj86 reached +0.58) but oscillates and 2/3 trajs stay negative because the model MEMORIZES the grasp event: at the frame where the demo closes the gripper (the most salient, largest-footprint moment, reinforced by recon on the true command), the flip rollout still closes even when commanded open -> openness(flip) tracks the demo -> follow_flip_corr negative. Fix: keep the cosine engine but reweight the per-frame divergence by w_t = |g_flip - g_demo| = |0.991 - 2*g_demo|, which is largest exactly at the strong-command (grasp/open-extreme) frames where memorization fights the command. This concentrates the 'do NOT reproduce the demo gripper when commanded otherwise' pressure where it is needed. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs with PSNR preserved.
parents: ["[[2026-06-y9i3am-counterfactual-command-loss]]"]
links: []
github-repo: null
github-branch: exp/jgsq0i-antimem-grasp-reweight
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# jgsq0i — antimem-grasp-reweight

## Hypothesis
Anti-memorization via grasp-frame reweighting. y9i3am's unsigned cosine divergence already teaches command-following (traj86 reached +0.58) but oscillates and 2/3 trajs stay negative because the model MEMORIZES the grasp event: at the frame where the demo closes the gripper (the most salient, largest-footprint moment, reinforced by recon on the true command), the flip rollout still closes even when commanded open -> openness(flip) tracks the demo -> follow_flip_corr negative. Fix: keep the cosine engine but reweight the per-frame divergence by w_t = |g_flip - g_demo| = |0.991 - 2*g_demo|, which is largest exactly at the strong-command (grasp/open-extreme) frames where memorization fights the command. This concentrates the 'do NOT reproduce the demo gripper when commanded otherwise' pressure where it is needed. Success = held-out follow_flip_corr converges STABLY above 0 across >=2/3 trajs with PSNR preserved.

## Parents
- [[2026-06-y9i3am-counterfactual-command-loss]]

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
