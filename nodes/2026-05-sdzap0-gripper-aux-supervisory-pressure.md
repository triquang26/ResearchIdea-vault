---
id: sdzap0
slug: gripper-aux-supervisory-pressure
type: experiment
status: active
hypothesis: |
  Supervisory-pressure fix for gripper-blindness: create the missing gradient pressure on the gripper channel directly instead of contrastive LoRA. (1) Separate gripper into its own high-dim embedding grip_mlp (1D->D) added to the EE embedding before the SAME frozen cross-attention; (2) auxiliary head reading frozen-WM mid_block features, predicting future gripper_position (open/close logit + aperture); (3) counterfactual hinge forcing the aux readout to diverge when the gripper command is flipped; (4) action-dropout (learned null embedding) to break the visual->gripper shortcut. UNet stays FULLY FROZEN (scope constraint); train only grip_mlp + aux_head + null_emb + cross-attn LoRA adapter (~btwgsb locus). Parent method node; children H1c (aux-alone != command-following) and H1d (dropout removes shortcut) test its falsifiable sub-claims.
parents: ["[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: null
github-branch: exp/sdzap0-gripper-aux-supervisory-pressure
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: null
tags: []
metrics: {}
---

# sdzap0 — gripper-aux-supervisory-pressure

## Hypothesis
Supervisory-pressure fix for gripper-blindness: create the missing gradient pressure on the gripper channel directly instead of contrastive LoRA. (1) Separate gripper into its own high-dim embedding grip_mlp (1D->D) added to the EE embedding before the SAME frozen cross-attention; (2) auxiliary head reading frozen-WM mid_block features, predicting future gripper_position (open/close logit + aperture); (3) counterfactual hinge forcing the aux readout to diverge when the gripper command is flipped; (4) action-dropout (learned null embedding) to break the visual->gripper shortcut. UNet stays FULLY FROZEN (scope constraint); train only grip_mlp + aux_head + null_emb + cross-attn LoRA adapter (~btwgsb locus). Parent method node; children H1c (aux-alone != command-following) and H1d (dropout removes shortcut) test its falsifiable sub-claims.

## Parents
- [[2026-05-btwgsb-lora-action-encoder-resensitize]]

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
