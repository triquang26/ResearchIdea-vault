---
id: pau6or
slug: onpolicy-steered
type: experiment
status: active
hypothesis: |
  On-policy history (5fjdvq) removes the regression but plateaus at follow_flip_corr ~ -0.70 because the unsigned cosine divergence has no preferred DIRECTION (mad rises while corr stays negative). kzo29v's signed steering term -cos(pf-pt.detach() | M, sign(g_flip-g_demo)*d | M) gives the divergence a direction but oscillates on GT (teacher-forced) history. COMPOSE both: on-policy drifted history (stability) + signed steering (direction). Predict: held-out gripper-localized follow_flip_corr_box (the un-confounded metric from 7gaqg3) converges STABLY above 0 on >=2/3 trajs, PSNR preserved. The ONLY change vs 5fjdvq is the added lam_steer term; the only change vs kzo29v is the history distribution.
parents: ["[[2026-06-7gaqg3-metric-confound-audit]]"]
links: []
github-repo: null
github-branch: exp/pau6or-onpolicy-steered
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# pau6or — onpolicy-steered

## Hypothesis
On-policy history (5fjdvq) removes the regression but plateaus at follow_flip_corr ~ -0.70 because the unsigned cosine divergence has no preferred DIRECTION (mad rises while corr stays negative). kzo29v's signed steering term -cos(pf-pt.detach() | M, sign(g_flip-g_demo)*d | M) gives the divergence a direction but oscillates on GT (teacher-forced) history. COMPOSE both: on-policy drifted history (stability) + signed steering (direction). Predict: held-out gripper-localized follow_flip_corr_box (the un-confounded metric from 7gaqg3) converges STABLY above 0 on >=2/3 trajs, PSNR preserved. The ONLY change vs 5fjdvq is the added lam_steer term; the only change vs kzo29v is the history distribution.

## Parents
- [[2026-06-7gaqg3-metric-confound-audit]]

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
