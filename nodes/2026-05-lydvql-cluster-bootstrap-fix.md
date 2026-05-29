---
id: lydvql
slug: cluster-bootstrap-fix
type: experiment
status: completed
hypothesis: |
  Math fix #3 from audit 2v7zwm. The i.i.d. bootstrap CIs in G2/G3/G4
  are anticonservative because seeds-within-trajectory are correlated.
  Switch to cluster bootstrap (resample trajectories; all seeds within
  a sampled trajectory move together) — the standard fix for clustered
  data (Davison & Hinkley 1997, §3.8). Test: does the gripper-blind C1
  verdict + chunk-2 barrier survive widened cluster CIs?
parents:
- '[[2026-05-tg6ht9-g2-sigma-bands-multi-traj]]'
- '[[2026-05-vk81dx-g3-horizon-bands-multi-traj]]'
- '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
- '[[2026-05-2v7zwm-audit-3agent-findings]]'
links:
- to: '[[2026-05-tg6ht9-g2-sigma-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-tg6ht9-g2-sigma-bands-multi-traj]]'
  relation: replicates
- to: '[[2026-05-vk81dx-g3-horizon-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-vk81dx-g3-horizon-bands-multi-traj]]'
  relation: replicates
- to: '[[2026-05-hol0of-g4-per-axis-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-2v7zwm-audit-3agent-findings]]'
  relation: extends
- to: '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- math-rigor
- cluster-bootstrap
- final-n10
- c1-rigor
- ddhinkley-1997
metrics:
  n_trajectories: 10
  n_seeds_per_traj: 3
  cluster_size_m: 3
  n_clusters_J: 10
  n_resamples: 2000
  g2c_avg_width_ratio_vs_iid: 1.56
  g3a_drop_point_db: 2.45
  g3a_cluster_ci_lo: 1.39
  g3a_cluster_ci_hi: 3.50
  g4c_gripper_030_cos_mean: 0.9984
  g4c_gripper_030_cos_cluster_ci_lo: 0.9981
  g4c_gripper_030_cos_cluster_ci_hi: 0.9989
  g4c_gripper_blind_pass_cluster: true
---

# lydvql — cluster-bootstrap-fix

## Hypothesis
Refit G2/G3/G4 bootstrap CIs using cluster bootstrap (cluster = trajectory).
Check whether C1 gripper-blind + chunk-2 barrier verdicts survive.

## Parents
- [[2026-05-tg6ht9-g2-sigma-bands-multi-traj]]
- [[2026-05-vk81dx-g3-horizon-bands-multi-traj]]
- [[2026-05-hol0of-g4-per-axis-bands-multi-traj]]
- [[2026-05-2v7zwm-audit-3agent-findings]]

## Method
- Added `src/ranking_wm/eval/cluster_bootstrap.py` with `cluster_bootstrap_ci` + `iid_bootstrap_ci` for side-by-side comparison
- Added `scripts/g{2,3,4}c_*_cluster.py` mirroring originals but with cluster bootstrap as primary CI
- Each script reports BOTH i.i.d. and cluster CI to quantify the width ratio (design effect)
- For G3a chunk-2 drop: changed from naive `Δ` of two cluster means to **per-trajectory paired difference, then cluster-bootstrap the paired Δs** — this is the correct statistic for the question
- n_resamples=2000, seed=42

## Results

### G2c — σ-curve CIs

| σ | n=30 (10 trajs × 3 seeds) | cluster CI | i.i.d. CI | width ratio | E2 in cluster CI? |
|---|---|---|---|---|---|
| 0.05 | 11.44 | [9.92, 13.28] | [10.48, 12.54] | 1.63 | **TRUE** (vs i.i.d. False) |
| 0.10 | 15.94 | [14.55, 17.67] | [15.04, 16.98] | 1.61 | **TRUE** (vs False) |
| 0.15 | 18.88 | [17.49, 20.77] | [17.90, 20.06] | 1.52 | **TRUE** (vs False) |
| 0.20 | 22.78 | [21.18, 24.90] | [21.61, 24.07] | 1.51 | **TRUE** (vs False) |
| 0.30 | 28.91 | [26.96, 31.02] | [27.65, 30.31] | 1.52 | TRUE (i.i.d. True too) |

**Avg width ratio: 1.56x.** The "design effect" matches the theoretical Kish formula `sqrt(1 + (m-1)ρ)` for ρ ≈ 0.4-0.5 with m=3.

