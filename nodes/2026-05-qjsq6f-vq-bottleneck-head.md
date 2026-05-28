---
id: qjsq6f
slug: vq-bottleneck-head
type: experiment
status: active
hypothesis: 'VQ-bottleneck SuccessHead: discretize 1280-dim mid_block features through learned codebook (K=256, 32-dim) before scoring, forcing the head to learn a structured success vocabulary instead of overfitting Gaussian-noise geometry. Information Bottleneck remedy for the head-overfit failure on gripper_flip diagnosed in 2mes9a.

  '
parents:
- '[[2026-05-r19k1o-counterfactual-listwise-k4]]'
links: []
github-repo: null
github-branch: exp/qjsq6f-vq-bottleneck-head
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags: []
metrics: {}
---

# qjsq6f — vq-bottleneck-head

## Hypothesis
VQ-bottleneck SuccessHead: discretize 1280-dim mid_block features through learned codebook (K=256, 32-dim) before scoring, forcing the head to learn a structured success vocabulary instead of overfitting Gaussian-noise geometry. Information Bottleneck remedy for the head-overfit failure on gripper_flip diagnosed in 2mes9a.

## Parents
- [[2026-05-r19k1o-counterfactual-listwise-k4]]

## Theory of change

[[2026-05-2mes9a-fair-baselines-leak-fix]] diagnosed two distinct failure
modes — feature-bottleneck (`time_shift_1`: WM literally cannot encode it)
and head-overfitting (`gripper_flip`: ridge-LDA gets 0.800 on the same
features the trained MLP only manages 0.200 on).

VQ targets the head-overfitting mode via the Information Bottleneck
(Tishby & Zaslavsky 2015 arXiv:1503.02406). Hypothesis chain:

1. Continuous 1280-dim features have enough capacity that ANY linear
   projection separates winner/loser; the MLP's gradient descent finds an
   arbitrary one, biased by training-distribution geometry (Gaussian noise).
2. Compressing to 256 discrete codes × 32-dim removes redundant directions
   and forces the encoder to bottleneck through "success codes".
3. The score head can then ONLY read code identity — so it cannot latch
   onto continuous Gaussian-noise statistics that don't survive
   quantization.

## Method (planned)

### Architecture
```
LayerNorm(1280) → Linear(1280→256) → GELU → Dropout → Linear(256→32)
                          ↓
                  VectorQuantizerEMA (256 codes × 32-dim, EMA decay=0.99)
                          ↓
                  Linear(32→128) → GELU → Linear(128→1) → scalar
```
Total params ≈ 345k (under the 1M budget; smaller than the original 790k MLP).

### Training
- Joint loss: `α·L_rank + β·L_commit (β=0.25) − δ·H(code_usage) (δ=0.01)`.
- Codebook EMA-updated outside the optimizer step (van den Oord 2017).
- Dead-code revival: codes with usage < 1.0 reinit from a 4×K ring buffer
  of recent encoder outputs every step.
- Trains on the cached `listwise_train_K{K}.pt` from
  [[2026-05-r19k1o-counterfactual-listwise-k4|Phase B]] — no new WM forward
  passes; only the head changes.

### Eval
- Same val cache + same fair baselines as Phase B.
- Plus `codebook_analysis.py`: I(code; label), top-5 success codes, usage
  histogram PNG. The MI metric directly tests the IB hypothesis: if
  `I(code; label) > 0` we've encoded label-discriminative structure into
  the discrete bottleneck.

### Code references
- `src/ranking_wm/ranking/vq_head.py:38-110` — `VectorQuantizerEMA`.
- `src/ranking_wm/ranking/vq_head.py:130-185` — `VQSuccessHead`.
- `src/ranking_wm/training/vq_trainer.py:35-190` — `VQTrainer.fit` (handles
  both pairwise and listwise loss kinds).
- `src/ranking_wm/eval/codebook_analysis.py:44-105` — `analyze_codebook`.
- `wm_ranking_pipeline.py: mode_vq_train` and `mode_vq_eval`.

## Preregistered hypotheses

- **C1** — Saturated rows unchanged: VQ rank_acc on Gaussian within ±0.02
  of the trained-MLP RankNet.
- **C2** — Structured-row gain: VQ rank_acc on `gripper_flip` ≥ 0.6
  (closer to fair_LDA's 0.800 than the MLP's 0.200).
- **C3** — Codebook does not collapse: active codes ≥ 64 of 256.
- **C4** — Structured success vocabulary: top-5 success codes (by
  P(winner|code)) cover ≥ 60% of all winner mappings.
- **C5** — IB inequality: `I(code; label) > I(code; trajectory_id)` —
  codes encode task-quality info, not trajectory-identity info.

## Plots
<!-- ![[attachments/codebook_usage.png]] — will be filled by vq_eval -->

## Conclusion
<filled by /exp-record after vq_train + vq_eval complete>

## Literature anchoring

- **van den Oord et al. 2017, *Neural Discrete Representation Learning***
  (arXiv:1711.00937) — the canonical VQ-VAE recipe; EMA codebook updates
  appear in their §3.1.
- **VQ-BeT (Lee et al. 2024, arXiv:2403.03181)** — VQ behavior transformer;
  shows that VQ-quantizing the action space yields a *hierarchical
  vocabulary* of meaningful primitives. We apply the same principle to
  features rather than actions.
- **Q-Transformer (Chebotar et al. 2023, arXiv:2309.10150)** — quantizes
  the action space and learns Q-values over discrete codes; the closest
  prior art for "ranking via discrete bottleneck".
- **VQ-VLA (arXiv:2507.01016)** — scales VQ action tokenizers; reports
  +30% success rate on real-world tasks attributed to better OOD
  generalization than continuous action heads.
- **Information Bottleneck for behavior cloning
  (arXiv:2502.02853)** — argues continuous latents in BC heads are
  redundant; demonstrates discrete bottlenecks help OOD generalization.
  Directly predicts our C2 outcome.

## Risks + mitigations

| Risk | Symptom | Mitigation |
|---|---|---|
| Codebook collapse | < 10% codes active | EMA + dead-code revival (already coded) |
| Posterior collapse | encoder output → 0 | scale β·L_commit ↑; assert it sees gradients |
| VQ matches MLP exactly | C1 holds, C2 fails | not a failure — report negative + Phase D narrative |
| Tiny train set (25 lists) | overfit | k-fold over 100 train traj; or n_lists=50 |

## Next directions
- [ ] Promote to `active` once Phase B's cache lands
- [ ] Sweep `num_codes ∈ {128, 256, 512}` and `code_dim ∈ {16, 32, 64}`
- [ ] If C2 confirmed: probe whether the top success codes are
      interpretable as task-progress markers
- [ ] If C2 fails: try contrastive head ([[2026-05-tmzcnn-contrastive-loss]])
      as alternative
