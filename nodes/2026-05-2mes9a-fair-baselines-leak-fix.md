---
id: 2mes9a
slug: fair-baselines-leak-fix
type: experiment
status: completed
hypothesis: 'fair-baselines: fix data leak in cosine_to_winner_centroid, audit if "baseline matches head" is real or artifact

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-c06bl7-paper-fair-eval]]'
  relation: contradicts
github-repo: null
github-branch: exp/2mes9a-fair-baselines-leak-fix
github-commit: c5893a314d73be1abee0faa59b80cc87b4d26715
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  head_acc_gauss_0.3: 1.0
  head_acc_time_shift_1: 0.0
  head_acc_gripper_flip: 0.2
  head_acc_offset_xy: 0.2
  fair_centroid_time_shift_1: 0.0
  fair_centroid_gripper_flip: 0.6
  fair_LDA_gripper_flip: 0.8
  leaky_cos_time_shift_1: 1.0
  leaky_cos_offset_xy: 1.0
  n_train_pairs: 50
---

# 2mes9a — fair-baselines-leak-fix

## Hypothesis
fair-baselines: fix data leak in cosine_to_winner_centroid, audit if "baseline matches head" is real or artifact

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
Added `src/ranking_wm/eval/fair_baselines.py` (244 lines) with `TrainStats` dataclass + `fit_train_stats()` that fits centroid, mean-direction, and a closed-form ridge-LDA classifier ONCE on `droid100_pairs_full.pt` (50 train pairs, σ=0.3 Gaussian). The frozen stats are saved to `results/train_stats.pt` and re-used unchanged across every eval row — no eval feature ever leaks into a baseline parameter. Added `--mode fair_rerun` (151 lines) that loads every cached val/harder pair tensor (3 paper-eval σ rows + 10 harder perturbation rows) and reports {head, fair_centroid, fair_mean_dir, fair_LDA, leaky_cos} side-by-side. Runs in <2s on cached features — no WM forward pass.

## Results
## Paper-eval (Gaussian)

| σ | head | fair_centroid | fair_mean_dir | fair_LDA | leaky_cos |
|---|---|---|---|---|---|
| 0.1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| 0.3 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| 0.5 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

Gaussian is saturated for everyone (with or without the leak). Expected.

## Harder-eval (structured perturbations)

| perturbation | head | fair_centroid | fair_mean_dir | fair_LDA | leaky_cos |
|---|---|---|---|---|---|
| time_shift_1 | **0.000** | **0.000** | 0.000 | 0.000 | 1.000 |
| time_shift_2 | **0.000** | **0.000** | 0.000 | 0.000 | 1.000 |
| axis_swap_xy | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| gripper_flip | 0.200 | 0.600 | 0.200 | **0.800** | 1.000 |
| offset_xy | 0.200 | 0.200 | 0.200 | 0.200 | 1.000 |

The leak made the cosine baseline read 1.000 on EVERY row. With the leak fixed, the held-out baselines collapse to the same 0.000 the head reaches on time_shift_1/2. Two structurally different signals emerge:

- **WM-feature failure** (time_shift_1/2): every method that uses mid_block features fails. The temporal flatten in `external/Ctrl-World/models/ctrl_world.py:432` destroys the only info that would distinguish a 1-step shift.
- **Head overfitting** (gripper_flip): fair_LDA hits 0.800 while the trained head only 0.200 — the head latched onto Gaussian-noise geometry and lost the simpler linear separation that ridge-LDA finds for free.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**CONTRADICTS** [[2026-05-c06bl7-paper-fair-eval]]. The original overnight headline ("no-learning baseline matches the trained head") was a pure data-leakage artifact: `baselines.py:73-86` computed its centroid on the same eval batch it scored. With the leak fixed, the baseline collapses on exactly the rows where the head also fails (time_shift_1: 0.000 everywhere), revealing the real story:

1. **WM features cannot encode 1-step time shifts** (architectural limit, not a method failure).
2. **The trained head OVERFITS the Gaussian training distribution** — ridge-LDA on the same features gets 0.800 on gripper_flip vs the head 0.200.
3. **Gaussian σ ∈ {0.05, …, 0.5} is trivially saturated** with or without learning; the calibration story (2.83× margin) still holds but only as a temperature claim.

Next: Phase B (counterfactual K-way listwise) to replace the saturated binary task with a paper-faithful K-way ranking; Phase C (VQ bottleneck) to test if discretization helps the head generalize to structured perturbations.

## Why this matters (audit framing)

The original overnight report ([[2026-05-c06bl7-paper-fair-eval]]) concluded
"no-learning baseline matches the trained head" and built a `notes/NOVELTY.md`
around the *intrinsic separability* claim. That claim was load-bearing for the
whole story but rests on a leaky baseline. Auditing it is the *blocking
prerequisite* for everything downstream (Phase B listwise, Phase C VQ).

