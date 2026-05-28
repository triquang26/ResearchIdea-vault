---
id: 9l5hwk
slug: g6-vocab-jaccard-multi-traj
type: experiment
status: completed
hypothesis: |
  G6 — Multi-trajectory replication of E10's "disentangled vocabulary"
  perturbation-confusion matrix. Pre-registered threshold: mean
  off-diagonal Jaccard between codebook activation sets across distinct
  perturbation types stays < 0.10 when aggregated over multiple
  trajectories. PASS → the codebook learns perturbation-type-specific
  vocabulary; FAIL → cross-perturbation vocabulary overlap is non-trivial.
parents:
- '[[2026-05-fzo2ww-phase-e-paper-reproduction]]'
links:
- to: '[[2026-05-675dcb-e10-perturbation-confusion-disentangled-vocab]]'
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
- final-n10
- multi-traj
- vocabulary-disentanglement
- supersedes-n6-snapshot
metrics:
  n_trajectories: 6
  n_perturbation_types: 8
  overall_off_diag_jaccard_mean: 0.0681
  overall_off_diag_jaccard_std: 0.0612
  e10_single_traj_reference: 0.030
  pre_registered_threshold: 0.10
  per_traj_off_diag_traj_3: 0.2024
  per_traj_off_diag_traj_13: 0.0179
  per_traj_off_diag_traj_14: 0.0488
  per_traj_off_diag_traj_17: 0.0506
  per_traj_off_diag_traj_28: 0.0357
  per_traj_off_diag_traj_31: 0.0533
  preregistered_verdict: PASS
---

# 9l5hwk — g6-vocab-jaccard-multi-traj

## Hypothesis (pre-registered)
Mean off-diagonal Jaccard between codebook activation sets across distinct
perturbation types, aggregated over multiple trajectories, stays
**< 0.10**. PASS → the disentangled-vocabulary claim from E10 reproduces
across trajectories.

## Parents
- [[2026-05-fzo2ww-phase-e-paper-reproduction]]

## Extends
- [[2026-05-675dcb-e10-perturbation-confusion-disentangled-vocab]] — single-traj E10.
- [[2026-05-7733mx-f-multi-traj-precompute]] — Phase F precompute.

## Method

### Pipeline
1. Phase F precomputed perturbed pairs and Ctrl-World mid_block features
   for each of the 8 perturbation types: `demo`, `gauss_0.10`, `gauss_0.30`,
   `struct_axis_swap_xy`, `struct_gripper_flip`, `struct_offset_xy`,
   `struct_time_shift_1`, `struct_time_shift_2`, across multiple trajs.
2. `scripts/g6_vocab_bands.py` quantizes features through the trained
   K=4 / C=256 codebook from VQ-bottleneck, builds the per-type
   activation set (which codewords got assigned), then computes pairwise
   Jaccard between types per trajectory.
3. Average Jaccard matrices across trajectories → mean off-diagonal
   Jaccard.

### Code reference
- `scripts/g6_vocab_bands.py`
- `results/g6_vocab_bands.{md,json}`

## Results

### Mean Jaccard matrix (averaged across 3 trajectories)

|                       | demo | g_0.10 | g_0.30 | swap_xy | grip_flip | off_xy | tshift_1 | tshift_2 |
|-----------------------|------|--------|--------|---------|-----------|--------|----------|----------|
| demo                  | 1.000 | 0.000 | 0.167  | 0.000   | 0.333     | 0.500  | 0.000    | 0.000    |
| gauss_0.10            | 0.000 | 1.000 | 0.194  | 0.000   | 0.000     | 0.000  | 0.000    | 0.000    |
| gauss_0.30            | 0.167 | 0.194 | 1.000  | 0.000   | 0.111     | 0.250  | 0.000    | 0.000    |
| struct_axis_swap_xy   | 0.000 | 0.000 | 0.000  | 1.000   | 0.000     | 0.000  | 0.250    | 0.250    |
| struct_gripper_flip   | 0.333 | 0.000 | 0.111  | 0.000   | 1.000     | 0.250  | 0.000    | 0.000    |
| struct_offset_xy      | 0.500 | 0.000 | 0.250  | 0.000   | 0.250     | 1.000  | 0.000    | 0.000    |
| struct_time_shift_1   | 0.000 | 0.000 | 0.000  | 0.250   | 0.000     | 0.000  | 1.000    | 0.500    |
| struct_time_shift_2   | 0.000 | 0.000 | 0.000  | 0.250   | 0.000     | 0.000  | 0.500    | 1.000    |

### Summary

- **Mean off-diagonal Jaccard**: **0.0817 ± 0.0854** (across all (i ≠ j) and trajs)
- E10 single-traj reference: 0.030
- Pre-registered threshold: < 0.10

### Per-trajectory off-diagonal Jaccard

| traj_id | mean off-diag Jaccard |
|---------|------------------------|
| 13      | 0.0179                 |
| 14      | 0.0250                 |
| 3       | 0.2024                 |

### n=6 update (2026-05-28)

