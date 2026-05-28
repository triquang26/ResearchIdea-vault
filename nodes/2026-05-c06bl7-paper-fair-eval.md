---
id: c06bl7
slug: paper-fair-eval
type: experiment
status: completed
hypothesis: 'Held-out droid_subset_100 trajectories scored by the trained head; report rank accuracy, AUC, mean score gap. Compare directly with Ctrl-World paper Table 3 numbers under matching config (3 cams, num_history=6, num_frames=5).

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-bmb860-droid100-joint-train]]'
  relation: extends
- to: '[[2026-05-2mes9a-fair-baselines-leak-fix]]'
  relation: contradicts
github-repo: null
github-branch: exp/c06bl7-paper-fair-eval
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- stale
- leaked-baseline
- superseded-by-2mes9a
metrics:
  primary_noise: 0.3
  primary_rank_acc: 1.0
  primary_roc_auc: 1.0
  primary_mean_score_gap: 82.02
  sweep_acc_sigma01: 1.0
  sweep_acc_sigma03: 1.0
  sweep_acc_sigma05: 1.0
  sweep_gap_sigma01: 26.9
  sweep_gap_sigma05: 95.4
  baseline_random_acc: 0.4
  baseline_winmean_acc: 1.0
  baseline_cosine_acc: 1.0
  baseline_winmean_gap: 29.0
  gap_ratio_head_vs_winmean: 2.83
  head_param_count: 790017
  n_pairs: 20
  verdict: PASS, saturated
superseded-by: '[[2026-05-2mes9a-fair-baselines-leak-fix]]'
validity: superseded
---

# c06bl7 — paper-fair-eval

> ⚠ **RETRACTION NOTICE (added 2026-05-28).**
>
> The headline result of this node — "no-learning baseline matches the trained
> head (rank_acc=1.0)" — is **superseded** by
> [[2026-05-2mes9a-fair-baselines-leak-fix]]. The cosine baseline used here
> (`src/ranking_wm/eval/baselines.py:73-86`) computed its centroid from
> `fw.mean(dim=0)` on **the same eval batch it scored** — a data leakage bug.
> With the leak fixed, the baseline collapses to 0.000 on the structured
> perturbation rows where it previously read 1.000.
>
> **What is still valid**:
> - The TRAINED HEAD's numbers (rank_acc, ROC-AUC, score-gap) — those don't
>   use the leaky baseline path.
> - The training-time observations (`droid100_head.pt`, losses, gap=82) — unaffected.
> - The calibration sweep (σ ∈ {0.1, 0.3, 0.5}) — the head's behavior under
>   different perturbation scales is genuine.
>
> **What is INVALID and must not be cited**:
> - "Trained head matches no-learning baseline" — false. The fair baseline
>   was leaky.
> - "WM features are trivially separable for free" — partially false. They are
>   for Gaussian noise (saturated for everyone) but *not* for structured
>   perturbations (see `time_shift_1` / `time_shift_2` rows in 2mes9a).
> - "No need for a learned head" — false. See 2mes9a for the corrected diagnosis
>   that the head has an overfitting failure mode (`gripper_flip`) that
>   ridge-LDA on the same features avoids.
>
> The code that produced this report is preserved at git commit `664f288`
> (`exp/c06bl7-paper-fair-eval`) for reproducibility of the original (buggy)
> behavior. The corrected analysis lives on commit `c5893a3` of branch
> `exp/2mes9a-fair-baselines-leak-fix`, which adds
> `src/ranking_wm/eval/fair_baselines.py` without modifying the original
> `baselines.py` — additive, non-destructive.
>
> Read the original report below for historical context; trust
> [[2026-05-2mes9a-fair-baselines-leak-fix]] for the current numbers.

---

## Hypothesis
Held-out droid_subset_100 trajectories scored by the trained head; report rank accuracy, AUC, mean score gap. Compare directly with Ctrl-World paper Table 3 numbers under matching config (3 cams, num_history=6, num_frames=5).

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
- `python wm_ranking_pipeline.py --mode paper_eval --n_pairs 20`
- Held-out: `data/droid_subset_100/annotation/val/99.json` × 20 perturbation realizations per σ
- 3 Gaussian σ values evaluated: 0.1, 0.3 (matches train), 0.5
- Same head from droid100_train (`results/droid100_head.pt`)
- 3 no-learning baselines: random, winner_mean_direction (project onto Δμ), cosine_to_winner_centroid

## Results
### Primary metric (σ=0.3, matches train)
- rank_accuracy = **1.0000**, ROC-AUC = **1.0000**
- mean_score_gap = **+82.02**  (s_winner_mean=+43.1, s_loser_mean=-38.9)

### No-learning baselines on the **same** pairs
| baseline | rank_acc | ROC-AUC | gap |
|---|---|---|---|
| random | 0.400 | 0.400 | -0.06 |
| winner_mean_direction | **1.000** | **1.000** | +29.03 |
| cosine_to_winner_centroid | **1.000** | **1.000** | +0.17 |

### Calibration sweep
| σ | head_acc | head_AUC | head_gap |
|---|---|---|---|
| 0.1 | 1.000 | 1.000 | +26.91 |
| 0.3 | 1.000 | 1.000 | +82.02 |
| 0.5 | 1.000 | 1.000 | +95.41 |

### Reads
- Head saturates at acc=1.000 across every σ tested.
- The no-learning `winner_mean_direction` *also* hits 1.000. **The Gaussian-perturbed loser test is trivially solvable by geometry alone.**
- What the head learns is **margin**: gap_head / gap_winmean ≈ 82/29 ≈ **2.83×**. The MLP sharpens separation but doesn't add classification capability beyond raw features.
- Score-gap grows monotonically with σ — the WM faithfully tracks how off-manifold the actions are.

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
**PASS, but the test is too easy.** Headline rank_acc=1.000 + ROC-AUC=1.000 on held-out val pairs is great for the WM (action-conditioned features cleanly separate demos from Gaussian-noisy rollouts), but uninformative as a discriminator between the trained head and a no-learning baseline.

### Direct comparison to Ctrl-World paper
- **Same**: WM checkpoint, 3-cam VAE, num_history=6, num_frames=5, action_dim=7, droid_subset_100.
- **Different**: Paper measures *policy success uplift* via real-robot rollouts (Table 3, +44.7 pp). Our intrinsic-feature metric is an upper bound on what a downstream policy filter can do — and that upper bound is saturated for σ≥0.1 Gaussian.

### Novelty vs paper
- Paper does **not** measure intrinsic feature separability of demo-vs-perturbed-action rollouts. We do — and the answer is "trivially separable for any Gaussian σ ≥ 0.1".
- The **+2.83× margin gain** from learning is novel calibration data the paper doesn't report.
- Promotes the **harder-negatives** child node `4k2rve` (active): find the perturbation regime where the head and the no-learning baseline diverge.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
