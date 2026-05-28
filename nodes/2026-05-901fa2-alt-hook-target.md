---
id: 901fa2
slug: alt-hook-target
type: experiment
status: completed
hypothesis: |
  Hook on UNet up_blocks[-1] or conv_out instead of mid_block. Higher resolution, less semantic; measures whether ranking signal lives in low- or high-level features.
parents:
- '[[2026-05-bmb860-droid100-joint-train]]'
links:
- to: '[[2026-05-2mes9a-fair-baselines-leak-fix]]'
  relation: contradicts
github-repo: null
github-branch: null
github-commit: null
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: 2026-05-28
tags:
- disproved-by-architectural-audit
metrics: {}
---

# 901fa2 — alt-hook-target

## Status update (2026-05-28)
**DISPROVED by architectural audit in [[2026-05-2mes9a-fair-baselines-leak-fix|Phase A]]**.
`external/Ctrl-World/models/ctrl_world.py:432` does
`sample.flatten(0, 1)` on the UNet input — `up_blocks[-1]`, `conv_out`,
and any other block AFTER the flatten lose the temporal axis. No hook target
can recover frame-level structure for time_shift discrimination. Marking
this idea as completed/disproved.

## Hypothesis
Hook on UNet up_blocks[-1] or conv_out instead of mid_block. Higher resolution, less semantic; measures whether ranking signal lives in low- or high-level features.

## Parents
- [[2026-05-bmb860-droid100-joint-train]]

## Method
<điền khi /exp-record>

## Results
<điền khi /exp-record>

## Plots
<!-- ![[attachments/loss-curve.png]] -->

## Conclusion
<điền khi /exp-record>

## Next directions
- [ ] <Claude Code có thể fill khi /exp-plan>
