---
id: syl6c3
slug: lora-robustness-ci
type: experiment
status: completed
hypothesis: '5-seed reproducibility study for the TB1 LoRA fix. The original validated run (btwgsb) shows cos 0.998->-0.336 but re-runs without a fixed RNG seed show variance (-0.14 to -0.37). This node reports mean±CI over 5 seeds (0-4) for: mid_block cos_after, n_trajs_separated (<0), preservation cos (time_shift_1). Seeded init is required before any paper submission.

  '
parents:
- '[[2026-05-btwgsb-lora-action-encoder-resensitize]]'
links: []
github-repo: null
github-branch: exp/syl6c3-lora-robustness-ci
github-commit: c2102e704a0835b14a78d14692684c4464dfa2b0
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- robustness
- ci
- reproducibility
- seeded
- lora
metrics:
  n_seeds: 5
  n_trajs: 9
  excluded_traj54: window-mismatch
  mean_cos_after: -0.054
  std_cos_after: 0.449
  best_seed: 2
  best_seed_cos_after: -0.44
  best_seed_ci95_lo: -0.744
  best_seed_ci95_hi: -0.04
  pooled_ci95_lo: -0.234
  pooled_ci95_hi: 0.126
  n_separated_mean: 6.0
  n_separated_std: 2.35
  seed1_failure: true
  preservation_cos_mean: 0.996
  verdict: BRITTLE_proof_of_concept
---

# syl6c3 — lora-robustness-ci

## Hypothesis
5-seed reproducibility study for the TB1 LoRA fix. The original validated run (btwgsb) shows cos 0.998->-0.336 but re-runs without a fixed RNG seed show variance (-0.14 to -0.37). This node reports mean±CI over 5 seeds (0-4) for: mid_block cos_after, n_trajs_separated (<0), preservation cos (time_shift_1). Seeded init is required before any paper submission.

## Parents
- [[2026-05-btwgsb-lora-action-encoder-resensitize]]

## Method
scripts/lora_robustness_ci.py. Seeded init (torch.manual_seed per seed), rank-8 LoRA on action_encode,
400 steps lr=1e-3, n=9 active trajs (traj 54 excluded: window-mismatch). 5 seeds [0-4].
Bootstrap CI n_resamples=2000 over per-traj cos_after values per seed (best seed) and pooled.

## Results
| seed | mean_cos | n_sep/9 | preservation |
|------|----------|---------|--------------|
| 0 | -0.086 | 7 | 0.997 |
| **1** | **+0.676** | **2** | 0.999 |
| 2 | -0.440 | 7 | 0.997 |
| 3 | -0.017 | 6 | 0.999 |
| 4 | -0.404 | 8 | 0.988 |
| **mean±std** | **-0.054±0.449** | **6.0±2.4** | **0.996** |

Best seed (2) 95% CI: **[-0.744, -0.040]** (n=9 trajs, 2000 bootstrap). Pooled (n=45): [-0.234, +0.126] **straddles zero**.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**BRITTLE proof-of-concept.** 4/5 seeds achieve mean_cos<0 and 6-8/9 trajs separated. Seed 1 fails
catastrophically (mean+0.676, 2/9) — the 400-step label-free contrastive is ill-conditioned at n=9.
Pooled 95% CI straddles zero → cannot make a strong paper claim with current setup.
The preservation of recoverable axes (time_shift cos 0.996) is robust across all seeds.
Diagnosis: n=9 is too small for reliable contrastive convergence; the fix needs either more data,
a reconstruction-regularization term, or a more stable training objective. The *best-seed* result
(cos=-0.44, CI [-0.74,-0.04]) is a proof that the encoder pathway is not fundamentally locked.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
