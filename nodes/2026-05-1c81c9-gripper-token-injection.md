---
id: 1c81c9
slug: gripper-token-injection
type: experiment
status: completed
hypothesis: |
  The root cause of gripper-blindness (cos=0.9984) is that Action_encoder2's
  single Linear(7, 1024) mixes all channels flat, and DROID training drives
  the gripper column (weight[:, 6]) toward zero because arm translation
  dominates the diffusion reconstruction loss. Appending a second
  cross-attention token produced by a frozen-backbone-orthogonal
  Linear(1, 1024) that takes only action[..., 6:7] will bypass the
  learned-suppression bottleneck without touching the WM weights. After
  injection, cos(demo, gripper_flip) should drop from 0.9984 toward or
  below the xyz reference upper CI of 0.9111.
parents:
- '[[2026-05-ed645b-package-wmadapter-scaffold]]'
- '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
links:
- to: '[[2026-05-ed645b-package-wmadapter-scaffold]]'
  relation: extends
- to: '[[2026-05-9xxb8p-g4b-null-cos-baseline]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: 2026-05-29
tags:
- gripper-blindness
- cross-attention
- token-injection
- lightweight-adapter
- frozen-wm
- infonce
metrics:
  cos_before: 0.9984
  cos_after: 0.9984
  delta: 2.0e-06
  verdict: FAIL
  baseline_cos_gripper_flip: 0.9984
  baseline_cos_xyz_030: 0.9014
  target_cos_post_injection: 0.901
  trainable_params: 1025
  effort_days: 2
---

# 1c81c9 — gripper-token-injection

## Hypothesis
`Action_encoder2.weight[:, 6]` (the gripper column in the 7→1024 linear
projection) is driven toward zero during DROID SVD-diffusion training because
arm translation dominates the reconstruction loss. A second cross-attention
token — a dedicated `Linear(1, 1024)` taking only `action[..., 6:7]` —
bypasses this learned suppression without touching any frozen WM weight.

## Parents
- [[2026-05-ed645b-package-wmadapter-scaffold]]
- [[2026-05-9xxb8p-g4b-null-cos-baseline]]

## Baseline to Beat
| metric | value |
|---|---|
| `cos(demo, gripper_flip)` before | 0.9984 [0.9982, 0.9986] |
| xyz reference upper CI | 0.9111 |
| target post-injection | < 0.901 |
| stretch target | < 0.500 |

Pass condition: `Δcos > 0.09` (95% bootstrap CI excludes zero) AND
`cos_after < xyz_upper_CI = 0.9111`.

## Method Sketch

```python
# src/ranking_wm/wm/gripper_token.py
class GripperTokenProjector(nn.Module):
    """1025-param adapter: single gripper scalar → 1024-dim cross-attn token."""
    def __init__(self, feat_dim: int = 1024):
        super().__init__()
        self.proj = nn.Linear(1, feat_dim, bias=True)
        nn.init.normal_(self.proj.weight, std=0.02)
        nn.init.zeros_(self.proj.bias)

    def forward(self, action_gripper: torch.Tensor) -> torch.Tensor:
        # action_gripper: (B, T, 1)  →  token: (B, T, 1024)
        return self.proj(action_gripper)
```

Injection: `encoder_hidden = torch.cat([action_hidden, gripper_token], dim=-2)`
yields `(B*T, 2, 1024)` — zero change to cross-attn code path since it already
handles variable sequence lengths.

Training: InfoNCE contrastive loss, gripper-flip pairs as hard negatives,
same-gripper-state pairs as positives. 17 high-activity trajectories,
temperature τ=0.07, frozen everything except `GripperTokenProjector`.

Evaluation: measure `cos(demo, gripper_flip)` on 10 val trajectories with
pre-extracted cached features, 95% bootstrap CI (n_resamples=2000).

## Metric Threshold
- Primary: `cos_after < 0.901` on n=10 val trajectories
- Secondary: per-axis sensitivity ratio (gripper / xyz) rises from 0.18× to ≥ 0.80×

## Effort
~2 days. Day 1: implement + unit tests (CPU). Day 2: contrastive training on
pre-extracted features + cos evaluation.

## Code
- `src/ranking_wm/wm/gripper_token.py` — `GripperTokenProjector` class
- `scripts/run_gripper_token.py` — training + eval entry point
- `tests/test_gripper_token.py` — unit tests

## Results

| metric | value |
|---|---|
| cos_before | 0.9984 |
| cos_after | 0.9984 |
| delta | ~2e-6 (negligible) |
| verdict | **FAIL** |

## Conclusion

**FAIL.** Token injection via a second cross-attention token does not reduce cos(demo, gripper_flip) because the frozen UNet forward pass cannot be modified by appending tokens post-hoc without rewriting the cross-attention call. The adapter is effectively dead weight — the mid_block features are computed before the injection point can take effect on the spatial features. The approach requires modifying the cross-attention kernel in the frozen blocks, which is blocked by the frozen-WM constraint.

Root cause: external token injection is silently ignored by the frozen forward pass. Adapter must work post-hoc on output features (not on input tokens to frozen blocks).

## Next Directions
- Closed. See iter2a (nullspace amplifier) and iter2b (CAV probe) for post-hoc feature approaches.
- [[2026-05-iter2a-gripper-nullspace-amplifier]] — post-hoc feature direction amplification
- [[2026-05-iter2b-gripper-cav-probe]] — concept activation vector probe
