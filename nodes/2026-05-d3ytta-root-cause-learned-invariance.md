---
id: d3ytta
slug: root-cause-learned-invariance
type: experiment
status: active
hypothesis: |
  Root-cause of gripper-blindness is LEARNED INVARIANCE, not a weight or input-distribution defect. wtsrg already falsified weight-suppression (gripper col-norm 16.20 vs xyz 16.28, ratio 1.02). This node falsifies the second obvious hypothesis: that gripper has low input variance. Measured on n=10 active-gripper trajs in normalized space, gripper in-window std = 0.81 = 3.82x the xyz mean, the HIGHEST of any channel, and the sign-flip perturbation changes the gripper input by 1.06 units. Yet downstream cos(demo,flip)=0.998. Therefore the frozen WM has learned d(features)/d(gripper) approx 0 because the pixel-reconstruction objective gives gripper near-zero gradient. Cross-WM: Cosmos (better pixel predictor) is MORE blind (0.9999>0.9984), consistent with stronger learned invariance.
parents: ["[[2026-05-wtsrg-weight-surgery-analysis]]"]
links: []
github-repo: null
github-branch: exp/d3ytta-root-cause-learned-invariance
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# d3ytta — root-cause-learned-invariance

## Hypothesis
Root-cause of gripper-blindness is LEARNED INVARIANCE, not a weight or input-distribution defect. wtsrg already falsified weight-suppression (gripper col-norm 16.20 vs xyz 16.28, ratio 1.02). This node falsifies the second obvious hypothesis: that gripper has low input variance. Measured on n=10 active-gripper trajs in normalized space, gripper in-window std = 0.81 = 3.82x the xyz mean, the HIGHEST of any channel, and the sign-flip perturbation changes the gripper input by 1.06 units. Yet downstream cos(demo,flip)=0.998. Therefore the frozen WM has learned d(features)/d(gripper) approx 0 because the pixel-reconstruction objective gives gripper near-zero gradient. Cross-WM: Cosmos (better pixel predictor) is MORE blind (0.9999>0.9984), consistent with stronger learned invariance.

## Parents
- [[2026-05-wtsrg-weight-surgery-analysis]]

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
