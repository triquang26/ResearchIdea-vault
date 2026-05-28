---
id: vk81dx
slug: g3-horizon-bands-multi-traj
type: experiment
status: completed
hypothesis: |
  G3 — Multi-trajectory bootstrap CI for E3's chunk-2 autoregressive
  barrier. Pre-registered threshold: third-view PSNR drop from chunk_1
  to chunk_2 ≥ 3 dB (E3 single-traj measured -4.6 dB). If yes → the
  autoregressive seam at chunk_2 is a robust structural property.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links:
- to: '[[2026-05-tj5nrh-e3-long-horizon-rollout-drift]]'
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
- horizon-decay
- chunk-2-barrier
- final-n10
- pre-reg-FAIL
metrics:
  n_trajectories_used: 10
  n_chunks_eval: 8
  chunk_0_third_psnr: 31.377
  chunk_1_third_psnr: 27.211
  chunk_2_third_psnr: 24.765
  chunk_2_drop_db: 2.446
  chunk_2_drop_threshold: 3.0
  pre_registered_passed: false
  wrist_plateau_chunks_4_7_mean: 16.45
  wrist_chunk_0_psnr: 28.806
  third_chunk_7_psnr: 22.448
  wrist_chunk_7_psnr: 16.545
  view_asymmetry_chunk_0: -2.57
  view_asymmetry_chunk_7: -5.90
---

# vk81dx — g3-horizon-bands-multi-traj

## Hypothesis
Multi-traj eval of E3 chunk-2 barrier. n=10 trajs × 8 chunks per traj.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Results

### Per-chunk PSNR (multi-traj with bootstrap CI)

| chunk | n | third PSNR μ | 95% CI | wrist PSNR μ | 95% CI |
|---|---|---|---|---|---|
| 0 | 10 | 31.38 | [30.36, 32.22] | 28.81 | [25.71, 31.80] |
| 1 | 10 | 27.21 | [25.53, 28.98] | 23.19 | [19.52, 27.06] |
| 2 | 10 | 24.77 | [23.19, 26.27] | 19.71 | [17.71, 22.00] |
| 3 | 10 | 23.74 | [22.59, 25.02] | 17.79 | [16.38, 19.16] |
| 4 | 10 | 23.37 | [21.91, 24.70] | 16.85 | [15.40, 18.36] |
| 5 | 10 | 22.92 | [21.48, 24.27] | 16.34 | [14.84, 17.98] |
| 6 | 10 | 22.60 | [21.40, 23.67] | 16.07 | [14.40, 18.04] |
| 7 | 10 | 22.45 | [21.37, 23.55] | 16.55 | [14.77, 18.58] |

### Hypothesis test (pre-registered ≥ 3 dB drop chunk_1 → chunk_2)

- third_PSNR chunk_1 = 27.21, chunk_2 = 24.77 → **drop = +2.45 dB**
- Pre-registered threshold: ≥ 3 dB
- **Verdict: FAIL** by 0.55 dB

## Conclusion
**FAIL pre-registered threshold but qualitative structure HOLDS.** The
single-traj E3 number (-4.6 dB cliff) was a stronger reading than the
multi-traj average (-2.45 dB). The "chunk-2 barrier" survives as a KNEE
in the decay curve, not a hard cliff.

**Wrist plateau is robust**: chunks 4-7 average **16.45 dB** ± small std
across n=10. The two-regime structure (smooth early decay → flat
post-barrier plateau) is preserved.

**View asymmetry GROWS with horizon**:
- chunk_0: third 31.38 vs wrist 28.81 (Δ = -2.57 dB)
- chunk_7: third 22.45 vs wrist 16.55 (Δ = -5.90 dB)
- The third-view degrades smoothly but the wrist hits its plateau earlier
  and stays there.

## Honest framing change
The paper draft says "chunk-2 autoregressive BARRIER" (E3 reading: -4.6 dB).
Multi-traj at n=10 shows -2.45 dB — still notable but should be called
a "KNEE" not "BARRIER" or "CLIFF". Paper Section 5 needs rewording.

## Next directions
- [ ] Paper Section 5: rename "chunk-2 barrier" → "chunk-2 knee" + report
      multi-traj numbers as headline (single-traj as anecdote)
- [ ] G3 figure: per-chunk PSNR(t) with confidence bands instead of single
      curves (already in `results/g3_horizon_bands.json`)
