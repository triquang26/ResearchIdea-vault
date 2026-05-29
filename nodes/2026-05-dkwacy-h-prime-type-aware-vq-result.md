---
id: dkwacy
slug: h-prime-type-aware-vq-result
type: experiment
status: completed
hypothesis: |
  Phase H' — backup method attempt after Phase H FAILED pre-reg (jvibfx).
  Retrain VQ scorer head with auxiliary perturbation-class CE loss.
  Joint loss: L_rank + 0.25*L_commit + 0.1*L_type_ce - 0.01*H_code_usage.
  Pre-registered: G7 cross-traj probe ≥ 0.6 AND G5 strict top-1 ≥ 0.4.
  NOT a WM retrain — only retrains OUR VQ scorer head.
parents:
- '[[2026-05-jvibfx-h-drift-aware-filter-negative-result]]'
- '[[2026-05-2v7zwm-audit-3agent-findings]]'
- '[[2026-05-r9wmr4-g7-probe-multi-traj]]'
links:
- to: '[[2026-05-jvibfx-h-drift-aware-filter-negative-result]]'
  relation: extends
- to: '[[2026-05-r9wmr4-g7-probe-multi-traj]]'
  relation: extends
- to: '[[2026-05-zpm1yz-e11-code-to-pert-linear-probe]]'
  relation: extends
- to: '[[2026-05-675dcb-e10-perturbation-confusion-disentangled-vocab]]'
  relation: extends
- to: '[[2026-05-7733mx-f-multi-traj-precompute]]'
  relation: extends
- to: '[[2026-05-cosxwm-cosmos-cross-wm-gripper-probe]]'
  relation: contradicts
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 5968763
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- method-attempt
- backup-after-h-fail
- mixed-result
- pre-reg-FAIL
- final-n10
metrics:
  steps: 2000
  wall_time_seconds: 42
  final_rank_top1: 0.917
  final_type_acc: 0.830
  final_loss: 0.1418
  final_perplexity: 255.0
  active_codes: 256
  g7_stratified_acc: 0.7258
  g7_stratified_macro_f1: 0.6862
  g7_cross_traj_acc: 0.5032
  g7_cross_traj_macro_f1: 0.4739
  g5_strict_top1: 0.000
  g5_favor_top1: 0.000
  g5_margin: -11.74
  baseline_g7_stratified: 0.2387
  baseline_g7_cross_traj: 0.1355
  baseline_g5_strict: 0.000
  delta_g7_stratified: 0.4871
  delta_g7_cross_traj: 0.3677
  delta_g5_strict: 0.000
  pre_reg_g7_cross_traj_threshold: 0.60
  pre_reg_g5_strict_threshold: 0.40
  pre_registered_passed: false
---

# dkwacy — h-prime-type-aware-vq-result

## Hypothesis
Type-aware retrain of VQ scorer head (NOT the WM) should improve the
codebook→type mapping; downstream, this should improve cross-traj
probe accuracy (G7 0.136 → ≥ 0.6) AND filter strict top-1 (≥ 0.4).

## Parents
- [[2026-05-jvibfx-h-drift-aware-filter-negative-result]]
- [[2026-05-2v7zwm-audit-3agent-findings]]
- [[2026-05-r9wmr4-g7-probe-multi-traj]]

## Method
- Implementation: `src/ranking_wm/training/type_aware_vq_trainer.py` (421 LOC)
- Pipeline mode: `python wm_ranking_pipeline.py --mode type_aware_vq_train --steps 2000`
- Eval script: `scripts/h_prime_eval.py` (351 LOC)
- Joint loss components:
  - `L_rank` — listwise PL on cached `listwise_train_K4.pt` (25 winner samples vs 75 losers)
  - `0.25 * L_commit` — VQ commitment loss
  - `0.10 * L_type_ce` — cross-entropy on auxiliary classifier head over `z_e` (32-dim pre-VQ)
  - `-0.01 * H_code_usage` — entropy bonus for codebook diversity
- Defaults: lr=1e-4, steps=2000, batch_size=64+8, seed=42
- Training data: Phase F cached features on 10 trajs × 11 perturb types (N=310)

## Results

### Training trajectory
- 42.3s wall time on A100 (features pre-cached, no WM forwards)
- Initial loss 0.99 → final 0.14 (clean convergence)
- Final stats: rank_top1=0.917, type_acc=0.830, perplexity=255, active codes 256/256

