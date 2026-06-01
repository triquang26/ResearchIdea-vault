---
id: gjcujd
slug: unfreeze-thin-output
type: experiment
status: active
hypothesis: |
  H-unfreeze-thin: pau6or showed div=cos(pf,pt|gripper) pinned at 1.0 even with action-encoder LoRA free to diverge the conditioning -> the FROZEN UNet re-converges the output latent (re-suppression) before it reaches pixels. Test whether re-suppression is breakable AT THE OUTPUT: unfreeze the thin final slice where the output latent is formed (conv_norm_out + conv_out, 12K, + up_blocks[3].resnets[-1], 5.4M) on top of the full H3 stack (on-policy history + signed steering + clean-ROI + action_encode LoRA). If pf and pt can now diverge (div<1) and follow_flip_corr_box crosses 0, re-suppression is an OUTPUT-path freedom deficit; if div stays 1.0, it is deeper than the last slice (-> H-deep-supervision). Partially relaxes the frozen-WM constraint (5.4M of 2.3B = 0.24%, UNet[0..2] + VAE frozen); PSNR guarded by recon+reg. Demo videos saved to results/gjcujd_demo/.
parents: ["[[2026-06-pau6or-onpolicy-steered]]"]
links: []
github-repo: null
github-branch: exp/gjcujd-unfreeze-thin-output
github-commit: null
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: null
tags: []
metrics: {}
---

# gjcujd — unfreeze-thin-output

## Hypothesis
H-unfreeze-thin: pau6or showed div=cos(pf,pt|gripper) pinned at 1.0 even with action-encoder LoRA free to diverge the conditioning -> the FROZEN UNet re-converges the output latent (re-suppression) before it reaches pixels. Test whether re-suppression is breakable AT THE OUTPUT: unfreeze the thin final slice where the output latent is formed (conv_norm_out + conv_out, 12K, + up_blocks[3].resnets[-1], 5.4M) on top of the full H3 stack (on-policy history + signed steering + clean-ROI + action_encode LoRA). If pf and pt can now diverge (div<1) and follow_flip_corr_box crosses 0, re-suppression is an OUTPUT-path freedom deficit; if div stays 1.0, it is deeper than the last slice (-> H-deep-supervision). Partially relaxes the frozen-WM constraint (5.4M of 2.3B = 0.24%, UNet[0..2] + VAE frozen); PSNR guarded by recon+reg. Demo videos saved to results/gjcujd_demo/.

## Parents
- [[2026-06-pau6or-onpolicy-steered]]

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
