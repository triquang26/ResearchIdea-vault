---
id: syl6c3
slug: lora-robustness-ci
type: experiment
status: active
hypothesis: |
  5-seed reproducibility study for the TB1 LoRA fix. The original validated run (btwgsb) shows cos 0.998->-0.336 but re-runs without a fixed RNG seed show variance (-0.14 to -0.37). This node reports mean±CI over 5 seeds (0-4) for: mid_block cos_after, n_trajs_separated (<0), preservation cos (time_shift_1). Seeded init is required before any paper submission.
parents: ["[[2026-05-btwgsb-lora-action-encoder-resensitize]]"]
links: []
github-repo: null
github-branch: exp/syl6c3-lora-robustness-ci
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags: []
metrics: {}
---

# syl6c3 — lora-robustness-ci

## Hypothesis
5-seed reproducibility study for the TB1 LoRA fix. The original validated run (btwgsb) shows cos 0.998->-0.336 but re-runs without a fixed RNG seed show variance (-0.14 to -0.37). This node reports mean±CI over 5 seeds (0-4) for: mid_block cos_after, n_trajs_separated (<0), preservation cos (time_shift_1). Seeded init is required before any paper submission.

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