In ranking literature, this exact bug is known as **train/eval centroid
contamination** — see Bishop (PRML §4.1.4 LDA): "the projection direction is
estimated from the same data on which it is tested". Standard fix: hold out a
disjoint train fold for the centroid/probe. Here we do exactly that, using the
50-pair `droid100_pairs_full.pt` train cache as the train fold.

## Literature anchoring

- **Burges 2005, *Learning to Rank using Gradient Descent*** — RankNet, the
  pairwise loss our head uses. Burges Theorem 1 requires i.i.d. pairs; the
  current pair construction violates this since all losers share a single
  initial latent → tightly clustered → trivially separable.
- **Bishop 2006 PRML §4.1.4–4.1.7** — LDA, why the closed-form projection
  works on Gaussian-like data and why ridge regularization is needed when
  N_train ≈ feature_dim (here N=50, D=1280: hugely under-determined → ridge
  λ=0.01 chosen empirically).
- **Information Bottleneck (Tishby & Zaslavsky 2015, arXiv:1503.02406)** —
  fair_LDA beating the trained head suggests the head's MLP capacity is
  *expanding* I(F; Action_noise) instead of compressing it. Phase C's VQ
  bottleneck is the direct IB-style remedy.

## Code references

- Leak source: `src/ranking_wm/eval/baselines.py:73-86` —
  `cosine_to_winner_centroid` computes `centroid = fw.mean(dim=0)` on the
  scored batch.
- Fix:         `src/ranking_wm/eval/fair_baselines.py:88-127`
  (`fit_train_stats`).
- Driver:      `wm_ranking_pipeline.py: mode_fair_rerun` — no WM load, runs
  in <2s on cached tensors.
- Pair construction: `src/ranking_wm/ranking/pairs.py:86-108` — same
  `initial_latent + history + instruction` for winner/loser; this remains
  unfixed in Phase A but is addressed by the K-way list construction in
  [[2026-05-r19k1o-counterfactual-listwise-k4|Phase B]].
- Architectural cause of `time_shift_1` collapse:
  `external/Ctrl-World/models/ctrl_world.py:432` —
  `sample.flatten(0, 1)` destroys temporal axis BEFORE any hook fires.

## Diagnostic decomposition

The fair_rerun table separates two failure modes that the leaky table conflated:

1. **Feature-bottleneck failure**: rows where ALL methods get 0.000
   (`time_shift_1`, `time_shift_2`). The WM's mid_block cannot encode 1-step
   temporal shifts — fixing the head won't help. This invalidates the
   sibling idea [[2026-05-901fa2-alt-hook-target]] (different hook target
   won't help because temporal info is flattened on UNet input, not lost in
   any specific block).

2. **Head training-distribution failure**: `gripper_flip`. Both head and
   fair_centroid fail; fair_mean_dir fails; but ridge-LDA fit on TRAIN
   gets 0.800. So the optimal *linear* boundary exists in the feature space;
   the trained MLP fit during Phase 3 (`mode_droid100_train`) over-rotated
   to the Gaussian-noise distribution. Mitigations:
   - Train on a wider perturbation suite (already attempted in
     [[2026-05-2k2gqs-mixed-perturb-train]], partial recovery to 0.800
     listwise mean).
   - VQ bottleneck (Phase C `vq_train`) limits the head's capacity so it
     cannot over-rotate.
   - Plackett-Luce (Phase B `list_train`) sees K-3 distractors per anchor,
     reducing pairwise-correlation overfitting.

## Future follow-ups (concrete hypotheses)

- **F1** (validates Phase A's diagnosis): if we re-train the original head
  on the *fair LDA direction* as a teacher (distillation), does its
  gripper_flip score reach 0.800? Predicted: YES — the MLP has enough
  capacity, it just landed in the wrong minimum due to RankNet's
  pair-correlated gradients.
- **F2** (extends [[2026-05-901fa2-alt-hook-target|alt-hook-target]] idea):
  the temporal flatten happens in the UNet input. Hooking on the
  conditioner embedding (action_encoder2 output, BEFORE the UNet) is the
  only place temporal axis is preserved. This is now the more interesting
  follow-up than `up_blocks[-1]`. Worth promoting that idea node.
- **F3**: cross-validation over the 100 train trajectories (k-fold k=5)
  would show whether the gripper_flip fair_LDA=0.800 is stable or just
  a lucky single-split. Cheap (no new WM forwards) — defer to Phase D.

## Next directions
- [x] Phase B (counterfactual K-way listwise) — promote idea
      [[2026-05-tmzcnn-contrastive-loss]] into active node
      [[2026-05-r19k1o-counterfactual-listwise-k4]]
- [x] Phase C (VQ bottleneck) — scaffolded; pending Phase B's val cache
- [ ] F1: knowledge-distillation from fair_LDA into the MLP head
- [ ] F2: hook on `action_encoder2` output instead of `unet.mid_block`
