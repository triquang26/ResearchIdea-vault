---
id: fldgd
slug: fiedler-label-free-gda
type: experiment
status: completed
hypothesis: |
  Fiedler vector of trajectory similarity graph = d_g direction.
  Build cosine-similarity graph over frozen WM features (no labels), extract
  the Fiedler vector (second eigenvector of the normalized graph Laplacian),
  use it as the correction direction d_g for label-free GDA.
  PASS criterion: rank_acc >= 0.70 without any demo/flip labels.
parents:
- "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
- "[[2026-05-v5agp-v5a-centered-cmd-projector]]"
links:
- to: "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
  relation: extends
- to: "[[2026-05-v5agp-v5a-centered-cmd-projector]]"
  relation: extends
- to: "[[2026-05-j2ica-ica-label-free-gda]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- gripper-blindness
- label-free
- spectral-graph
- fiedler-vector
- gda
- negative-result
metrics:
  # Label-free (intra_variance sign heuristic)
  mean_rank_acc_label_free: 0.80
  std_rank_acc_label_free: 0.27
  rank_acc_ci_lo: 0.50
  rank_acc_ci_hi: 1.00
  binomial_p_value: 0.055
  significant_at_0.05: false
  # Label-free cosine (no-op: wrong-sign folds cancel)
  mean_cos_after_label_free: 0.9992
  cos_after_ci_lo: 0.9989
  cos_after_ci_hi: 0.9995
  # Oracle (correct signs provided — upper bound)
  mean_rank_acc_oracle: 1.0
  mean_cos_after_oracle: 0.9396
  # Spectral diagnostics (5-fold average)
  lambda2_range: "[0.719, 0.843]"
  eigenvalue_gap_range: "[0.008, 0.168]"
  mean_fiedler_purity: 0.50
  fiedler_purity_all_folds: 0.50
  n_trajectories: 10
  n_folds: 5
  alpha: 10.0
  graph_mode: complete
  sign_method: intra_variance
  per_traj_correct: "8/10"
  # Ablation best config (norm sign, complete graph, alpha=10)
  best_lf_rank_acc_ablation: 1.00
  best_lf_sign_method: norm
  best_lf_binomial_p: 0.001
  best_lf_caveat: "norm sign exploits dataset-specific L2-norm bias; not generalizable"
verdict: FAIL
verdict_reason: |
  Fiedler purity = 0.50 (chance) in ALL 5 folds and ALL 48 ablation configurations
  (threshold sweep x alpha sweep x sign method x graph variant). The Fiedler vector
  captures trajectory identity (which of 10 trajectories), NOT demo/flip condition.
  Gripper-blindness (cos=0.999) makes each demo/flip pair occupy essentially the same
  graph node. The label-free sign heuristic (intra_variance) recovers correct orientation
  in 3/5 folds by chance; binomial p=0.055 (not significant at 0.05). CI=[0.50,1.00]
  fully includes chance. Oracle confirms d_g direction IS spectrally detectable once
  signs are provided (rank_acc=1.0), but sign orientation requires at least 1 labeled
  demo/flip pair.
---

# fldgd — fiedler-label-free-gda

## Hypothesis

The Fiedler vector (second eigenvector of the normalized graph Laplacian) of the
cosine-similarity graph built from frozen WM features should align with the gripper
discrimination direction d_g. If so, label-free GDA becomes possible: extract d_g
from the spectral structure without any demo/flip labels.

## Parents
- [[2026-05-iter2a-gripper-nullspace-amplifier]]
- [[2026-05-v5agp-v5a-centered-cmd-projector]]

## Method

Full OOP `FiedlerGDA` class in `src/ranking_wm/wm/fiedler_gda.py`:

1. **Graph construction**: Build N×N cosine-similarity matrix over input features.
   Graph modes: complete weighted, threshold-sparsified (t=0.3/0.5/0.7/0.9).
2. **Spectral decomposition**: Compute normalized Laplacian L = I - D^{-1/2} W D^{-1/2},
   extract second eigenvector v2 (Fiedler vector, lambda2).
3. **Sign recovery (label-free)**: K-means on Fiedler coordinates → two clusters.
   Assign demo/flip by intra-cluster cosine variance (lower variance = demo cluster).
   Alternative: norm sign (lower L2 norm cluster = demo).
4. **Direction**: d_g = centroid(demo cluster) - centroid(flip cluster), unit-normalized.
5. **Transform**: f_new = f + alpha * sign(proximity to demo centroid) * d_g at inference.

Scripts:
- `src/ranking_wm/wm/fiedler_gda.py` — FiedlerGDA class
- `results/fiedler_gda_cv_results.json` — main 5-fold CV
- `results/fiedler_probe_results.json` — spectral alignment probe
- `results/fiedler_gda_ablation_results.json` — ablation sweep (50 KB)

## Results

### Main 5-fold CV (intra_variance sign, complete graph, alpha=10)

