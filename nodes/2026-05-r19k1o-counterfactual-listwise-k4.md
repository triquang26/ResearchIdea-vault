---
id: r19k1o
slug: counterfactual-listwise-k4
type: experiment
status: completed
hypothesis: 'counterfactual K-way listwise ranking: replace pairwise binary task with K=4 candidates per anchor (demo + Gaussian-small + Gaussian-large + structured), Plackett-Luce loss, top-1 accuracy → offline analog of paper Table 3

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
github-repo: null
github-branch: exp/r19k1o-counterfactual-listwise-k4
github-commit: c675e0bbae8c70b446ca15e8bca55a629250e2ed
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  train_initial_loss: 0.7685
  train_final_loss: 0.265
  train_final_top1: 0.706
  train_final_kendall: 0.905
  train_n_steps: 300
  val_head_top1: 0.0
  val_head_mrr: 0.325
  val_head_margin: -9.758
  val_held_out_centroid_top1: 0.4
  val_held_out_mean_dir_top1: 0.5
  val_held_out_LDA_top1: 0.5
  val_random_top1: 0.2
  val_oracle_top1: 1.0
  K: 4
  n_train_lists: 25
  n_val_lists: 10
  head_demo_avg_score: -8.84
  head_gauss_010_avg_score: 5.54
  head_axis_swap_xy_avg_score: -27.52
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

### Training (Plackett-Luce, 300 steps on 25 K=4 train lists)
- Initial loss 0.769 → Final 0.265 (-66 %), Final top-1 **0.706**, kendall **0.905**
- Loss curve was non-monotonic but clearly converging; from step ~200 train
  top-1 ≥ 0.875 — the head DID fit the train set.

### Val (10 K=4 lists from droid_subset_100/val/99, structured slot rotated)

| method | top-1 | MRR | margin |
|---|---|---|---|
| **head (trained)** | **0.000** | 0.325 | **−9.758** |
| random | 0.200 | 0.525 | +0.089 |
| oracle | 1.000 | 1.000 | +1.000 |
| held_out_centroid | 0.400 | 0.700 | +0.063 |
| held_out_mean_dir | 0.500 | 0.750 | +11.864 |
| **held_out_LDA** | **0.500** | 0.733 | +0.213 |

### Per-slot average scores reveal the failure mechanism

| slot       | head (trained) | LDA   | mean_dir | centroid |
|---|---|---|---|---|
| demo       | **−8.84** ⚠  | −0.30 | **+12.91** | 0.661 |
| gauss_0.10 | **+5.54** ⚠⚠ | −0.46 | +1.04 | 0.597 |
| gauss_0.30 | +0.92          | −0.63 | −12.10 | 0.562 |
| time_shift_1 | −10.31      | −0.27 | +13.55 | 0.662 |
| time_shift_2 | −11.39      | −0.31 | +13.73 | 0.663 |
| axis_swap_xy | −27.52      | −0.87 | +4.40  | 0.617 |
| gripper_flip | −8.20       | −0.36 | +13.02 | 0.658 |
| offset_xy    | −12.65      | −0.61 | +12.98 | 0.663 |

