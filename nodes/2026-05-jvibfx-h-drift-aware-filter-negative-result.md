---
id: jvibfx
slug: h-drift-aware-filter-negative-result
type: experiment
status: completed
hypothesis: |
  Phase H — Drift-aware codebook-Bayes filter (proposed METHOD
  contribution). Combine E3 per-chunk PSNR with Phase D codebook-Bayes
  via per-chunk confidence-weighted score:
    score = sum_c softmax(PSNR_c / α) * score_with_bayes(features_c)
  Pre-registered: drift_aware strict_top1 > uniform_pooled strict_top1
  by Δ ≥ +0.05 with 95% paired-bootstrap CI excluding zero on n=10
  val folds.
parents:
- '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
- to: '[[2026-05-tj5nrh-e3-long-horizon-rollout-drift]]'
  relation: extends
- to: '[[2026-05-vk81dx-g3-horizon-bands-multi-traj]]'
  relation: extends
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
- to: '[[2026-05-2v7zwm-audit-3agent-findings]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 93098b3
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- method-attempt
- negative-result
- pre-reg-FAIL
- final-n10
metrics:
  n_val_lists: 10
  K: 4
  uniform_pooled_strict_top1: 0.300
  uniform_pooled_favor_top1: 0.900
  uniform_pooled_margin: 0.208
  uniform_per_chunk_strict_top1: 0.200
  drift_aware_alpha_05_strict_top1: 0.200
  drift_aware_alpha_1_strict_top1: 0.100
  drift_aware_alpha_2_strict_top1: 0.100
  pre_reg_delta_required: 0.05
  observed_delta: -0.200
  ci_lo: -0.600
  ci_hi: 0.200
  pre_registered_passed: false
---

# jvibfx — h-drift-aware-filter-negative-result

## Hypothesis
Per-chunk reliability weighting (softmax of chunk PSNR) should up-weight
high-fidelity early chunks and down-weight post-barrier degraded chunks
→ better strict top-1 than uniform-pooled codebook-Bayes.

## Parents
- [[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Method
- H1: per-chunk feature precompute for 10 val-fold trajs × K=4 candidates
  (`results/per_chunk_features/<traj_id>_list_K4.pt`)
- H2: compute drift-aware score for α ∈ {0.5, 1.0, 2.0} vs two uniform
  baselines (uniform_pooled, uniform_per_chunk)
- Paired bootstrap n=2000 on Δ (drift_aware α=1.0 − uniform_pooled)

## Results

| method | α | strict top-1 | favor top-1 | margin μ ± σ |
|---|---|---|---|---|
| uniform_pooled | — | **0.300** | 0.900 | +0.208 ± 0.541 |
| uniform_per_chunk | — | 0.200 | 0.400 | +0.006 ± 0.265 |
| drift_aware | 0.5 | 0.200 | 0.200 | −0.060 ± 0.296 |
| drift_aware | 1.0 | 0.100 | 0.100 | −0.138 ± 0.396 |
| drift_aware | 2.0 | 0.100 | 0.100 | −0.208 ± 0.536 |

### Pre-registered H1 test (strict top-1)

`drift_aware(α=1.0)` vs `uniform_pooled`:
- Δ strict_top1 = **−0.2000**
- 95% paired-bootstrap CI: **[−0.6000, +0.2000]**
- Pre-registered threshold: Δ ≥ +0.05 AND CI excludes 0
- **Verdict: FAIL** (drift-aware LOSES uniform by 0.2 in expectation; CI does NOT exclude 0)

## Conclusion
**❌ Drift-aware per-chunk reliability weighting does NOT beat uniform-
pooled codebook-Bayes on n=10 multi-traj at K=4.** The proposed METHOD
contribution C3 is a documented NEGATIVE RESULT.

### Why it fails (post-hoc analysis)
- Softmax-on-PSNR concentrates weight on chunk_0 (highest PSNR), but
  chunk_0 is also the chunk WHERE candidates differ LEAST from each
  other (they all start from the same first-chunk action context)
- Effective signal for distinguishing candidates is in chunks 2-5,
  which the softmax suppresses
- Uniform pooling implicitly averages over all chunks, picking up the
  late-chunk discriminative signal

### Why this matters for the paper
- Cannot claim "we built a better filter" → Phase H is honest negative
- The paper narrative pivots: C3 becomes "we EXAMINED whether horizon
  diagnostics inform filter design — they DO NOT in the simple
  reliability-weighting form. This is the first published evidence that
  per-chunk reliability isn't sufficient signal."
- Phase H' (type-aware VQ head retrain, Task #36) is the backup method
  attempt — DIFFERENT axis (loss training, not score aggregation)

## Limitations
- Only K=4 lists, n_val_lists=10 — paired bootstrap CIs are wide
- Tested only α ∈ {0.5, 1.0, 2.0} — finer sweep may not change verdict
  (uniform_per_chunk is the α→∞ limit and ALSO loses to uniform_pooled)
- Did not try a *learned* per-chunk weighting (Phase H'') — could be
  follow-up

## Cross-WM Connection (2026-05-29)

The cosxwm node (Cosmos probe) provides additional context for why per-chunk weighting fails generically:

In Cosmos, the incoherent d_g finding (pairwise cosine range -0.022 to +0.959 across trajectories, val d_g alignment = -0.584 and -0.948) explains why per-chunk confidence weighting also fails cross-WM: when the model discards gripper information in a trajectory-dependent, attention-dispersed way (DiT architecture), there is no consistent chunk-level signal to weight. The same logic applies to Ctrl-World's chunk-2 barrier — the discriminative information is spread across chunks in a non-uniform way that simple PSNR-based weighting cannot capture.

**Implication**: Phase H's failure is not specific to Ctrl-World. The mechanism (softmax-on-PSNR suppresses late-chunk discriminative signal) generalizes across both SVD UNet and DiT architectures that exhibit trajectory-specific or chunk-inhomogeneous feature structures. This strengthens the paper's honest-negative framing.

## Next directions
- [ ] Phase H' — type-aware VQ retrain attempt (Task #36)
- [ ] Paper Section 6: report Phase H FAIL as honest finding; reframe
      narrative
- [ ] If both H and H' fail → drop "method" claim entirely; pivot to
      pure audit+characterization paper (Đường A)
- [ ] Cross-reference: [[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]] for incoherent d_g context