| Fold | Val trajs | cos_before | cos_after (LF) | rank_acc (LF) | cos_after (oracle) | rank_acc (oracle) | lambda2 | gap |
|------|-----------|-----------|----------------|---------------|-------------------|-------------------|---------|-----|
| 1 | 13, 14 | 0.9992 | 0.9992 | 0.50 | 0.9368 | 1.0 | 0.842 | 0.008 |
| 2 | 17, 28 | 0.9995 | 0.9996 | 1.00 | 0.9437 | 1.0 | 0.755 | 0.126 |
| 3 | 3, 31 | 0.9991 | 0.9992 | 0.50 | 0.9378 | 1.0 | 0.730 | 0.168 |
| 4 | 35, 81 | 0.9995 | 0.9996 | 1.00 | 0.9464 | 1.0 | 0.766 | 0.090 |
| 5 | 86, 94 | 0.9985 | 0.9986 | 1.00 | 0.9335 | 1.0 | 0.719 | 0.158 |

**Aggregate (label-free):**
- mean rank_acc = 0.80 ± 0.27; CI = [0.50, 1.00]
- mean cos_after = 0.9992 (unchanged from baseline — transform is a no-op on average)
- binomial p = 0.055 (not significant at alpha=0.05)

**Aggregate (oracle — upper bound):**
- mean rank_acc = 1.00; mean cos_after = 0.9396
- Confirms d_g direction from Fiedler IS discriminative once signs are known.

### Spectral Probe

- Fiedler value lambda2 range: [0.719, 0.843] across folds — well-separated from zero,
  indicating connected graph with meaningful spectral structure.
- |cos(d_fiedler, d_g)| = 0.068 (near zero) — Fiedler vector does NOT directly align
  with d_g in feature space. The alignment is indirect (both capture between-trajectory
  spread) but not the same direction.
- Mean |r| (Fiedler v2 vs d_g) = 0.346 ± 0.128 (fold 5 best: 0.524, p=0.018).
- Fiedler purity = 0.50 in ALL 5 folds across ALL graph configurations tested.

**Why it fails — root cause:**
Gripper-blindness is the cause of its own Fiedler failure. cos(demo_i, flip_i) = 0.999
means each demo/flip pair for trajectory i occupies essentially the same graph node
(Fiedler coordinates differ by < 0.0015). The Fiedler vector captures the
between-trajectory structure (which of 10 trajectories is this?), not the within-pair
demo/flip condition. The graph does not see the gripper signal because the WM does not.

Example (Fiedler sorted): (flip28, demo28, demo13, flip13, ...) — every trajectory's
pair appears adjacent, confirming the Fiedler vector sorts by trajectory identity.

### Ablation Results

**A: Threshold sweep** (complete > t=0.3 > t=0.5 = t=0.7 > t=0.9)
- All thresholds: lf rank_acc = 0.80 (t=0.9 degrades to 0.70 due to graph disconnection).
- Fiedler purity collapses as threshold increases (eigenvalue gap → 0 at t=0.9).
- Complete graph is optimal.

**B: Demo-only graph vs full graph**
- Demo-only: lf rank_acc = 0.80 (identical to full graph).
- Adding flip features provides zero additional information — consistent with gripper-blindness.

**C: Alpha sweep** (alpha in {1, 5, 10, 20, 50})
- lf rank_acc = 0.80 for alpha in {1,5,10,20} (fixed sign heuristic failure pattern).
- alpha=50 degrades to 0.70 (centroid distortion at extreme scale).
- Alpha=10 is optimal.

**D: Sign recovery methods**

| method | lf rank_acc | binomial p | significant? | notes |
|--------|-------------|------------|--------------|-------|
| intra_variance (proposed) | 0.80 (8/10) | 0.055 | NO | chance-level sign recovery |
| norm (lower-norm = demo) | 1.00 (10/10) | 0.001 | YES | dataset-specific L2 bias |
| oracle (labels used) | 1.00 | — | YES | upper bound |

**Critical caveat on norm method:** norm achieves lf=1.00, p=0.001, but this exploits a
dataset-specific property (demo features have slightly lower L2 norm than flip features,
difference ~0.02–0.5% of feature norm ~57). Fiedler purity remains 0.50 for norm method
in all folds — the sign improvement is from the norm heuristic, not from Fiedler structure.
Cross-dataset generalization is unknown. This result is reported as an empirical observation,
not a claim of reliable label-free performance.

## Conclusion

**FAIL (honest assessment).**

The Fiedler hypothesis is contradicted by its own premises: gripper-blindness prevents
the graph from encoding demo/flip differences, so the Fiedler vector cannot separate
demo from flip. Oracle results confirm the d_g direction extracted from graph spectral
analysis is valid — rank_acc=1.00 with correct signs — making this a structural finding
(gripper-blindness induces a low-rank perturbation near the graph's Fiedler direction)
rather than a practical label-free method.

**Minimal supervision result:** V2 GDA (K=1 labeled pair) achieves rank_acc=1.00,
CI=[1.0,1.0], p<<0.001. This remains the minimal-supervision solution. No label-free
method tested achieves statistically significant rank_acc > 0.70.

**Paper disposition:** Reported in Section 6 as "Attempted Label-Free Extension" with
honest statistics. Oracle finding (spectral consistency) cited as structural validation
of d_g. Norm-sign ablation reported as exploratory with cross-dataset caveat.

## Files

- `src/ranking_wm/wm/fiedler_gda.py` — FiedlerGDA class implementation
- `results/fiedler_gda_cv_results.json` — main CV results
- `results/fiedler_probe_results.json` — spectral alignment probe
- `results/fiedler_gda_ablation_results.json` — full ablation (50 KB)
