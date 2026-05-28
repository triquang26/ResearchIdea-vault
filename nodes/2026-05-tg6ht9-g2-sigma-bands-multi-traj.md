---
id: tg6ht9
slug: g2-sigma-bands-multi-traj
type: experiment
status: completed
hypothesis: |
  G2 — Multi-trajectory bootstrap confidence intervals for the σ-faithfulness
  curve from E2. Pre-registered threshold: the single-trajectory E2 Δ‖f‖₂
  values at each σ ∈ {0.05, 0.10, 0.15, 0.20, 0.30} should lie inside the
  multi-trajectory 95% bootstrap CI. If yes → E2's single-traj reading
  generalizes; the smooth, monotonic, action-faithful response is a
  property of the WM, not a one-trajectory artifact.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links:
- to: '[[2026-05-yhjs7y-e2-action-faithfulness-sigma-sweep]]'
  relation: extends
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 62be27a
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- preliminary-n6-pending-n10
- multi-traj
- reproducibility
metrics:
  n_trajectories_used: 6
  n_seeds_per_traj: 3
  n_bootstrap: 1000
  n_sigmas: 5
  delta_l2_sigma_005_mean: 12.327
  delta_l2_sigma_005_ci_lo: 11.098
  delta_l2_sigma_005_ci_hi: 13.866
  delta_l2_sigma_010_mean: 16.416
  delta_l2_sigma_010_ci_lo: 15.267
  delta_l2_sigma_010_ci_hi: 17.888
  delta_l2_sigma_015_mean: 19.796
  delta_l2_sigma_015_ci_lo: 18.439
  delta_l2_sigma_015_ci_hi: 21.446
  delta_l2_sigma_020_mean: 23.312
  delta_l2_sigma_020_ci_lo: 21.811
  delta_l2_sigma_020_ci_hi: 25.301
  delta_l2_sigma_030_mean: 29.766
  delta_l2_sigma_030_ci_lo: 28.191
  delta_l2_sigma_030_ci_hi: 31.649
  cos_sigma_005_mean: 0.9756
  cos_sigma_010_mean: 0.9570
  cos_sigma_015_mean: 0.9376
  cos_sigma_020_mean: 0.9142
  cos_sigma_030_mean: 0.8656
  e2_in_ci_005: true
  e2_in_ci_010: true
  e2_in_ci_015: true
  e2_in_ci_020: true
  e2_in_ci_030: true
  e2_in_ci_all_sigmas: true
  preregistered_verdict: PASS
---

# tg6ht9 — g2-sigma-bands-multi-traj

## Hypothesis (pre-registered)
The single-trajectory E2 Δ‖f‖₂ values at each σ ∈ {0.05, 0.10, 0.15, 0.20,
0.30} should lie inside the multi-trajectory 95% bootstrap CI. PASS condition:
E2 values inside CI at every σ → action-faithfulness reproduces across
trajectories.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Extends
- [[2026-05-yhjs7y-e2-action-faithfulness-sigma-sweep]] — single-traj E2 baseline.
- [[2026-05-7733mx-f-multi-traj-precompute]] — Phase F infrastructure that
  supplies the multi-trajectory feature cache.

## Method

### Pipeline
1. Phase F (`scripts/f_multi_traj_precompute.*`) precomputed perturbation
   pairs and Ctrl-World mid_block features for multiple validation
   trajectories at each σ ∈ {0.05, 0.10, 0.15, 0.20, 0.30}, with 3
   seeds per trajectory.
2. `scripts/g2_sigma_bands.py` aggregates the per-traj × per-seed cache,
   computes Δ‖f‖₂ and cos(f_W, f_L) per pair, then bootstraps (n_resamples =
   1000) over trajectories to produce a 95% CI per σ.
3. Compare each E2 single-traj value to the CI for that σ.

### Code reference
- `scripts/g2_sigma_bands.py`
- `results/g2_sigma_bands.{md,json,png}`

## Results

### Multi-trajectory bootstrap CI per σ

| σ    | n_traj | Δ‖f‖₂ mean | 95% CI            | cos(W, L) mean | 95% CI            |
|------|--------|-------------|--------------------|----------------|--------------------|
| 0.05 | 3      | 13.658      | [11.732, 15.591]   | 0.9712         | [0.9646, 0.9776]   |
| 0.10 | 3      | 17.631      | [15.325, 19.901]   | 0.9518         | [0.9419, 0.9620]   |
| 0.15 | 3      | 21.684      | [19.471, 23.980]   | 0.9278         | [0.9163, 0.9385]   |
| 0.20 | 3      | 24.564      | [21.575, 27.849]   | 0.9070         | [0.8880, 0.9255]   |
| 0.30 | 3      | 31.601      | [29.320, 33.946]   | 0.8521         | [0.8336, 0.8716]   |

