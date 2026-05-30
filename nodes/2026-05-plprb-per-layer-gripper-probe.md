---
id: plprb
slug: per-layer-gripper-probe
type: experiment
status: completed
hypothesis: 'Gripper information dies at a specific UNet layer, not uniformly across all layers.

  A per-layer linear probe trained to predict open/close gripper state from each layer''s

  feature map will reveal a sharp accuracy drop at a particular encoder depth, identifying

  the mechanistic bottleneck where gripper conditioning is lost.

  '
parents:
- '[[2026-05-iter2a-gripper-nullspace-amplifier]]'
links:
- to: '[[2026-05-iter2a-gripper-nullspace-amplifier]]'
  relation: extends
github-repo: null
github-branch: null
github-commit: null
date-created: 2026-05-29
date-started: null
date-completed: 2026-05-30
tags:
- per-layer
- gripper-probe
- unet-interpretability
metrics:
  verdict: SUPERSEDED — per-layer probe done via j3lyr (action_encode identified as locus)
---

## Hypothesis

Gripper information dies at a specific UNet layer, not uniformly across all layers.
A per-layer linear probe trained to predict open/close gripper state from each layer's
feature map will reveal a sharp accuracy drop at a particular encoder depth, identifying
the mechanistic bottleneck where gripper conditioning is lost.

## Motivation

The gripper-blindness finding (Phase E / z2iwzd) establishes that Ctrl-World features are
globally blind to gripper state (cos_before ≈ 0.9997). But the UNet architecture processes
information hierarchically — it is possible that early layers retain gripper signal which
is then discarded at a specific bottleneck layer. Identifying this layer would:
1. Pinpoint the exact mechanistic source of blindness
2. Inform targeted architectural interventions (e.g., inject gripper conditioning post-bottleneck)
3. Provide a cleaner narrative for the paper: "gripper signal is not absent at input, it is
   destroyed at layer L"

## Method Sketch

- Extract intermediate feature maps at each UNet block (encoder down-blocks + bottleneck + decoder up-blocks)
- Train a lightweight linear probe (LogisticRegression or Linear+BCE) per layer on gripper open/close labels
- Evaluate probe accuracy on held-out (demo, flip) pairs
- Plot accuracy vs. layer depth
- Expected finding: accuracy drops sharply at a specific depth (bottleneck or early decoder)

## Pre-registered Pass/Fail Threshold

- **INFORMATIVE**: clear accuracy drop (>20 pp) at an identifiable layer boundary
- **NULL**: monotone decay or uniform low accuracy across all layers

## Results

*Not run yet — no results/per_layer_probe_results.json found.*

## Conclusion

*Pending execution.*
