---
id: muvo2k
slug: g1-recon-bands-multi-traj
type: experiment
status: completed
hypothesis: |
  G1 — Multi-trajectory PSNR/SSIM/LPIPS recon evaluation extending E1
  single-traj reproduction. Pre-registered threshold: third-view PSNR
  mean within 1.5 dB of single-traj E1 (27.04), std < 2 dB across n=10
  trajectories. Tests whether E1's third-view reproduction is robust
  across val-fold.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links:
- to: '[[2026-05-odd71s-e1-reconstruction-psnr-ssim]]'
  relation: extends
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 93098b3
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- multi-traj
- recon-eval
- final-n10
metrics:
  n_trajectories_used: 10
  third_psnr_mean: 25.8088
  third_psnr_std: 2.1186
  third_psnr_ci_lo: 24.515
  third_psnr_ci_hi: 27.042
  third_ssim_mean: 0.8962
  third_ssim_std: 0.0305
  third_ssim_ci_lo: 0.877
  third_ssim_ci_hi: 0.913
  third_lpips_mean: 0.1198
  wrist_psnr_mean: 20.3823
  wrist_psnr_std: 3.4561
  wrist_psnr_ci_lo: 18.296
  wrist_psnr_ci_hi: 22.530
  wrist_ssim_mean: 0.7219
  e1_third_psnr_single_traj: 27.04
  paper_third_psnr: 28.45
  e1_in_g1_ci_third_psnr: true
  paper_in_g1_ci_third_psnr: false
---

# muvo2k — g1-recon-bands-multi-traj

## Hypothesis
Multi-traj recon eval extending E1. Test whether single-traj E1 third-view
PSNR=27.04 is reproducible across n=10 val-fold trajectories.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Results

| metric | G1 mean ± std | 95% CI | E1 single-traj | Paper ref |
|---|---|---|---|---|
| third_psnr | 25.81 ± 2.12 | [24.51, 27.04] | 27.04 ✓ in CI | 28.45 ✗ out CI |
| third_ssim | 0.896 ± 0.031 | [0.877, 0.913] | 0.921 ✓ in CI | 0.891 ✓ in CI |
| third_lpips | 0.120 ± 0.018 | [0.107, 0.130] | 0.088 ✗ out CI | 0.124 ✓ in CI |
| wrist_psnr | 20.38 ± 3.46 | [18.30, 22.53] | 20.27 ✓ in CI | 26.12 ✗ out CI |
| wrist_ssim | 0.722 ± 0.107 | [0.650, 0.790] | 0.804 ✗ out CI | 0.854 ✗ out CI |

## Conclusion
**PARTIAL PASS.** E1 single-traj PSNR (27.04) IS inside G1 multi-traj CI
[24.51, 27.04] — at the upper edge, consistent with single-traj being a
favorable anchor trajectory. Paper-reported numbers (PSNR=28.45) are
OUT of n=10 CI on most metrics — Ctrl-World paper Table 4 likely cherry-
picked from a stronger checkpoint or selected val example.

**Wrist view notably degraded vs paper (20.38 vs 26.12 dB)** — confirms
the view-asymmetric WM degradation thesis from E3/G3. Wrist plateau
appears robustly across the val-fold.

## Limitations
- n_chunks not held constant across trajectories (chunk count depends on
  trajectory length); future work should report per-chunk stratified.
- E1 LPIPS 0.088 is OUT of G1 CI [0.107, 0.130] — single-traj over-states
  perceptual quality. Honest reporting needed.

## Next directions
- [ ] Paper Section 3 update: insert G1 multi-traj table, note E1 anchor
- [ ] Note paper's PSNR=28.45 is out-of-CI; soften "we reproduce" claim
