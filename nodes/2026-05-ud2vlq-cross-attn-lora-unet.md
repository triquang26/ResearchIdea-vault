---
id: ud2vlq
slug: cross-attn-lora-unet
type: experiment
status: completed
hypothesis: 'Cross-attention LoRA (rank-4) on UNet attn2 to_k+to_v (461K params). Targets invariance at the correct locus — the 32 cross-attn layers'' key/value projections that learned to ignore gripper. Dual loss: L_sep (push cos(demo,flip) to <0 at mid_block) + L_pres (keep cos(feat_lora,feat_frozen)>0.9 on non-active trajs). H100 80GB enables full UNet gradient flow.

  '
parents:
- '[[2026-05-r8gpps-gated-lora-gripper-conditional]]'
links: []
github-repo: null
github-branch: exp/ud2vlq-cross-attn-lora-unet
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: 2026-05-30
tags: []
metrics:
  trainable_params: 100704640
  lr: 1e-05
  n_steps: 500
  lambda_sep: 0.1
  baseline_cos_sep: 0.99818
  mid_eval_cos_sep: 0.99837
  final_cos_sep: 0.99817
  n_separated: 0
  cos_pres_mean: 0.99897
  psnr_before_db: 47.25
  psnr_after_db: 47.49
  psnr_delta_db: 0.24
  verdict: NEGATIVE
---

# ud2vlq — cross-attn-lora-unet

## Hypothesis
Cross-attention LoRA (rank-4) on UNet attn2 to_k+to_v (461K params). Targets invariance at the correct locus — the 32 cross-attn layers' key/value projections that learned to ignore gripper. Dual loss: L_sep (push cos(demo,flip) to <0 at mid_block) + L_pres (keep cos(feat_lora,feat_frozen)>0.9 on non-active trajs). H100 80GB enables full UNet gradient flow.

## Parents
- [[2026-05-r8gpps-gated-lora-gripper-conditional]]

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
