---
id: hojt7s
slug: lora-pixel-quality
type: experiment
status: completed
hypothesis: 'Does the TB1 LoRA (41K params on action_encode) preserve the WM''s video-prediction quality? Compare PSNR/SSIM/LPIPS on reconstructed rollouts with LoRA OFF (frozen baseline, odd71s: PSNR=27.04 SSIM=0.921 LPIPS=0.088) vs LoRA ON (best-seed weights from lora-robustness-ci). If quality drops significantly the fix has a real cost; if negligible the LoRA is free. This is required for paper claim that the fix does not degrade the WM.

  '
parents:
- '[[2026-05-btwgsb-lora-action-encoder-resensitize]]'
links: []
github-repo: null
github-branch: exp/hojt7s-lora-pixel-quality
github-commit: aea0e13ddfae28050b612263bc475ba53a15ed5f
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- pixel-quality
- psnr
- ssim
- lpips
- reconstruction
- lora
- negative-result
metrics:
  n_trajs: 5
  psnr_before: 24.22
  psnr_after: 17.7
  psnr_delta_db: 6.52
  ssim_before: 0.88
  ssim_after: 0.763
  lpips_before: 0.12
  lpips_after: 0.237
  cos_feat_off_vs_on: 0.176
  e1_baseline_psnr: 27.04
  verdict: QUALITY_DEGRADED
---

# hojt7s — lora-pixel-quality

## Hypothesis
Does the TB1 LoRA (41K params on action_encode) preserve the WM's video-prediction quality? Compare PSNR/SSIM/LPIPS on reconstructed rollouts with LoRA OFF (frozen baseline, odd71s: PSNR=27.04 SSIM=0.921 LPIPS=0.088) vs LoRA ON (best-seed weights from lora-robustness-ci). If quality drops significantly the fix has a real cost; if negligible the LoRA is free. This is required for paper claim that the fix does not degrade the WM.

## Parents
- [[2026-05-btwgsb-lora-action-encoder-resensitize]]

## Method
scripts/lora_pixel_quality.py. Load saved LoRA weights (results/lora_viz/lora_state_dict.pt).
Run full reconstruction pipeline (FeatureExtractor → latent decode) with LoRA OFF vs ON on
n=5 trajs [0,1,2,3,4]. Measure PSNR/SSIM/LPIPS of predicted third-view frames vs ground truth.
Also measure cos(feat_off, feat_on) as feature-level change proxy.

## Results
| traj | PSNR off | PSNR on | ΔPSNR | cos(off,on) |
|------|----------|---------|-------|-------------|
| 0 | 23.78 | 13.68 | -10.1 | 0.131 |
| 1 | 24.43 | 15.96 | -8.5 | 0.053 |
| 2 | 23.39 | 18.86 | -4.5 | 0.207 |
| 3 | 26.73 | 20.16 | -6.6 | 0.203 |
| 4 | 22.76 | 19.83 | -2.9 | 0.283 |
| **mean** | **24.22** | **17.70** | **-6.52 dB** | **0.176** |

E1 baseline (frozen WM, no LoRA): PSNR=27.04, SSIM=0.921, LPIPS=0.088.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**QUALITY_DEGRADED — the paper claim "LoRA does not degrade WM quality" is FALSE** for
the current training setup. The LoRA pushes gripper-flip features to near-antipodal
(cos_gripper −0.34) but in doing so distorts the action encoding so far OOD that the
frozen UNet receives completely mis-conditioned actions, dropping PSNR by **6.5 dB** and
halving feature similarity (cos=0.176). The cos<0.2 between LoRA-on and LoRA-off features
confirms the UNet is receiving a qualitatively different conditioning, not a small perturbation.

**Root cause**: the contrastive loss has NO preservation term — it only pushes gripper-flip
away, allowing demo action encoding to drift arbitrarily from the frozen baseline.
**Fix required**: add a feature-preservation regularizer: keep cos(enc_lora(demo), enc_frozen(demo))
≥ 0.95 while pushing cos(enc_lora(demo), enc_lora(flip)) toward -1. This is the next experiment.

This is an honest negative result that strengthens the audit narrative: learned invariance
is deep enough that naively forcing encoder separation costs pixel quality — the WM and the
pixel objective are entangled at the action-encoder level.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