### Downstream eval

| metric | baseline VQSuccessHead | Phase H' type-aware | Δ | pre-reg |
|---|---|---|---|---|
| G7 stratified 5-fold acc | 0.239 | **0.726** | +0.487 | — |
| G7 leave-one-traj acc | 0.136 | **0.503** | +0.368 | ≥ 0.6 → **FAIL** by 0.10 |
| G5 strict top-1 | 0.000 | 0.000 | 0 | ≥ 0.4 → **FAIL** |
| G5 favor top-1 | 0.000 | 0.000 | 0 | — |
| G5 MRR | 0.325 | 0.283 | −0.042 | — |
| G5 margin (winner − loser) | −4.04 | −11.74 | −7.70 | — |

### Per-slot average score (on traj 99 val list)
| slot | score |
|---|---|
| gauss_0.10 (loser) | **+4.69** ← highest |
| demo (winner) | −13.67 |
| gauss_0.30 (loser) | −1.93 |
| axis_swap_xy (loser) | −31.44 |
| time_shift_1/2, gripper_flip, offset_xy (losers) | −13.67 (tied) |

**Diagnostic**: H' head ranks `gauss_0.10` ABOVE `demo` on the val
trajectory. The PL listwise loss learned to rank demos > losers on the
TRAINING trajectories but does NOT generalize to held-out trajectory 99.

## Conclusion

**❌ Phase H' FAILS pre-registered thresholds**, but the result is more
nuanced than Phase H:

### What H' DOES achieve (strong signal)
- **G7 stratified probe acc: 0.726** (3.04× baseline 0.239) — type-aware
  loss DID force within-class code reuse as designed
- **G7 cross-traj probe acc: 0.503** (3.71× baseline 0.136) — codebook
  generalization improved BIG but not enough
- Type classifier final acc 0.83 on train — the auxiliary objective
  trained cleanly

### What H' FAILS to fix
- **Cross-traj generalization gap remains large** (0.503 < 0.60 pre-reg).
  Even with type-aware regularization, the codebook learned within-trajectory
  features that don't transfer to a held-out traj (99).
- **Filter strict top-1 = 0.000** on the val K=4 list. The head's PL
  ranking objective learned to favor gauss_0.10 > demo on traj 99 — the
  exact OPPOSITE of what's needed for filtering.

### What this tells us about the WMAudit thesis

This is a **falsification of "type-aware regularization fixes cross-traj
filtering"**. The G7 cross-traj acc + the per-slot scores together show
that the codebook can be REGULARIZED to learn types within a trajectory,
but does NOT learn TRANSFERABLE types — the perturbation-class signal
the head picks up is trajectory-specific (e.g., gauss-noise effect on
THIS scene's geometry).

**This deepens the paper's contribution**: the "emergent disentangled
vocabulary" from E10/G6 is real (Jaccard 0.07 multi-traj) but is
WITHIN-TRAJECTORY structure. Adding explicit type supervision (H')
makes the within-traj signal much stronger but does NOT bridge to
cross-traj. **Conclusion: VLA filters that work cross-trajectory
need ANOTHER mechanism beyond per-trajectory feature space probes.**

## Implication for paper structure

- C3 (method contribution) cannot be made via Phase H or Phase H'
- Pivot final paper structure to: **"Phase H/H' both falsified —
  per-chunk reliability AND per-type regularization do NOT suffice for
  cross-traj filtering. The audit protocol (C2) and gripper-blind
  finding (C1) are the contributions; the method question is OPEN
  for follow-up."**
- This is a HONEST, REVIEWER-ROBUST framing.

## Limitations
- Only one hyperparameter setting tried (lr=1e-4, type-ce weight 0.1)
- A larger type-ce weight or longer training MAY recover cross-traj
  signal — but the per-slot scores suggest the head is overfitting to
  training trajectory features, not learning type-invariant codes
- 10 training trajectories is borderline — more trajs may help

## Next directions
- [ ] Update vault Task #36 → completed (mixed result documented)
- [ ] Update paper Section 6: report Phase H + H' both fail; lean into
      audit-only narrative
- [ ] Optional: try Phase H'' (learned per-chunk MLP weighting on train fold,
      Task #36 stretch — but evidence suggests it won't help either)
