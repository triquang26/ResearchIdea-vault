---
id: 2k2gqs
slug: mixed-perturb-train
type: experiment
status: active
hypothesis: |
  Re-train SuccessHead on pair dataset built from the full PerturbationSuite (5 Gaussian σ + 5 structured). Expect harder_eval head_acc on structured rows to jump from ~0.48 to >=0.85, matching the no-learning centroid baseline. If yes, the head can be saved by mixing the training distribution; if no, the head fundamentally over-fits and the no-learning baseline is the deployment-time scorer.
parents:
- '[[2026-05-4k2rve-harder-negatives]]'
links: []
github-repo: null
github-branch: exp/2k2gqs-mixed-perturb-train
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags: []
metrics: {}
---

# 2k2gqs — mixed-perturb-train

## Hypothesis
Re-train SuccessHead on pair dataset built from the full PerturbationSuite (5 Gaussian σ + 5 structured). Expect harder_eval head_acc on structured rows to jump from ~0.48 to >=0.85, matching the no-learning centroid baseline. If yes, the head can be saved by mixing the training distribution; if no, the head fundamentally over-fits and the no-learning baseline is the deployment-time scorer.

## Parents
- [[2026-05-4k2rve-harder-negatives]]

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
