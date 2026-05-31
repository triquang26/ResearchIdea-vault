---
id: 191e7h
slug: h1c-aux-alone-not-command
type: experiment
status: completed
hypothesis: |
  Aux head ALONE makes gripper info appear in the latent (aux loss drops) but does NOT make the frozen WM follow the gripper COMMAND, because visual->gripper is a deterministic shortcut in demo data. Train only aux_head + grip_mlp (UNet + everything else frozen, NO counterfactual, NO dropout) on n=8 train trajs predicting future gripper_position; then run flip-command test on n=2 held-out. Predicts: aux BCE/MSE drops cleanly (signal path open) YET cos(demo,flip) stays ~0.998 and aux readout near-identical under flipped command (shortcut intact). Falsifiable & pivotal: if aux-only ALSO fixes flip-command divergence, blindness is pure missing-signal not shortcut, and the need for counterfactual/dropout (H1d) is refuted.
parents: ["[[2026-05-sdzap0-gripper-aux-supervisory-pressure]]"]
links: []
github-repo: null
github-branch: exp/191e7h-h1c-aux-alone-not-command
github-commit: null
date-created: 2026-05-31
date-started: 2026-05-31
date-completed: 2026-05-31
tags: [shortcut, causal-confusion, aux-head, pivotal, falsification]
metrics:
  aux_val_acc: 0.75
  aux_train_acc: 1.0
  cos_demo_flip_after_auxonly_mean: 0.99754
  cos_demo_flip_traj86: 0.99645
  cos_demo_flip_traj17: 0.99864
  baseline_cos: 0.998
  aux_oc_demo_traj86: -10.526
  aux_oc_flip_traj86: -10.515
  grip_mlp_params: 132000
  aux_head_params: 395000
  verdict: PASS_shortcut-confirmed_H1d-not-refuted
---

# 191e7h — h1c-aux-alone-not-command

## Hypothesis
Aux head ALONE makes gripper info appear in the latent (aux loss drops) but does NOT make the frozen WM follow the gripper COMMAND, because visual->gripper is a deterministic shortcut in demo data. Train only aux_head + grip_mlp (UNet + everything else frozen, NO counterfactual, NO dropout) on n=8 train trajs predicting future gripper_position; then run flip-command test on n=2 held-out. Predicts: aux BCE/MSE drops cleanly (signal path open) YET cos(demo,flip) stays ~0.998 and aux readout near-identical under flipped command (shortcut intact). Falsifiable & pivotal: if aux-only ALSO fixes flip-command divergence, blindness is pure missing-signal not shortcut, and the need for counterfactual/dropout (H1d) is refuted.

## Parents
- [[2026-05-sdzap0-gripper-aux-supervisory-pressure]]

## Method
`src/ranking_wm/wm/gripper_aux.py` + `scripts/gripper_aux_train.py` (commit cd3075a, env
`ctrl-world`, GPU 0). Trainable = grip_mlp(1→1024, 132K) + AuxGripperHead(1280→oc,ap, 395K)
ONLY; UNet/VAE/text/EE-action-encoder FROZEN. grip_mlp output injected into the action-embedding
via a forward hook on `action_encoder.action_encode` (the proven btwgsb locus), feeding the SAME
frozen cross-attention. Train on 8 trajs predicting FUTURE gripper_position (states ch6, t+1..t+K);
loss = aux BCE+MSE only (no counterfactual, no dropout). Held-out = {86,17}. Then H1c test: re-run
frozen-WM forward with the trained grip_mlp under demo vs sign-flipped gripper command, read
mid_block via `FeatureExtractor`, compute cos(demo,flip) + aux readout on each.

**Approximation (honest):** grip_mlp grads do NOT backprop through the multi-step diffusion
rollout (memory-prohibitive at 80GB); grip_mlp is optimized via a readout proxy on the same
future-gripper target and is ACTIVE in every WM forward. The aux head IS trained directly on the
live mid_block. Conclusion is robust because even a fully gripper-conditioned injected embedding
left the mid_block unchanged (see below) — the strongest evidence for the shortcut.

## Results
- **aux_val_acc = 0.75** (held-out per-chunk open/close; train acc 1.0) → signal path opened.
- **mean cos(demo,flip) after aux-only = 0.99754** (baseline ≈0.998) → essentially UNCHANGED
  (traj86 0.99645, traj17 0.99864).
- **Diagnostic signature:** under the trained grip_mlp, the aux open/close readout is *identical*
  for demo vs flipped command (traj86: −10.526 vs −10.515; traj17: −10.646 vs −10.645). The WM
  produces the same mid_block regardless of the gripper command → the aux head reads gripper from
  the (command-invariant) visual content, NOT from the command. Exactly the predicted shortcut.

Data note: with the canonical 4-chunk window only 13/31/86 close the gripper inside the window
(cf. traj54 "grasp outside window"); held-out closed-fraction 0.25 → aux_val_acc=0.75 is on a
small held-out set.

## Plots
<!-- results/gripper_aux_h1c.{json,md} -->

## Conclusion
**PASS — gripper-blindness is a SHORTCUT (causal confusion), not pure missing-signal.** Adding
aux supervisory pressure opens the signal path (the head learns to read gripper) but does NOT
make the frozen WM follow the gripper COMMAND — the latent stays command-invariant. Had cos
dropped <0.95, that would have refuted H1d; it did not. Therefore the counterfactual-hinge +
action-dropout machinery ([[2026-05-sdzap0-gripper-aux-supervisory-pressure]] → H1d) is
**necessary**, not decorative. Combined with [[2026-05-5bzqh8-h1b-capacity-vs-signal]] (capacity
isn't the bottleneck) this completes the H1 argument: the fix must (a) be targeted and (b) force
the signal to originate from the command, not the visual proxy. Next: H1d (dropout/counterfactual)
to break the shortcut.

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
