---
id: j3lyr
slug: per-layer-gripper-probe
type: experiment
status: active
hypothesis: |
  Gripper information (Axis B: demo-vs-flip sensitivity) dies at a specific
  UNet layer depth — not uniformly throughout. Per-layer cos(demo, flip) sweep
  from action_encode output through down_blocks to mid_block will identify
  WHERE the 11.9x sensitivity shortfall originates.
  PRE-REGISTERED PASS: at least one layer with cos(demo,flip) < 0.99
  (meaningfully below mid_block = 0.998).
parents:
- "[[2026-05-iter2a-gripper-nullspace-amplifier]]"
- "[[2026-05-wtsrg-weight-surgery-analysis]]"
links:
- to: "[[2026-05-wtsrg-weight-surgery-analysis]]"
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: null
date-created: 2026-05-29
date-started: 2026-05-29
date-completed: null
tags:
- per-layer
- gripper-probe
- unet-interpretability
- cos-sweep
metrics:
  mid_block_baseline_cos: 0.998
  target_layer_cos_lt: 0.990
  n_layers_to_probe: 6
---

## Hypothesis

Gripper information (Axis B: demo-vs-flip sensitivity) dies at a specific
UNet layer depth — not uniformly throughout. Per-layer cos(demo, flip) sweep
from action_encode output through down_blocks to mid_block will identify
WHERE the 11.9x sensitivity shortfall originates.

PRE-REGISTERED PASS: at least one layer with cos(demo,flip) < 0.99
(meaningfully below mid_block = 0.998).

## Motivation

Phase E (z2iwzd) established global gripper blindness: cos(demo, flip) = 0.998 at mid_block,
meaning mid-block features are nearly identical regardless of gripper action. The 11.9x
sensitivity shortfall (Axis B metric) confirms this is not noise.

However, the UNet architecture processes information hierarchically across 6+ layers. The
gripper action is encoded early (action_encode → cross-attention → down_blocks). It is
mechanistically plausible that:
- Early layers briefly encode gripper state correctly
- A specific bottleneck layer collapses the distinction
- The blindness at mid_block is downstream of the collapse

Identifying the collapse layer would:
1. Pinpoint the exact architectural bottleneck (paper claim: more precise than "the whole WM is blind")
2. Inform targeted fixes: inject gripper conditioning post-collapse
3. Distinguish "information was never encoded" from "information was encoded and discarded"

## Method Sketch

1. Register forward hooks on each UNet block: action_encode_output, down_block_{0..3}, mid_block
2. For each (demo, flip) pair from Phase E dataset, extract intermediate features at each hook
3. Compute cos(f_demo, f_flip) at each layer (spatial-mean pooled, matching Phase E protocol)
4. Plot cos vs. layer index
5. Identify the layer where cos first exceeds 0.99 (first sign of collapse)
6. Compare to xyz baseline (cos ≈ 0.901) to confirm non-trivial collapse range

Layers to probe (n=6): action_encode, down_block_0, down_block_1, down_block_2, down_block_3, mid_block

## Pre-registered Pass/Fail Threshold

- **PASS**: at least one intermediate layer has cos(demo, flip) < 0.990 (below mid_block 0.998)
- **STRONG PASS**: monotone increase from early layer (< 0.99) to mid_block (0.998) — clean collapse narrative
- **NULL**: all layers >= 0.995 — blindness is present from the very first layer (action encoding fails at input)

## Results

*Not run yet.*

## Conclusion

*Pending execution.*
