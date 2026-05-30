---
id: r8gpps
slug: gated-lora-gripper-conditional
type: experiment
status: completed
hypothesis: 'Gated LoRA: apply LoRA delta ONLY when gripper is active in the action window (max_gripper>0.3), identity passthrough otherwise. This resolves the quality-separation tradeoff: non-gripper trajs (90/99) get LoRA_delta=0 -> PSNR preserved by construction. Gripper-active trajs (9/99) get full LoRA -> separation. Tests: (1) pixel quality on non-gripper trajs [0-4] must show PSNR_delta<0.1dB; (2) gripper separation on active trajs (63,95,36,26,55,31,86,21,13) must show cos_sep<-0.2, n_sep>=7/9.

  '
parents:
- '[[2026-05-xrj72x-lora-preservation-regularizer]]'
links: []
github-repo: null
github-branch: exp/r8gpps-gated-lora-gripper-conditional
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-30
tags: []
metrics:
  verdict: SUPERSEDED
  reason: ud2vlq_cross_attn_lora ran instead — same hypothesis tested with full 101M params multitask
---

# r8gpps — gated-lora-gripper-conditional

## Hypothesis
Gated LoRA: apply LoRA delta ONLY when gripper is active in the action window (max_gripper>0.3), identity passthrough otherwise. This resolves the quality-separation tradeoff: non-gripper trajs (90/99) get LoRA_delta=0 -> PSNR preserved by construction. Gripper-active trajs (9/99) get full LoRA -> separation. Tests: (1) pixel quality on non-gripper trajs [0-4] must show PSNR_delta<0.1dB; (2) gripper separation on active trajs (63,95,36,26,55,31,86,21,13) must show cos_sep<-0.2, n_sep>=7/9.

## Parents
- [[2026-05-xrj72x-lora-preservation-regularizer]]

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
