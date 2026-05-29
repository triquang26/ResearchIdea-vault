---
id: ryl230
slug: lora-ae-recon-multitask
type: experiment
status: completed
hypothesis: 'Action encoder LoRA + reconstruction loss multitask. Cross-attn multitask (ud2vlq) proved encoder is the bottleneck: 101M attn2 params with recon+contrastive achieves PSNR+0.24dB but 0/9 separated. Action encoder LoRA (btwgsb) achieves cos-0.34 but PSNR-6.5dB. New: combine both signals — rank-8 LoRA on action_encode only (41K params) with L_total = L_sep + λ_r*L_recon + λ_p*L_enc_pres. L_recon directly optimizes video quality (latent MSE), L_enc_pres keeps encoder output close to frozen. Target: cos_sep<0 AND PSNR_delta>-2dB.

  '
parents:
- '[[2026-05-ud2vlq-cross-attn-lora-unet]]'
- '[[2026-05-btwgsb-lora-action-encoder-resensitize]]'
links: []
github-repo: null
github-branch: exp/ryl230-lora-ae-recon-multitask
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: 2026-05-30
tags: []
metrics:
  lora_rank: 8
  trainable_params: 41016
  lr: 5e-4
  n_steps: 800
  baseline_cos_sep: 0.99788
  config_A_lambda_r1.0_p0.0_cos_sep: 0.88538
  config_A_n_separated: 0
  config_A_enc_pres: 0.357
  config_A_proxy_enc_cos_final: -0.965
  config_B_lambda_r0.5_p0.5_cos_sep: 0.83816
  config_B_n_separated: 0
  config_B_enc_pres: 0.513
  config_C_lambda_r1.0_p0.2_cos_sep: 0.84791
  config_C_n_separated: 0
  config_C_enc_pres: 0.689
  verdict: NEGATIVE_all_configs
  key_insight: recon_loss_prevents_midblock_separation_frozen_unet_resuppresses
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