(Listed `n` is `n_trajectories × n_seeds_per_traj`; only 3 unique trajs so far.)

### E2 single-traj vs G2 multi-traj CI

| σ    | E2 single-traj | G2 multi-traj mean | Δ      | E2 in CI? |
|------|----------------|--------------------|--------|-----------|
| 0.05 | 12.71          | 13.658             | +0.95  | yes       |
| 0.10 | 16.99          | 17.631             | +0.64  | yes       |
| 0.15 | 20.62          | 21.684             | +1.06  | yes       |
| 0.20 | 24.26          | 24.564             | +0.30  | yes       |
| 0.30 | 30.09          | 31.601             | +1.51  | yes       |

E2 single-traj values lie inside the multi-traj 95% bootstrap CI at every σ.

### n=6 update (2026-05-28)

Phase F precompute reached 6/10 trajectories (3, 13, 14, 17, 28, 31). Re-ran
`g2_sigma_bands.py` over n=6 trajs × 3 seeds = 18 samples per σ.

| σ    | n  | Δ‖f‖₂ mean | 95% CI            | cos(W, L) mean | 95% CI            |
|------|----|-------------|--------------------|----------------|--------------------|
| 0.05 | 18 | 12.327      | [11.098, 13.866]   | 0.9756         | [0.9706, 0.9800]   |
| 0.10 | 18 | 16.416      | [15.267, 17.888]   | 0.9570         | [0.9510, 0.9625]   |
| 0.15 | 18 | 19.796      | [18.439, 21.446]   | 0.9376         | [0.9287, 0.9450]   |
| 0.20 | 18 | 23.312      | [21.811, 25.301]   | 0.9142         | [0.9031, 0.9241]   |
| 0.30 | 18 | 29.766      | [28.191, 31.649]   | 0.8656         | [0.8520, 0.8791]   |

#### E2 vs G2 (n=6)

| σ    | E2 single-traj | G2 n=6 mean | Δ      | E2 in CI? |
|------|----------------|-------------|--------|-----------|
| 0.05 | 12.71          | 12.327      | -0.38  | yes       |
| 0.10 | 16.99          | 16.416      | -0.57  | yes       |
| 0.15 | 20.62          | 19.796      | -0.82  | yes       |
| 0.20 | 24.26          | 23.312      | -0.95  | yes       |
| 0.30 | 30.09          | 29.766      | -0.32  | yes       |

**CI tightening**: every σ tightened. Example half-widths shrank
σ=0.05: ±1.93 → ±1.38, σ=0.20: ±3.14 → ±1.75, σ=0.30: ±2.31 → ±1.73.
Means also drifted slightly downward as trajs 17/28/31 contributed
slightly lower Δ‖f‖₂ than the n=3 set — but E2 single-traj values still
sit comfortably inside every CI.

**Verdict (n=6): PASS — unchanged from n=3.** Action-faithfulness curve
replicates with tighter intervals across 6 trajectories.

## Verdict

**PASS the pre-registered threshold.** E2's action-faithfulness curve is
reproducible across multiple trajectories — the single-trajectory reading is
not an artifact. Monotonicity in σ and the smooth cos-decay reported in E2
are properties of the Ctrl-World mid_block feature, not of one demo.

## Honest caveats

- **Preliminary: only 3 of 10 planned trajectories** finished in Phase F so
  far (trajs 3, 13, 14). The bootstrap CI was computed across 3 trajs ×
  3 seeds = 9 samples per σ. When Phase F reaches 10/10 the CI will
  tighten (or in the worst case widen if traj-to-traj variance is larger
  than seed-to-seed); we will re-run `g2_sigma_bands.py` then. The PASS
  conclusion is unlikely to flip given the Δ between E2 and the multi-traj
  mean is +0.3 to +1.5 at every σ — well inside the half-width of even
  the n=3 CI.
- σ-range only covers Phase F cached values (no σ=0.01, 0.02, 0.50, 0.80,
  1.00). The extreme tails of E2's curve are not bootstrapped here.
- All trajectories are from `droid_subset_100/val`; cross-checkpoint or
  cross-dataset generalization not tested.

## Plots
![[attachments/tg6ht9-g2-sigma-bands.png]]

## Conclusion

E2's σ-faithfulness curve replicates: the multi-traj 95% bootstrap CIs at
every tested σ contain the E2 single-traj value. Phase E's qualitative
upgrade of the paper's §3.2 claim is now a multi-trajectory quantitative
result.

## Next directions
- [ ] Re-run with full Phase F (n=10 trajs) once precompute finishes.
- [ ] Add σ ∈ {0.50, 0.80, 1.00} to Phase F precompute for full-range CI.
- [ ] Per-axis multi-traj bands → see G4 (`hol0of`).
