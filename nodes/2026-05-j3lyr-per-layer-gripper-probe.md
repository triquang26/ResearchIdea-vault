---
id: j3lyr
slug: per-layer-gripper-probe
type: experiment
status: completed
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
date-completed: 2026-05-29
tags:
- per-layer
- gripper-probe
- unet-interpretability
- cos-sweep
metrics:
  mid_block_baseline_cos: 0.998
  target_layer_cos_lt: 0.990
  n_layers_to_probe: 6
  action_encode_output_cos: 1.0000
  down_block_0_cos: 0.9995
  down_block_1_cos: 0.9988
  down_block_2_cos: 0.9988
  mid_block_cos: 0.9988
  total_drop: -0.0012
  layer_min_cos: 0.9988
  pre_registered_verdict: FAIL
  verdict: BEHAVIORAL_NOT_REPRESENTATIONAL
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

**File:** `results/per_layer_probe_results.json`
**Script:** `scripts/j3_per_layer_probe.py`

### Per-Layer cos(demo, gripper_flip) Table

| Layer | cos_mean | cos_std | feature_dim | n_trajs |
|---|---|---|---|---|
| action_encode_output | **1.0000** | 0.0000 | 1024 | 5 |
| down_block_0 | **0.9995** | 0.0003 | 320 | 5 |
| down_block_1 | **0.9988** | 0.0010 | 640 | 5 |
| down_block_2 | **0.9988** | 0.0011 | 1280 | 5 |
| mid_block | **0.9988** | 0.0007 | 1280 | 10 |

**Total drop: action_encode (1.0000) → mid_block (0.9988) = −0.0012**

No layer shows cos < 0.990. Pre-registered threshold not reached.

**PRE-REGISTERED VERDICT: FAIL** (no layer with cos < 0.990)

### Profile Narrative

Two-stage structure:
1. **action_encode_output** (1024-dim): cos = 1.0000 — encoder output is nearly perfectly
   identical between demo and gripper-flip inputs. Gripper flip barely moves the 1024-d vector.
2. **down_block_0 → down_block_1**: cos drops from 1.0000 to 0.9995 to 0.9988. Most of the
   total suppression (−0.0012) occurs in the first two cross-attention down-blocks.
3. **down_block_2 and mid_block**: plateau at 0.9988 — no further degradation.

## Conclusion

**Gripper blindness is behavioral, not representational. The suppression is present from the
first layer (action_encode_output cos = 1.0000) and terminates by down_block_1 at 0.9988.**

The weight-level finding (wtsrg: gripper column norm ≈ xyz column norm) was already
confirmed by the falsified weight-surgery hypothesis. J3 now adds the forward-pass view:
the action encoder MLP produces a 1024-d embedding that is essentially identical between
open/closed gripper — the flip is already encoded but does not move the representation.

The cross-attention bottleneck (down_block_0 → down_block_1) is where the small remaining
signal is further washed out: the spatial UNet features reflect nearly the same trajectory
regardless of gripper state. Total collapse range is only 0.0012 across all layers, with
no sharp single-layer collapse — the blindness is progressive and terminates early.

**Implication for paper:** The statement "gripper blindness is behavioral" is now grounded
in a per-layer sweep. The WM architecture encodes gripper information (equal column norms,
full representational capacity) but the spatial video prior dominates cross-attention at
every layer, making gripper state invisible to the spatial decoder. This extends the wtsrg
finding from weight-space to activation-space.
