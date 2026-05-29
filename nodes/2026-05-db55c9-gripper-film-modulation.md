---
id: db55c9
slug: gripper-film-modulation
type: experiment
status: negative
hypothesis: |
  The frozen mid_block output (B*T, 1280, H, W) is post-hoc modifiable without
  touching any frozen WM weight. A FiLM layer (gamma, beta = MLP(action[6]))
  that modulates the 1280-dim pooled spatial feature before it is used for
  ranking will learn to amplify gripper-correlated spatial dimensions.
  After FiLM, cos(demo, gripper_flip) should drop from 0.9984 to below 0.90,
  while the spatial reconstruction path is unaffected (FiLM applied only on
  the ranking feature branch, not the UNet decoder path).
parents:
- '[[2026-05-ed645b-package-wmadapter-scaffold]]'
- '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
links:
- to: '[[2026-05-ed645b-package-wmadapter-scaffold]]'
  relation: extends
- to: '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
  relation: extends
- to: '[[2026-05-1c81c9-gripper-token-injection]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: null
date-completed: 2026-05-29
tags:
- gripper-blindness
- film-modulation
- post-hoc
- frozen-wm
- contrastive
- mid-block-hook
metrics:
  baseline_cos_gripper_flip: 0.9984
  baseline_cos_xyz_030: 0.9014
  target_cos_post_film: 0.901
  trainable_params: 327040
  effort_days: 1.5
---

# db55c9 — gripper-film-modulation

## Hypothesis
A FiLM layer operating on the frozen mid_block output — the same hook already
used by all G2-G7 scripts — is the most surgical intervention possible.
It requires zero architectural change to Ctrl-World's cross-attention sequence.
`gamma, beta = MLP(action[6])` learned to modulate the 1280-dim feature will
amplify gripper-correlated spatial dimensions suppressed during DROID training.

## Parents
- [[2026-05-ed645b-package-wmadapter-scaffold]]
- [[2026-05-9xxb8p-g4b-null-cos-baseline]]

## Baseline to Beat
| metric | value |
|---|---|
| `cos(demo, gripper_flip)` before | 0.9984 [0.9982, 0.9986] |
| xyz reference upper CI | 0.9111 |
| target post-FiLM | < 0.901 |
| linear probe BAC (gripper_binary) | should rise to ≥ 80% |

Pass condition: `cos_after < 0.901` on n=10 val trajectories with 95% bootstrap
CI excluding zero delta.

## Method Sketch

```python
# src/ranking_wm/wm/gripper_film.py
class GripperFiLM(nn.Module):
    """FiLM-condition frozen mid_block features with scalar gripper command."""
    def __init__(self, feat_dim: int = 1280):
        super().__init__()
        self.mlp = nn.Sequential(
            nn.Linear(1, 128), nn.SiLU(),
            nn.Linear(128, 2 * feat_dim),   # gamma ⊕ beta, each 1280
        )
        # Identity initialisation: gamma→1, beta→0
        nn.init.zeros_(self.mlp[-1].weight)
        nn.init.constant_(self.mlp[-1].bias[:feat_dim], 1.0)   # gamma = 1
        nn.init.constant_(self.mlp[-1].bias[feat_dim:], 0.0)   # beta  = 0

    def forward(self, feat: torch.Tensor, gripper_val: torch.Tensor) -> torch.Tensor:
        # feat: (N, 1280)  gripper_val: (N, 1)
        params = self.mlp(gripper_val)              # (N, 2560)
        gamma, beta = params.chunk(2, dim=-1)       # each (N, 1280)
        return feat * gamma + beta
```

Hook point: register forward hook on `unet.mid_block`. In hook, call
`GripperFiLM(pooled_feat, action[6].reshape(N, 1))`.

Loss: contrastive margin — for every frame pair `(t_open, t_close)` from 17
high-activity trajectories, require `‖FiLM(f_open) - FiLM(f_close)‖₂ > 2.0`.
L2 regularizer `‖gamma - 1‖ + ‖beta‖` prevents trivial collapse.

Training: CPU-feasible on pre-extracted feature cache (~257K params).
Estimated wall time: ~1 GPU-hour (or ~20 min CPU on 17-traj cache).

Evaluation: `cos(demo, gripper_flip)` before/after on n=10 val trajectories,
95% bootstrap CI. Secondary: linear probe BAC on FiLM-modulated features
predicting `gripper_binary` (target ≥ 80%).

## Metric Threshold
- Primary: `cos_after < 0.901` on n=10 val trajectories
- Secondary: linear probe BAC on FiLM features ≥ 80% (vs ~50% baseline)

## Effort
~1.5 days. Day 1: implement GripperFiLM + hook injection + contrastive training
loop over pre-extracted features (no GPU needed beyond feature extraction).
Half of Day 2: run training + eval + generate cos before/after plot.

## Code
- `src/ranking_wm/wm/gripper_film.py` — `GripperFiLM` class
- `scripts/run_gripper_film.py` — training + eval entry point
- `tests/test_gripper_film.py` — unit tests

## Next Directions
- Run in parallel with [[2026-05-1c81c9-gripper-token-injection]]
- Whichever achieves lower post-intervention cos becomes paper Figure 3
- If both fail: escalate to GripperProbe diagnostic (information ceiling)

## Conclusion (2026-05-29) — SUPERSEDED, NOT RUN

This node was never executed. The simpler NullSpace Amplifier v2 (node iter2a)
achieved the stop condition first:
- cos_after = 0.9338 < 0.95 (target met)
- rank_acc = 100% > 70% (target met)
- No training required — purely post-hoc feature editing along mean(demo - flip)

FiLM modulation requires contrastive training and is more complex. Since the
non-parametric NullSpace direction already recovers the suppressed gripper signal,
FiLM is not needed for the paper's main results. Demoted to status=negative to
reflect that the hypothesis was made obsolete by a simpler solution, not that
FiLM would have failed.

Related: [[2026-05-iter2a-gripper-nullspace-amplifier]] (superseding node)
