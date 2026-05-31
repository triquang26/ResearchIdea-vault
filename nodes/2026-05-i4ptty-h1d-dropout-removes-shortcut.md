---
id: i4ptty
slug: h1d-dropout-removes-shortcut
type: experiment
status: active
hypothesis: |
  Action-dropout + counterfactual hinge break the visual->gripper shortcut and induce genuine command-following, when the propagation path is a small cross-attn LoRA adapter (UNet weights frozen) trained with a SINGLE-timestep diffusion forward (no rollout backprop). Train grip_mlp + cross-attn LoRA adapter + aux_head with (a) aux loss (signal), (b) counterfactual hinge forcing aux/mid_block readout to diverge under flipped gripper command, (c) action-dropout (learned null embedding) + optional gripper-region context mask to remove the visual proxy. Predicts cos(demo,flip) drops substantially (toward btwgsb -0.34) AND, unlike pure contrastive LoRA, the aux readout flips correctly under command flip on held-out (command-following, not memorization). Falsifiable: if masking the visual proxy yields NO improvement in command-following, the mechanism is not causal-confusion (H1d false); if cos stays ~0.998 the frozen-adapter path cannot propagate command signal.
parents: ["[[2026-05-191e7h-h1c-aux-alone-not-command]]"]
links: []
github-repo: null
github-branch: exp/i4ptty-h1d-dropout-removes-shortcut
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: null
tags: []
metrics: {}
---

# i4ptty — h1d-dropout-removes-shortcut

## Hypothesis
Action-dropout + counterfactual hinge break the visual->gripper shortcut and induce genuine command-following, when the propagation path is a small cross-attn LoRA adapter (UNet weights frozen) trained with a SINGLE-timestep diffusion forward (no rollout backprop). Train grip_mlp + cross-attn LoRA adapter + aux_head with (a) aux loss (signal), (b) counterfactual hinge forcing aux/mid_block readout to diverge under flipped gripper command, (c) action-dropout (learned null embedding) + optional gripper-region context mask to remove the visual proxy. Predicts cos(demo,flip) drops substantially (toward btwgsb -0.34) AND, unlike pure contrastive LoRA, the aux readout flips correctly under command flip on held-out (command-following, not memorization). Falsifiable: if masking the visual proxy yields NO improvement in command-following, the mechanism is not causal-confusion (H1d false); if cos stays ~0.998 the frozen-adapter path cannot propagate command signal.

## Parents
- [[2026-05-191e7h-h1c-aux-alone-not-command]]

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
