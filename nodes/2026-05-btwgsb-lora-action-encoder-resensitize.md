---
id: btwgsb
slug: lora-action-encoder-resensitize
type: experiment
status: active
hypothesis: |
  TB1 training-based HERO method. Since learned invariance (d3ytta) tells us the WM has capacity but zero incentive to represent gripper, re-inject a gripper gradient via a tiny LoRA on the action_encode MLP (the locus from j3lyr), with the 2.3B SVD-UNet backbone FROZEN. Self-supervised, LABEL-FREE loss: the perturbation generator supplies pairs (demo action, gripper_flip(action)) for free; contrastive objective pushes gripper_flip features apart while gaussian-noise pairs stay close (preserve recoverable axes). Eval: (1) cos(demo,flip) in mid_block must drop well below 0.95 and gripper rank_acc rise to ~1.0 in the WM's NATIVE feature space (not a concat); (2) recoverable axes (time/offset/axis) preserved; (3) trade-off check vs pixel-reconstruction. Beats token-injection (1c81c9, concat-outside cos 0.853) and the failed contrastive adapter (lu924n) by fixing sensitivity inside the encoder so the WM itself interacts with the perturbation.
parents: ["[[2026-05-64t68p-jacobian-gripper-sensitivity]]"]
links: []
github-repo: null
github-branch: exp/btwgsb-lora-action-encoder-resensitize
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# btwgsb — lora-action-encoder-resensitize

## Hypothesis
TB1 training-based HERO method. Since learned invariance (d3ytta) tells us the WM has capacity but zero incentive to represent gripper, re-inject a gripper gradient via a tiny LoRA on the action_encode MLP (the locus from j3lyr), with the 2.3B SVD-UNet backbone FROZEN. Self-supervised, LABEL-FREE loss: the perturbation generator supplies pairs (demo action, gripper_flip(action)) for free; contrastive objective pushes gripper_flip features apart while gaussian-noise pairs stay close (preserve recoverable axes). Eval: (1) cos(demo,flip) in mid_block must drop well below 0.95 and gripper rank_acc rise to ~1.0 in the WM's NATIVE feature space (not a concat); (2) recoverable axes (time/offset/axis) preserved; (3) trade-off check vs pixel-reconstruction. Beats token-injection (1c81c9, concat-outside cos 0.853) and the failed contrastive adapter (lu924n) by fixing sensitivity inside the encoder so the WM itself interacts with the perturbation.

## Parents
- [[2026-05-64t68p-jacobian-gripper-sensitivity]]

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
