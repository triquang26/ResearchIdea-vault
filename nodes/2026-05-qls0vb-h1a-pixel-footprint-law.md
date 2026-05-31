---
id: qls0vb
slug: h1a-pixel-footprint-law
type: experiment
status: active
hypothesis: |
  Per-axis gripper-blindness is governed by PIXEL-FOOTPRINT: the downstream blindness cos(demo,flip) of an action axis is a monotone-decreasing function of how many pixels that axis perturbs. For each of {gripper, x, y, z, roll, pitch, yaw} measure pixel-footprint = VAE-decoded L2 of the frozen-WM prediction under a matched normalized-sigma perturbation on the n=10 Phase-F val trajs, regress against per-axis cos(demo,flip)/recoverability (z2iwzd/hol0of). Predicts tight negative correlation; gripper = smallest footprint + most blind. Falsifiable: if a small-footprint axis is NOT blind, or a large-footprint axis IS blind, H1/H1a fails.
parents: ["[[2026-05-d3ytta-root-cause-learned-invariance]]"]
links: []
github-repo: null
github-branch: exp/qls0vb-h1a-pixel-footprint-law
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: null
tags: []
metrics: {}
---

# qls0vb — h1a-pixel-footprint-law

## Hypothesis
Per-axis gripper-blindness is governed by PIXEL-FOOTPRINT: the downstream blindness cos(demo,flip) of an action axis is a monotone-decreasing function of how many pixels that axis perturbs. For each of {gripper, x, y, z, roll, pitch, yaw} measure pixel-footprint = VAE-decoded L2 of the frozen-WM prediction under a matched normalized-sigma perturbation on the n=10 Phase-F val trajs, regress against per-axis cos(demo,flip)/recoverability (z2iwzd/hol0of). Predicts tight negative correlation; gripper = smallest footprint + most blind. Falsifiable: if a small-footprint axis is NOT blind, or a large-footprint axis IS blind, H1/H1a fails.

## Parents
- [[2026-05-d3ytta-root-cause-learned-invariance]]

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