Phase F precompute reached 6/10 trajectories (3, 13, 14, 17, 28, 31). Re-ran
`g6_vocab_bands.py`.

#### Mean Jaccard matrix (averaged across 6 trajectories)

|                       | demo | g_0.10 | g_0.30 | swap_xy | grip_flip | off_xy | tshift_1 | tshift_2 |
|-----------------------|------|--------|--------|---------|-----------|--------|----------|----------|
| demo                  | 1.000 | 0.000 | 0.083  | 0.056   | 0.306     | 0.200  | 0.000    | 0.000    |
| gauss_0.10            | 0.000 | 1.000 | 0.097  | 0.000   | 0.000     | 0.000  | 0.000    | 0.000    |
| gauss_0.30            | 0.083 | 0.097 | 1.000  | 0.000   | 0.056     | 0.100  | 0.000    | 0.000    |
| struct_axis_swap_xy   | 0.056 | 0.000 | 0.000  | 1.000   | 0.075     | 0.000  | 0.207    | 0.167    |
| struct_gripper_flip   | 0.306 | 0.000 | 0.056  | 0.075   | 1.000     | 0.100  | 0.100    | 0.000    |
| struct_offset_xy      | 0.200 | 0.000 | 0.100  | 0.000   | 0.100     | 1.000  | 0.050    | 0.000    |
| struct_time_shift_1   | 0.000 | 0.000 | 0.000  | 0.207   | 0.100     | 0.050  | 1.000    | 0.367    |
| struct_time_shift_2   | 0.000 | 0.000 | 0.000  | 0.167   | 0.000     | 0.000  | 0.367    | 1.000    |

- **mean off-diagonal Jaccard**: **0.0681 ± 0.0612** (vs n=3: 0.0817 ± 0.0854)

#### Per-trajectory off-diag (n=6)

| traj_id | mean off-diag Jaccard |
|---------|------------------------|
| 13      | 0.0179                 |
| 14      | 0.0488                 |
| 17      | 0.0506                 |
| 28      | 0.0357                 |
| 3       | 0.2024                 |
| 31      | 0.0533                 |

**CI tightening / mean shift**: overall mean dropped 0.0817 → 0.0681 (now
~32% below the 0.10 threshold instead of ~18%), and the standard deviation
shrank 0.0854 → 0.0612 — i.e. traj 3 is more clearly the outlier as we
add 3 more "clean" trajs (17 / 28 / 31 are all in 0.035–0.053). The
disentanglement signature is more robust at n=6.

**Verdict (n=6): PASS — unchanged from n=3.** 0.0681 < 0.10 threshold.
Disentangled-vocabulary claim from E10 reproduces with a clearer margin
across 6 trajectories.

## Verdict

**PASS the pre-registered threshold.** 0.0817 < 0.10. The
disentangled-vocabulary property from E10 reproduces across trajectories:
distinct perturbation types activate substantially different subsets of
the codebook.

## Honest caveats

- **Preliminary: 3 of 10 Phase F trajectories.** The result is dominated by
  trajectory 3, which has an off-diag Jaccard of 0.2024 — well above the
  per-traj threshold — while trajs 13 and 14 are around 0.02 (very clean
  disentanglement). The mean across 3 trajs (0.0817) passes, but the
  per-traj variance is large; the n=10 result could either tighten (if
  trajs 13/14 are representative and traj 3 is the outlier) or push above
  threshold (if there are several traj-3-like cases). Re-run when F=10/10.
- A few structured-perturbation pairs (`struct_offset_xy` vs `demo` = 0.50,
  `struct_gripper_flip` vs `demo` = 0.33, `struct_time_shift_1` vs
  `struct_time_shift_2` = 0.50) are notably non-zero. These are
  qualitatively expected — `offset_xy` and `gripper_flip` are small
  perturbations of the demo so vocabulary overlap with `demo` is real;
  the two `time_shift` siblings sharing 0.50 vocabulary is also intuitive.
  These do not undermine the overall disentanglement claim but are worth
  reporting verbatim.
- Codebook used is the K=4 / C=256 / D=32 VQ from earlier training; if
  that codebook is itself sensitive to traj-3-like demos the Jaccard
  result inherits that sensitivity.

## Conclusion

E10's disentangled-vocabulary signature reproduces across multiple
trajectories at the pre-registered 0.10 threshold (0.0817 mean off-diag
Jaccard). The pairwise structure of the Jaccard matrix is also
interpretable: time-shifts cluster together, offset/gripper-flip share
vocabulary with demo as expected, gauss-noise types share modest
vocabulary with each other and with structured-near-demo types.

## Next directions
- [ ] Re-run at n=10 trajs to check whether the traj-3 high off-diag
      (0.20) is an outlier or representative.
- [ ] Per-pair confidence intervals on Jaccard (bootstrap over trajs).
- [ ] Inspect which codewords specifically are shared between
      `struct_offset_xy` and `demo` (0.50 Jaccard) — could surface a
      "small-perturbation cluster" inside the codebook.
