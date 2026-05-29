---
id: hojt7s
slug: lora-pixel-quality
type: experiment
status: active
hypothesis: |
  Does the TB1 LoRA (41K params on action_encode) preserve the WM's video-prediction quality? Compare PSNR/SSIM/LPIPS on reconstructed rollouts with LoRA OFF (frozen baseline, odd71s: PSNR=27.04 SSIM=0.921 LPIPS=0.088) vs LoRA ON (best-seed weights from lora-robustness-ci). If quality drops significantly the fix has a real cost; if negligible the LoRA is free. This is required for paper claim that the fix does not degrade the WM.
parents: ["[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: null
github-branch: exp/hojt7s-lora-pixel-quality
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# hojt7s — lora-pixel-quality

## Hypothesis
Does the TB1 LoRA (41K params on action_encode) preserve the WM's video-prediction quality? Compare PSNR/SSIM/LPIPS on reconstructed rollouts with LoRA OFF (frozen baseline, odd71s: PSNR=27.04 SSIM=0.921 LPIPS=0.088) vs LoRA ON (best-seed weights from lora-robustness-ci). If quality drops significantly the fix has a real cost; if negligible the LoRA is free. This is required for paper claim that the fix does not degrade the WM.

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
