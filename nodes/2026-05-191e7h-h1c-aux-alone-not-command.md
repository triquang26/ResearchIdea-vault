---
id: 191e7h
slug: h1c-aux-alone-not-command
type: experiment
status: active
hypothesis: |
  Aux head ALONE makes gripper info appear in the latent (aux loss drops) but does NOT make the frozen WM follow the gripper COMMAND, because visual->gripper is a deterministic shortcut in demo data. Train only aux_head + grip_mlp (UNet + everything else frozen, NO counterfactual, NO dropout) on n=8 train trajs predicting future gripper_position; then run flip-command test on n=2 held-out. Predicts: aux BCE/MSE drops cleanly (signal path open) YET cos(demo,flip) stays ~0.998 and aux readout near-identical under flipped command (shortcut intact). Falsifiable & pivotal: if aux-only ALSO fixes flip-command divergence, blindness is pure missing-signal not shortcut, and the need for counterfactual/dropout (H1d) is refuted.
parents: ["[[2026-05-sdzap0-gripper-aux-supervisory-pressure]]"]
links: []
github-repo: null
github-branch: exp/191e7h-h1c-aux-alone-not-command
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: null
tags: []
metrics: {}
---

# 191e7h — h1c-aux-alone-not-command

## Hypothesis
Aux head ALONE makes gripper info appear in the latent (aux loss drops) but does NOT make the frozen WM follow the gripper COMMAND, because visual->gripper is a deterministic shortcut in demo data. Train only aux_head + grip_mlp (UNet + everything else frozen, NO counterfactual, NO dropout) on n=8 train trajs predicting future gripper_position; then run flip-command test on n=2 held-out. Predicts: aux BCE/MSE drops cleanly (signal path open) YET cos(demo,flip) stays ~0.998 and aux readout near-identical under flipped command (shortcut intact). Falsifiable & pivotal: if aux-only ALSO fixes flip-command divergence, blindness is pure missing-signal not shortcut, and the need for counterfactual/dropout (H1d) is refuted.

## Parents
- [[2026-05-sdzap0-gripper-aux-supervisory-pressure]]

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
