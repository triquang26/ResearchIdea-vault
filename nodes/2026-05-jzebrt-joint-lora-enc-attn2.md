---
id: jzebrt
slug: joint-lora-enc-attn2
type: experiment
status: active
hypothesis: 'Joint LoRA on both action_encoder AND attn2 cross-attention. ryl230 proved: encoder proxy reaches -0.965 but frozen UNet re-suppresses to mid_block 0.885. Key insight: if attn2 is ALSO trainable, it can learn to AMPLIFY the encoder separation signal instead of suppressing it. Train rank-8 LoRA on both action_encode (41K) AND all 32 attn2 to_k+to_v (461K) = 502K total. L_sep computed at mid_block level. No recon loss (ryl230 proved recon fights separation). Hypothesis: joint optimization breaks the frozen UNet re-suppression — attn2 LoRA amplifies gripper signal while action_enc LoRA generates it.

  '
parents:
- '[[2026-05-ryl230-lora-ae-recon-multitask]]'
- '[[2026-05-ud2vlq-cross-attn-lora-unet]]'
links: []
github-repo: null
github-branch: exp/jzebrt-joint-lora-enc-attn2
github-commit: null
date-created: 2026-05-30
date-started: 2026-05-30
date-completed: null
tags: []
metrics:
  lora_rank: 8
  trainable_params: 502000
  lr: 1e-4
  n_steps: 1200
  lambda_pres: 0.3
  pres_type: feat_midblock
  baseline_cos_sep: 0.99813
  configA_no_pres_cos_sep: 0.32335
  configA_n_separated: 3
  configA_verdict: PARTIAL
  configB_enc_pres05_cos_sep: 0.90709
  configB_n_separated: 0
  configB_verdict: NEGATIVE
  configC_feat_pres03_cos_sep: -0.05902
  configC_n_separated: 5
  configC_verdict: HERO_one_run
  configC_psnr_rerun_cos_sep: 0.70684
  configC_psnr_rerun_n_separated: 0
  configC_psnr_delta_db: -0.7
  caveat: result_brittle_rng_dependent
  ci_study_pending: true
---

# jzebrt — joint-lora-enc-attn2

## Hypothesis
Joint LoRA on both action_encoder AND attn2 cross-attention. ryl230 proved: encoder proxy reaches -0.965 but frozen UNet re-suppresses to mid_block 0.885. Key insight: if attn2 is ALSO trainable, it can learn to AMPLIFY the encoder separation signal instead of suppressing it. Train rank-8 LoRA on both action_encode (41K) AND all 32 attn2 to_k+to_v (461K) = 502K total. L_sep computed at mid_block level. No recon loss (ryl230 proved recon fights separation). Hypothesis: joint optimization breaks the frozen UNet re-suppression — attn2 LoRA amplifies gripper signal while action_enc LoRA generates it.

## Parents
- [[2026-05-ryl230-lora-ae-recon-multitask]]\n- [[2026-05-ud2vlq-cross-attn-lora-unet]]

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
