---
id: 2poaqe
slug: dry-run-validate
type: experiment
status: completed
hypothesis: 'ranking_loss.py sanity + wm_ranking_pipeline --mode dry_run both exit 0; no GPU; verifies the loss is import-clean and the pipeline plumbing types match.

  '
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
links:
- to: '[[2026-05-yyeqk7-real-features]]'
  relation: extended-by
github-repo: null
github-branch: exp/2poaqe-dry-run-validate
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags: []
metrics:
  ranking_loss_sanity: pass
  dry_run: pass
  head_param_count: 790017
  sanity_final_acc: 1.0
  sanity_final_gap: 13.531
---

# 2poaqe — dry-run-validate

## Hypothesis
ranking_loss.py sanity + wm_ranking_pipeline --mode dry_run both exit 0; no GPU; verifies the loss is import-clean and the pipeline plumbing types match.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]

## Method
Ran `python ranking_loss.py` (built-in 500-step synthetic test) then `python wm_ranking_pipeline.py --mode dry_run` (no GPU, fake [B,1024] features, one-step RankNet on random winner/loser pairs). Reports head param count and loss for visibility.

## Results
- ranking_loss.py built-in sanity: **PASS** — final rank_accuracy=1.000, score gap=+13.5 after 500 synthetic steps.
- `python wm_ranking_pipeline.py --mode dry_run`: **PASS** — SuccessHead(feature_dim=1024) → 790,017 params, pairwise loss 0.6970 on random pairs (≈ ln 2, sanity baseline).
- Wall time: < 5 s (no GPU).

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
PASS. Loss code is import-clean, head wiring is sound, pipeline plumbing types match. Gates the rest of the chain — without this, real_features / mini_train would fail before touching the GPU.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
