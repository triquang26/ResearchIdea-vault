---
id: r19k1o
slug: counterfactual-listwise-k4
type: experiment
status: active
hypothesis: |
  counterfactual K-way listwise ranking: replace pairwise binary task with K=4 candidates per anchor (demo + Gaussian-small + Gaussian-large + structured), Plackett-Luce loss, top-1 accuracy → offline analog of paper Table 3
parents: ["[[2026-05-t17bx1-ranking-wm-ctrlworld]]"]
links: []
github-repo: null
github-branch: exp/r19k1o-counterfactual-listwise-k4
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags: []
metrics: {}
---

# r19k1o — counterfactual-listwise-k4

## Hypothesis
counterfactual K-way listwise ranking: replace pairwise binary task with K=4 candidates per anchor (demo + Gaussian-small + Gaussian-large + structured), Plackett-Luce loss, top-1 accuracy → offline analog of paper Table 3

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Why this experiment (motivation)

After [[2026-05-2mes9a-fair-baselines-leak-fix]] revealed the original
"baseline matches head" was a leakage artifact, we need a task formulation
that is **non-saturated by construction**. The pairwise demo-vs-perturbed
task is geometrically too easy (winner/loser pairs differ only in action
noise → tight clusters → mean-direction trivially separates them).

K-way Plackett-Luce ranking fixes this in three ways:

1. **Top-1 ∈ (1/K, 1)** — by definition non-saturated when K > 2 unless the
   head is perfect, giving a metric that can move with training choices.
2. **Heterogeneous distractors per list** — the structured slot rotates
   across anchors, so the head sees `time_shift_1`, `axis_swap_xy`,
   `gripper_flip`, `offset_xy`, `time_shift_2` all as losers; can't memorize
   one perturbation type.
3. **Paper-faithful framing** — this is the offline analog of Ctrl-World
   Table 3's WM-as-filter pipeline (pick best among K candidate rollouts).
   Replacing "K candidate policies" with "K candidate action perturbations"
   keeps the same head architecture and gives a metric we can actually
   compute without a real robot.

## Method

### List construction
Per anchor trajectory we build K=4 candidate action sequences, each rolled
through the frozen WM with the same `initial_latent + history + instruction`:

| slot | source | rationale |
|---|---|---|
| 0 | demo (recorded actions) | winner; the gold reference |
| 1 | demo + N(0, 0.10) Gaussian | "near-miss" loser |
| 2 | demo + N(0, 0.30) Gaussian | "far-miss" loser, matches σ used in `droid100_train` |
| 3 | structured perturbation (rotates) | OOD-style loser; cycles through `time_shift_1`, `time_shift_2`, `axis_swap_xy`, `gripper_flip`, `offset_xy` across anchors |

Slot 3 rotation matters because the val split has only **1 trajectory** ×
n_lists seeds — without rotation every val list would have an identical
slot-3 feature vector. With rotation, the val set tests 5 different
structured perturbations across 10 lists.

### Loss
Plackett-Luce listwise NLL via `ranking_loss.listwise_pl_loss` (verbatim,
unchanged from `ranking_loss.py:153`). For each list with scores `s ∈ R^K`
in true order (demo first), the loss is:

```
L = (1/K) · Σ_i [ -s_i + logsumexp(s_{i:K}) ]
```

This is the negative log-likelihood that the head's induced ranking matches
the true order. Top-1 accuracy = fraction of lists where `argmax(scores)`
equals the winner index (demo).

### Train / val protocol
- Train: 25 lists from `droid_subset_100/train` (100 trajectories, anchors
  cycle through the first 25), 300 steps Adam@1e-3, batch=8.
- Val:   10 lists from `droid_subset_100/val` (1 trajectory × 10 seeds; the
  per-anchor structured slot rotation ensures 5 structured perturbations are
  each tested 2×).
- Baselines (fair, leak-free): held-out centroid, mean-direction, ridge-LDA
  all fit ONCE on the train lists' slot-0 (winners) vs slots 1..K-1
  (losers); frozen and re-used unchanged at eval.

### Code references
- `src/ranking_wm/ranking/lists.py:55-110` — `ListBuilder.build`.
- `src/ranking_wm/training/listwise_trainer.py:46-95` — `ListwiseTrainer.fit`.
- `src/ranking_wm/eval/listwise_eval.py:38-69`  — `evaluate_head`.
- `src/ranking_wm/eval/listwise_eval.py:103-148` — `evaluate_baselines`.
- `wm_ranking_pipeline.py: mode_list_train`     — driver, persists `train_stats`.
- `wm_ranking_pipeline.py: mode_list_eval`      — driver, side-by-side table.

## Results
<editing this in once training finishes — current status: WM forward passes
in progress, see `results/list_train.log`. Early diagnostic: per-list
||demo − hardest_loser||₂ varies wildly across structured-slot rotation:

| list_idx | structured slot | ‖demo − slot3‖ |
|---|---|---|
| 1 | time_shift_1 |  4.434 |
| 2 | time_shift_2 |  5.690 |
| 3 | axis_swap_xy | 27.107 |
| 4 | gripper_flip |  1.655 |
| 5 | offset_xy    |  4.600 |
| 6 | time_shift_1 |  4.758 |

`axis_swap_xy` is **16× farther** in feature space than `gripper_flip`. This
is consistent with the Phase A finding that the WM features are very
sensitive to spatial-direction swaps but barely react to gripper-channel
sign-flips — a diagnostic we can fold into Phase D's narrative.>

## Plots
<!-- ![[attachments/listwise_loss_curve.png]] -->

## Conclusion
<editing this in once training + eval finish.>

## Hypothesis tests (preregistered)

- **B1**: listwise top-1 ∈ (0.30, 0.95) — non-saturated by construction
  if structured rotation works as intended.
- **B2**: trained listwise head beats `held_out_LDA` top-1 by ≥ 0.05
  absolute — i.e. the MLP adds value beyond closed-form linear probes.
- **B3**: per-slot avg score is monotone (demo > gauss_0.10 > gauss_0.30 >
  structured) — sanity that the head learned the intended ordering.

## Literature anchoring
- Plackett 1975 / Luce 1959 — PL model of full rankings.
- **LiRE (Lee et al. 2024, arXiv:2408.04190)** — moves beyond pairwise to
  ranked lists with ternary labels; reports better reward correlation than
  RankNet. Our K=4 setup is the binary-list version of their idea.
- **HALO (arXiv:2508.01539)** — PL-based offline preference RL for
  navigation. We adapt the same loss but for trajectory-quality scoring on
  WM features.
- **WorldGym (arXiv:2506.00613)** — uses a VLM to rank generated WM futures
  among K candidates; we replace the VLM with a small learned head and
  call the K candidates "perturbed demos" rather than "policy rollouts".

## Next directions
- [ ] Phase C VQ bottleneck on top of these lists (vault: vq-bottleneck-head)
- [ ] Re-run with K=8 if K=4 saturates
- [ ] Attach idea [[2026-05-tmzcnn-contrastive-loss]] — listwise is its
      natural realization; mark as `extends`
- [ ] Compare per-slot avg score with paper's qualitative "WM is
      action-faithful" claim — quantitative analog