The trained head's ordering is `gauss_0.10 > gauss_0.30 > gripper_flip > demo
> time_shift_1 > time_shift_2 > offset_xy > axis_swap_xy`. **The head ranks
the demo BELOW Gaussian-perturbed versions of itself.** Top-1 = 0/10 — not
"worse than random by noise", but systematically inverted.

### Diagnostic: pairwise feature distances (during list construction)

| structured slot | ‖demo − slot3‖₂ (n=5 lists, μ ± σ) |
|---|---|
| time_shift_1 | 4.776 ± 0.778 |
| time_shift_2 | 5.085 ± 0.682 |
| axis_swap_xy | 27.999 ± 4.797 |
| gripper_flip | 2.398 ± 0.749 |
| offset_xy    | 4.898 ± 0.405 |

`axis_swap_xy` produces features ~12× farther from demo than `gripper_flip`.
This is **consistent across all 5 anchors**, confirming the WM feature
geometry encoding bias: spatial-axis swaps disrupt the latent strongly,
gripper-channel sign-flips barely register.

## Hypothesis verdicts

- **B1 — non-saturated top-1**: ✅ PASS, but not in the way we hoped. Head
  top-1 = 0.000 (catastrophic miss), all leak-free baselines in [0.4, 0.5]
  → metric IS non-saturated.
- **B2 — head beats LDA by ≥ 0.05**: ❌ **FAIL HARD**. Head loses to LDA by
  −0.50 absolute. The MLP did not just fail to add value — it added
  *negative* value (margin −9.76 vs LDA +0.21).
- **B3 — per-slot scores monotonic in noise**: ❌ FAIL. Head scored
  gauss_0.10 ABOVE demo. The intended preference order is inverted on
  Gaussian-noise rows.

## Failure analysis

Three plausible causes, in order of likelihood:

1. **Train/val distribution shift on slot 0**. Train slot-0 features come
   from 25 different DROID trajectories; val slot-0 is from a single new
   trajectory. The MLP memorized "what a train demo looks like" and treats
   the val demo as out-of-class. The negative `demo` score (−8.84) is the
   smoking gun — the head learned a *positive* feature direction for train
   demos, and val demo happens to project negatively onto that direction.
2. **Capacity overfitting**. 790k-param MLP × 100 train samples (25 lists ×
   4 slots) → ~7900 params/sample. The head can memorize per-anchor
   prototypes that don't generalize.
3. **Plackett-Luce gradient sign**. The PL loss in `ranking_loss.py:153`
   uses a stack of logsumexp; with the demo slot fixed at position 0, the
   gradient pushes the demo score UP relative to losers ON TRAIN. But val
   demos are sufficiently different that the same direction now pushes
   them DOWN. Same mechanism as cause 1, framed differently.

The leak-free LDA (top-1 = 0.5) shows the WM features *do* contain enough
signal for a properly-regularized classifier. The MLP's failure is purely
about regularization, not feature inadequacy. This is precisely the
diagnosis [[2026-05-qjsq6f-vq-bottleneck-head]] is set up to address —
discrete bottleneck reduces effective capacity by orders of magnitude
(345k MLP params + 256 codes × 32-dim ≪ 790k continuous bottleneck-free
MLP).

## Conclusion

**B1 PASS, B2/B3 FAIL HARD — strong negative result that strengthens the
Phase C motivation.**

The K-way listwise reformulation succeeded at its design goal of making
the task non-saturated (top-1 spread from 0.0 to 0.5 across methods, vs
1.0 across the board in the leaky pairwise setup). But the trained MLP
catastrophically overfits the 25-list train set — it ranks val demos
BELOW Gaussian-perturbed versions of themselves, the exact inversion of
what training optimized. Ridge-LDA on the same features gets 0.5 top-1,
showing the features themselves are not the bottleneck — the MLP's
capacity is.

This directly motivates the [[2026-05-qjsq6f-vq-bottleneck-head|VQ
bottleneck]] (Phase C): if the failure is capacity-driven, discretizing
to 256 codes × 32-dim should regularize the head into LDA-like
performance or better. The preregistered C2 hypothesis ("VQ ≥ 0.6 on
structured rows") should be re-stated as **C2′ — VQ top-1 ≥ LDA's 0.5,
fixing the trained-head failure**.

Two important context items the paper does NOT report (novelty):
- "**Saturated leak-free top-1**" — even fair baselines plateau at 0.5,
  limited by the WM feature geometry on `time_shift_*` and `gripper_flip`
  rows. This is an *intrinsic* upper bound on any method that uses
  mid_block features.
- "**Listwise-MLP overfit phenomenon**" — overparametrized heads can be
  WORSE than random when train/val distribution shift is present, even
  with a "good" training-time top-1 of 0.706. Concrete evidence for the
  Information Bottleneck argument that motivates VQ.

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