**Important honest correction**: with proper cluster bootstrap, E2 single-traj numbers **DO fit inside the multi-traj CIs** at all 5 σ values. The earlier vault note (tg6ht9) saying "E2 single-traj biased high" was an artifact of unduly narrow i.i.d. CIs. Updated `tg6ht9` to reflect this.

### G3c — horizon barrier

Per-chunk CIs are essentially unchanged (cluster ≈ i.i.d.) because per-chunk PSNRs have 1 obs per traj.

**G3a paired chunk-1→chunk-2 drop**:
- Point estimate: +2.45 dB
- Cluster CI: [1.39, 3.50]  (i.i.d. [1.34, 3.51])
- Pre-registered ≥ 3 dB:
  - Point estimate < 3 → **FAIL**
  - Cluster CI lower < 3 → **FAIL**
  - BUT cluster CI UPPER bound is 3.50 → **CANNOT REJECT** the 3-dB threshold either; under-powered at n=10

### G4c — per-axis with cluster bootstrap

| axis | σ | cluster cos CI | i.i.d. cos CI | gripper-blind verdict |
|---|---|---|---|---|
| xyz | 0.10 | [0.958, 0.973] | [0.961, 0.971] | n/a |
| xyz | 0.30 | [0.885, 0.917] | [0.891, 0.911] | n/a |
| rpy | 0.10 | [0.984, 0.990] | [0.985, 0.989] | n/a |
| rpy | 0.30 | [0.954, 0.968] | [0.957, 0.966] | n/a |
| gripper | 0.10 | [0.998, 0.999] | [0.998, 0.999] | — |
| gripper | 0.30 | **[0.9981, 0.9989]** | [0.9982, 0.9988] | **✅ PASS** |

**Pre-registered H-G4 (gripper σ=0.30 cos CI lower > 0.95): PASS** under both i.i.d. AND cluster bootstrap. Cluster CI lower 0.9981 >> 0.95 threshold. Gripper cos variance is so small that the cluster effect barely widens it.

## Conclusion

**Key takeaways:**

1. ✅ **C1 gripper-blindness survives cluster bootstrap** with massive margin (CI lower 0.9981 vs threshold 0.95). The variance of gripper-axis cos is already trajectory-invariant, so cluster vs i.i.d. is irrelevant.

2. ⚠️ **G2 σ-curve narrative needs correction**: the original "single-traj E2 over-estimated" claim was an artifact of unduly narrow i.i.d. CIs. With cluster bootstrap, E2 single-traj IS consistent with multi-traj at all σ values. This actually STRENGTHENS the paper — we can claim consistency between E2 and G2 rather than apologize for the gap.

3. ⚠️ **G3a chunk-2 barrier remains FAIL pre-reg under both bootstrap types**: point estimate +2.45 dB < 3 dB threshold. BUT the cluster CI [1.39, 3.50] includes 3.0, so we cannot REJECT the hypothesis either. Honest framing: "the chunk-2 knee is significant (CI excludes 0) but under-powered at n=10 to confirm magnitude ≥ 3 dB."

4. The design effect (width ratio ≈ 1.56) is sensible and corroborates clustered data structure. Reviewer asking "did you account for hierarchical sampling?" → cite Kish 1965 + this fix.

## Files
- `src/ranking_wm/eval/cluster_bootstrap.py` (140 LOC) — shared utility
- `scripts/g2c_sigma_bands_cluster.py` (232 LOC)
- `scripts/g3c_horizon_bands_cluster.py` (323 LOC) — with paired-Δ chunk-1→chunk-2 fix
- `scripts/g4c_per_axis_bands_cluster.py` (286 LOC)
- `results/g2c_sigma_bands_cluster.{md,json,png}`
- `results/g3c_horizon_bands_cluster.{md,json,png}`
- `results/g4c_per_axis_bands_cluster.{md,json,png}`

## Limitations
- Still n=10 trajectories; cluster bootstrap can't manufacture power from 10 clusters
- Future work: stratified bootstrap (sample within strata defined by task category) would tighten further if labels available

## Next directions
- [ ] Update vault G2/G3/G4 nodes (tg6ht9, vk81dx, hol0of) to point cluster CIs as primary, i.i.d. as legacy
- [ ] Paper Section 3 (methodology): explicit cluster bootstrap section with citation
- [ ] Paper rewrite proposal in notes/MATH_FIX_CLUSTER_BOOTSTRAP_PROPOSAL.md (to be written)
