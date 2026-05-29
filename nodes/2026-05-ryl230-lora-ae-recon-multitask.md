---
id: ryl230
slug: lora-ae-recon-multitask
type: experiment
status: active
hypothesis: |
  Action encoder LoRA + reconstruction loss multitask. Cross-attn multitask (ud2vlq) proved encoder is the bottleneck: 101M attn2 params with recon+contrastive achieves PSNR+0.24dB but 0/9 separated. Action encoder LoRA (btwgsb) achieves cos-0.34 but PSNR-6.5dB. New: combine both signals — rank-8 LoRA on action_encode only (41K params) with L_total = L_sep + λ_r*L_recon + λ_p*L_enc_pres. L_recon directly optimizes video quality (latent MSE), L_enc_pres keeps encoder output close to frozen. Target: cos_sep<0 AND PSNR_delta>-2dB.
parents: ["[[2026-05-ud2vlq-cross-attn-lora-unet]]", "[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: 
github-branch: exp/ryl230-lora-ae-recon-multitask
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: null
tags: []
metrics: {}
---

# ryl230 — lora-ae-recon-multitask

## Hypothesis
Action encoder LoRA + reconstruction loss multitask. Cross-attn multitask (ud2vlq) proved encoder is the bottleneck: 101M attn2 params with recon+contrastive achieves PSNR+0.24dB but 0/9 separated. Action encoder LoRA (btwgsb) achieves cos-0.34 but PSNR-6.5dB. New: combine both signals — rank-8 LoRA on action_encode only (41K params) with L_total = L_sep + λ_r*L_recon + λ_p*L_enc_pres. L_recon directly optimizes video quality (latent MSE), L_enc_pres keeps encoder output close to frozen. Target: cos_sep<0 AND PSNR_delta>-2dB.

## Parents
- [[2026-05-ud2vlq-cross-attn-lora-unet]]\n- [[2026-05-btwgsb-lora-action-encoder-resensitize]]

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
