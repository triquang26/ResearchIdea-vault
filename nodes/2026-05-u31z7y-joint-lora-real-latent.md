---
id: u31z7y
slug: joint-lora-real-latent
type: experiment
status: completed
hypothesis: 'Joint LoRA (enc+attn2) with REAL video latents in training. jzebrt CI proved: dummy-latent training (proxy -0.65) does not transfer to real-video eval (cos_sep 0.87). Root cause: UNet spatial convolutions with real video content dwarf the action conditioning delta in dummy regime. Fix: use s.initial_latent (real encoded frame) as the latent base for training forward pass, matching the FeatureExtractor eval path. Expected: sep that actually transfers to eval. Risk: higher memory per step due to real latents.

  '
parents:
- '[[2026-05-jzebrt-joint-lora-enc-attn2]]'
links: []
github-repo: null
github-branch: exp/u31z7y-joint-lora-real-latent
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: 2026-05-30
tags: []
metrics:
  lora_rank: 8
  trainable_params: 964664
  lr: 1e-4
  n_steps: 800
  lambda_pres: 0.3
  n_seeds: 3
  baseline_cos_sep: 0.99819
  cos_sep_mean: 0.8624
  cos_sep_std: 0.0204
  n_sep_mean: 0.0
  psnr_delta_mean_db: -1.05
  proxy_mid_cos_final: -0.695
  a_star_ready: false
  root_cause: featureextractor_uses_25step_denoising_pipeline_torch_no_grad_proxy_single_step_sigma05_distributions_mismatch
---

# u31z7y — joint-lora-real-latent

## Hypothesis
Joint LoRA (enc+attn2) with REAL video latents in training. jzebrt CI proved: dummy-latent training (proxy -0.65) does not transfer to real-video eval (cos_sep 0.87). Root cause: UNet spatial convolutions with real video content dwarf the action conditioning delta in dummy regime. Fix: use s.initial_latent (real encoded frame) as the latent base for training forward pass, matching the FeatureExtractor eval path. Expected: sep that actually transfers to eval. Risk: higher memory per step due to real latents.

## Parents
- [[2026-05-jzebrt-joint-lora-enc-attn2]]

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
