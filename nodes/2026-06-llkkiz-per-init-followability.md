---
id: llkkiz
slug: per-init-followability
type: experiment
status: active
hypothesis: |
  H-per-init-selection: pixel-following is per-init, not universal (on-policy adapter follows traj86 box +0.26 but ignores traj21 box -0.88). Turn that into a STRUCTURED finding by correlating per-traj followability (held-out gripper-ROI follow_flip_corr_box of the 5fjdvq on-policy adapter) against GT-derived predictors computed without extra rollouts: gripper latent footprint ||d_roi||, localization ||d_roi||/||d_global||, command span, init gripper state. Only valid-readout trajs (corr_demo_box>0.35) enter. Predict (per qls0vb H1a): small gripper footprint => harder to follow. Output a predictor-of-followability + demo of the most- vs least-followable init (results/llkkiz_demo/).
parents: ["[[2026-06-pau6or-onpolicy-steered]]"]
links: []
github-repo: null
github-branch: exp/llkkiz-per-init-followability
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# llkkiz — per-init-followability

## Hypothesis
H-per-init-selection: pixel-following is per-init, not universal (on-policy adapter follows traj86 box +0.26 but ignores traj21 box -0.88). Turn that into a STRUCTURED finding by correlating per-traj followability (held-out gripper-ROI follow_flip_corr_box of the 5fjdvq on-policy adapter) against GT-derived predictors computed without extra rollouts: gripper latent footprint ||d_roi||, localization ||d_roi||/||d_global||, command span, init gripper state. Only valid-readout trajs (corr_demo_box>0.35) enter. Predict (per qls0vb H1a): small gripper footprint => harder to follow. Output a predictor-of-followability + demo of the most- vs least-followable init (results/llkkiz_demo/).

## Parents
- [[2026-06-pau6or-onpolicy-steered]]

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
