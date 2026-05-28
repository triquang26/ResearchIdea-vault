---
id: odz6hy
slug: policy-filter-novelty
type: experiment
status: completed
hypothesis: 'Use the trained head as a policy filter: given K candidate action sequences, pick the one with highest head score; measure mean head-score uplift vs the recorded demo. Closest analog to paper Table 3 we can do without real-robot rollouts.

  '
parents:
- '[[2026-05-bmb860-droid100-joint-train]]'
links:
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: replicates
github-repo: null
github-branch: null
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- promoted-and-realized
metrics: {}
---

# odz6hy — policy-filter-novelty

## Status update (2026-05-28)
**REALIZED in [[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]**.
Phase D's codebook-Bayes scorer IS the parameter-free realization of this
WM-as-policy-filter idea: encode each candidate's features to a VQ code,
look up `log P(W|c) − log P(L|c)`, pick the highest. The original idea
becomes the deploy-time recipe Phase D demonstrates (with [[2026-05-f5l0ne-e9-strict-argmax-honest-readhead|E9 honest
correction]] qualifying it as an OOD-rejector).

## Hypothesis
Use the trained head as a policy filter: given K candidate action sequences, pick the one with highest head score; measure mean head-score uplift vs the recorded demo. Closest analog to paper Table 3 we can do without real-robot rollouts.

## Parents
- [[2026-05-bmb860-droid100-joint-train]]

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
