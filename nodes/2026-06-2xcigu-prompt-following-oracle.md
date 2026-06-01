---
id: 2xcigu
slug: prompt-following-oracle
type: experiment
status: active
hypothesis: |
  Gripper-blindness is a frozen-UNet FREEDOM deficit, not a signal deficit. Prior fixes (btwgsb) achieved feature-space separation (mid_block cos 0.998->-0.34) but never moved PIXELS, and re-suppression (7sm4oh/ud2vlq) shows a frozen UNet re-converges its output latent so encoder-side fixes never reach the rendered video. Test: unfreeze a small slice of the OUTPUT-side generative path (LoRA rank-16 on up_blocks[1:3] cross-attn to_q/to_k/to_v/to_out), keep the existing 7D action conditioning, train through the model's own plain EDM diffusion loss (NO spatial gripper mask) with transition-window oversampling, and measure whether decoded pixels follow a FLIPPED gripper command on HELD-OUT initial conditions (trajs 86/21/13 never trained). Primary metric: held-out wrist-view demo-vs-flip mean-abs pixel diff (mad) >> frozen-model mad (target >=5x), plus an openness sign-agreement test (anti-memorization: pred_flip must DIVERGE from GT_demo in the commanded direction) and a both-directions table (command axis must dominate GT axis). Two publishable outcomes: pixels follow command => blindness was missing freedom (frozen UNet), re-suppression explained; pixels still frozen => blindness is intrinsic (gripper footprint too small for the pixel loss to penalize), motivating explicit reweight with evidence.
parents: ["[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: null
github-branch: exp/2xcigu-prompt-following-oracle
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# 2xcigu — prompt-following-oracle

## Hypothesis
Gripper-blindness is a frozen-UNet FREEDOM deficit, not a signal deficit. Prior fixes (btwgsb) achieved feature-space separation (mid_block cos 0.998->-0.34) but never moved PIXELS, and re-suppression (7sm4oh/ud2vlq) shows a frozen UNet re-converges its output latent so encoder-side fixes never reach the rendered video. Test: unfreeze a small slice of the OUTPUT-side generative path (LoRA rank-16 on up_blocks[1:3] cross-attn to_q/to_k/to_v/to_out), keep the existing 7D action conditioning, train through the model's own plain EDM diffusion loss (NO spatial gripper mask) with transition-window oversampling, and measure whether decoded pixels follow a FLIPPED gripper command on HELD-OUT initial conditions (trajs 86/21/13 never trained). Primary metric: held-out wrist-view demo-vs-flip mean-abs pixel diff (mad) >> frozen-model mad (target >=5x), plus an openness sign-agreement test (anti-memorization: pred_flip must DIVERGE from GT_demo in the commanded direction) and a both-directions table (command axis must dominate GT axis). Two publishable outcomes: pixels follow command => blindness was missing freedom (frozen UNet), re-suppression explained; pixels still frozen => blindness is intrinsic (gripper footprint too small for the pixel loss to penalize), motivating explicit reweight with evidence.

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
