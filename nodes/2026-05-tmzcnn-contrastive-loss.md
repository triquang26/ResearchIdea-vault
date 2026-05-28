---
id: tmzcnn
slug: contrastive-loss
type: experiment
status: completed
hypothesis: |
  Replace pairwise RankNet with InfoNCE / triplet margin loss using multiple negatives per anchor. Tests whether the gain is in the loss form or just the head capacity.
parents:
- '[[2026-05-bmb860-droid100-joint-train]]'
links:
- to: '[[2026-05-r19k1o-counterfactual-listwise-k4]]'
  relation: replicates
tags:
- promoted-and-realized
- superseded-by-listwise-pl
github-repo: null
github-branch: null
github-commit: null
date-created: 2026-05-28
date-started: null
date-completed: null
tags: []
metrics: {}
---

# tmzcnn — contrastive-loss

## Status update (2026-05-28)
**REALIZED in [[2026-05-r19k1o-counterfactual-listwise-k4]]**. Plackett-Luce
listwise (K=4 candidates with 1 winner + K−1 negatives) IS the natural
realization of the original "InfoNCE-style multi-negatives" idea here, with
the additional benefit of carrying calibrated rank information. Marking
this idea as completed/superseded.

## Hypothesis
Replace pairwise RankNet with InfoNCE / triplet margin loss using multiple negatives per anchor. Tests whether the gain is in the loss form or just the head capacity.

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
