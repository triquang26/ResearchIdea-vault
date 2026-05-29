---
id: xrj72x
slug: lora-preservation-regularizer
type: experiment
status: completed
hypothesis: 'Fix the TB1 LoRA training (btwgsb) which degrades pixel quality by -6.5dB (hojt7s) and is brittle (syl6c3 pooled CI straddles zero). Root cause: training has no preservation term so demo encoding drifts arbitrarily from the frozen baseline (cos_feat_off_vs_on=0.176). This node adds L_pres = relu(0.95 - cos(enc_lora(demo), enc_frozen(demo))) as regularizer alongside the existing L_sep = relu(cos_df + 0.5). Also adds seeded init. Goal: separation (cos_after << 0) WITHOUT pixel degradation (PSNR delta < 1dB, cos_feat_off_vs_on > 0.95). If achieved: A*-level method claim.

  '
parents:
- '[[2026-05-syl6c3-lora-robustness-ci]]'
- '[[2026-05-hojt7s-lora-pixel-quality]]'
links: []
github-repo: null
github-branch: exp/xrj72x-lora-preservation-regularizer
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# xrj72x — lora-preservation-regularizer

## Hypothesis
Fix the TB1 LoRA training (btwgsb) which degrades pixel quality by -6.5dB (hojt7s) and is brittle (syl6c3 pooled CI straddles zero). Root cause: training has no preservation term so demo encoding drifts arbitrarily from the frozen baseline (cos_feat_off_vs_on=0.176). This node adds L_pres = relu(0.95 - cos(enc_lora(demo), enc_frozen(demo))) as regularizer alongside the existing L_sep = relu(cos_df + 0.5). Also adds seeded init. Goal: separation (cos_after << 0) WITHOUT pixel degradation (PSNR delta < 1dB, cos_feat_off_vs_on > 0.95). If achieved: A*-level method claim.

## Parents
- [[2026-05-syl6c3-lora-robustness-ci]]\n- [[2026-05-hojt7s-lora-pixel-quality]]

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
