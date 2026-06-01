---
id: 7gaqg3
slug: metric-confound-audit
type: experiment
status: completed
hypothesis: 'Verify whether follow_flip_corr actually measures gripper-following. The openness template T=mean(GT|gripper-high)-mean(GT|gripper-low) is built over the WHOLE frame, but the flip command changes ONLY the gripper channel (arm trajectory is identical demo-vs-flip), so a scene-wide T is structurally forced toward -corr_demo regardless of whether gripper pixels follow. Predict: restricting T+projection to a gripper ROI changes follow_flip_corr substantially and un-masks following hidden by the global metric.

  '
parents:
- '[[2026-06-5fjdvq-onpolicy-rollout-training]]'
links: []
github-repo: null
github-branch: exp/7gaqg3-metric-confound-audit
github-commit: 69bef38
date-created: 2026-06-01
date-started: 2026-06-01
date-completed: 2026-06-01
tags: []
metrics:
  frozen_global: -0.87
  frozen_gripperbox: -0.612
  onpolicy_global: -0.761
  onpolicy_gripperbox: -0.321
  traj86_onpolicy_global: -0.57
  traj86_onpolicy_box: 0.26
  verdict: GLOBAL_METRIC_ARM_CONFOUNDED
---

# 7gaqg3 — metric-confound-audit

## Hypothesis
Verify whether follow_flip_corr actually measures gripper-following. The openness template T=mean(GT|gripper-high)-mean(GT|gripper-low) is built over the WHOLE frame, but the flip command changes ONLY the gripper channel (arm trajectory is identical demo-vs-flip), so a scene-wide T is structurally forced toward -corr_demo regardless of whether gripper pixels follow. Predict: restricting T+projection to a gripper ROI changes follow_flip_corr substantially and un-masks following hidden by the global metric.

## Parents
- [[2026-06-5fjdvq-onpolicy-rollout-training]]

## Method
`scripts/audit_metric.py`: loads frozen + a trained adapter, rolls out demo + flip ONCE per held-out traj (86/21/13), then re-scores the SAME frames under several spatial regions of the wrist view — **global** (whole frame, reproduces the published metric), **tmag10/tmag25** (top-k% pixels by |T| magnitude), **gripperbox** (a fixed bottom-center band where the wrist-camera gripper fingers sit). For each region it reports `follow_flip_corr` (flip render openness vs flipped command; >0 follows) AND `corr_demo` (demo render vs demo command) — the latter is the readout CEILING: if `corr_demo` is high but `follow_flip_corr` is low in the SAME region, the model genuinely ignores the command there; if `corr_demo` is also ~0 the readout itself is broken. Also dumps a per-traj panel (template heatmap, top-|T| region, gripperbox, |demo-flip| sensitivity) and overlays T on GT to SEE where the metric looks. `eval_heldout` gains `follow_flip_corr_box` so all downstream training selects on the localized metric.

## Results
follow_flip_corr by region (mean over 3 held-out trajs):

| region | frozen ff | on-policy ff | note |
|---|---|---|---|
| global | -0.870 | -0.761 | published metric |
| tmag10 (top-10% \|T\|) | -0.872 | -0.750 | == global -> high-\|T\| pixels are NOT the gripper |
| tmag25 | -0.870 | -0.756 | == global |
| **gripperbox (ROI)** | **-0.612** | **-0.321** | localized; un-masks following |

Per-traj on-policy (gripper-ROI, with corr_demo_box validity):
- **traj86: global -0.57 -> ROI +0.26** (corr_demo_box +0.64, VALID) — the model DOES follow the flipped command; the global metric hid it.
- traj13: global -0.81 -> ROI -0.34 (corr_demo_box +0.39, valid) — partial.
- traj21: global -0.90 -> ROI -0.88 (corr_demo_box +0.82, valid) — GENUINELY ignores the command.

The panels confirm visually: the openness template T and its top-10% region sit on the **plate/table**, not the gripper; |demo-flip| (command sensitivity) is where the gripper actually is. tmag-localization fails because |T| is largest on command-INVARIANT scene structure; only an anatomical gripper ROI isolates the command-controlled pixels.

Caveat: the gripperbox is a crude fixed window — its readout validity (corr_demo_box) varies per traj (frozen traj13 corr_demo_box=-0.32 = invalid; the box misses the gripper in that cluttered scene). A learned/per-traj gripper mask would tighten the numbers, but the qualitative finding (global metric arm-confounded; on-policy follows traj86) is robust.

## Plots
![[attachments/7gaqg3-metric-audit-bars.png]]
![[attachments/7gaqg3-traj86-panel.png]]

## Conclusion
**CONFIRMED — global follow_flip_corr is arm-confounded and pessimistic.** Because the flip changes only the gripper channel, the arm/scene pixels are identical demo-vs-flip; a whole-frame openness template (dominated by exactly those pixels) is structurally pulled toward -corr_demo no matter what the gripper does. This reframes EVERY prior node: the -0.70 / -0.87 plateaus were partly a measurement artifact. With a gripper-localized readout, on-policy (5fjdvq) is ~2x closer to following than the global metric credited (-0.32 vs -0.76 mean) and actually CROSSES into following on traj86 (+0.26). "Some trajs still do not follow" is real but traj-specific (traj21), not universal. Action: `follow_flip_corr_box` is now the primary selection metric for downstream training (child node pau6or). Open follow-up: replace the fixed gripperbox with a principled per-traj gripper mask (e.g. from the |const-open - const-close| command-sensitivity region) to remove the WEAK-readout cases.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
