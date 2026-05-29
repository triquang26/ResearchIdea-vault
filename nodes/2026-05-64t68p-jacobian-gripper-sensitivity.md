---
id: 64t68p
slug: jacobian-gripper-sensitivity
type: experiment
status: active
hypothesis: |
  TF1 training-free probe + method. If gripper-blindness is learned invariance (d3ytta), the model-internal gradient d(features)/d(gripper_input) reveals the WM's TRUE gripper-sensitivity direction without any label (unlike GDA which is label-leak, iter2a/laleak). Compute the sensitivity of action_encode output and mid_block features w.r.t. the gripper input channel (autograd on the tiny action MLP; finite-difference forward-only for mid_block to avoid OOM). Rank demo vs gripper_flip by projecting onto this model-derived direction. Hypothesis: ||sensitivity_gripper|| is near-zero (dead gradient) => training-free recovery impossible => cleanest proof of learned invariance and motivation for TB1. If non-trivial => a training-free leak-free gripper scorer.
parents: ["[[2026-05-d3ytta-root-cause-learned-invariance]]"]
links: []
github-repo: null
github-branch: exp/64t68p-jacobian-gripper-sensitivity
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# 64t68p — jacobian-gripper-sensitivity

## Hypothesis
TF1 training-free probe + method. If gripper-blindness is learned invariance (d3ytta), the model-internal gradient d(features)/d(gripper_input) reveals the WM's TRUE gripper-sensitivity direction without any label (unlike GDA which is label-leak, iter2a/laleak). Compute the sensitivity of action_encode output and mid_block features w.r.t. the gripper input channel (autograd on the tiny action MLP; finite-difference forward-only for mid_block to avoid OOM). Rank demo vs gripper_flip by projecting onto this model-derived direction. Hypothesis: ||sensitivity_gripper|| is near-zero (dead gradient) => training-free recovery impossible => cleanest proof of learned invariance and motivation for TB1. If non-trivial => a training-free leak-free gripper scorer.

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
