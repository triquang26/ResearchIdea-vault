---
id: yaaswf
slug: j-paper-draft-scaffolding
type: experiment
status: active
hypothesis: |
  Phase J — Paper draft scaffolding for CoRL/ICLR submission. Convert the
  vault findings (Phases A→D + E1-E11 + Phase G preliminary) into LaTeX
  paper skeleton + project page HTML. Goal: every claim in the paper draft
  must trace back to a specific vault node with concrete numbers; every
  TODO marker in the draft corresponds to either a not-yet-run experiment
  (Phase H) or an n=10 multi-traj re-eval (after Phase F completes).
parents:
- '[[2026-05-t17bx1-ranking-wm-ctrlworld]]'
- '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
links:
- to: '[[2026-05-lz3plx-novelty-roadmap-top-conference]]'
  relation: extends
- to: '[[2026-05-p9kjzu-phase-d-codebook-bayes-and-final-report]]'
  relation: extends
- to: '[[2026-05-srkbf0-g5-bayes-vs-lda-multi-traj]]'
  relation: extends
- to: '[[2026-05-z2iwzd-e5-per-axis-faithfulness-gripper-blind]]'
  relation: extends
- to: '[[2026-05-tj5nrh-e3-long-horizon-rollout-drift]]'
  relation: extends
- to: '[[2026-05-675dcb-e10-perturbation-confusion-disentangled-vocab]]'
  relation: extends
github-repo: null
github-branch: exp/fzo2ww-phase-e-paper-reproduction
github-commit: 95d2a2b
date-created: 2026-05-28
date-started: 2026-05-28
date-completed: null
tags:
- paper-draft
- corl-iclr-prep
- writeup
metrics:
  paper_sections: 8
  paper_figures: 6
  bibtex_stubs: 14
  vault_findings_cited: 11   # phase A + B + C + D + E1 + E2 + E3 + E5 + E9 + E10 + G5
  todo_markers: 8            # outstanding items in draft (mostly Phase H + final n=10 numbers)
  files_created: 4
---

# yaaswf — j-paper-draft-scaffolding

## Hypothesis
Convert the vault findings into LaTeX paper skeleton + project page HTML.
Every claim traces back to a vault node; every TODO marker corresponds
to either a not-yet-run experiment or an n=10 multi-traj re-eval.

## Parents
- [[2026-05-t17bx1-ranking-wm-ctrlworld]]
- [[2026-05-lz3plx-novelty-roadmap-top-conference]]

## Method

Spawned `general-purpose` Agent with `notes/REPORT_VQ_LISTWISE.md` as
source of truth. Agent produced 4 files under `paper/`:

1. **`paper/main.tex`** — LaTeX skeleton (8 sections, abstract, 14 bibtex stubs)
   - Sec 1 Introduction
   - Sec 2 Related work (Ctrl-World, RankNet, VQ-VAE, IB, MBPO)
   - Sec 3 Setup (Ctrl-World, droid_subset_100, val-fold split)
   - Sec 4 Action-faithfulness probes (E2 σ-curve + E5 per-axis)
   - Sec 5 Horizon analysis (E3 chunk-2 + view-asymmetric)
   - Sec 6 Codebook structure & filter recipes (C/D/E9/E10/G5)
   - Sec 7 Drift-aware method (Phase H — placeholder)
   - Sec 8 Leak audit & methodology (Phase A retraction discipline)
2. **`paper/abstract_for_arxiv.md`** — 200-word arxiv abstract.
3. **`paper/figures/README.md`** — 6 figures with source paths + regen instructions.
4. **`paper/page/index.html`** — Tailwind-CDN single-page project page with
   4 interactive demo placeholders (gripper-blind σ slider, chunk-2 horizon
   player, t-SNE vocab scatter, drift-aware 4-candidate breakdown).

### Commit
- outer-repo SHA: `95d2a2b` (branch `exp/fzo2ww-phase-e-paper-reproduction`)
- Commit message: "paper: add LaTeX skeleton + project page demo HTML +
  figures README — CoRL/ICLR draft scaffolding"

### Constraints honored
- No vault nodes other than this one (paper-prep meta work).
- No code in `src/ranking_wm/` modified.
- No compute jobs launched.
- Numbers in draft come directly from `notes/REPORT_VQ_LISTWISE.md` —
  zero fabricated values.

## Results

### TODO markers in draft (8 outstanding items)
- [ ] Phase H drift-aware filter results (Sec 7)
- [ ] Final n=10 multi-traj numbers (after Phase F completes)
- [ ] G1 multi-traj recon PSNR/SSIM/LPIPS table
- [ ] G3 multi-traj per-chunk PSNR(t) curves with bands
- [ ] Compute-budget table (J1 — Phase J post-task)
- [ ] Fig 1 pipeline diagram (manual SVG)
- [ ] Author names + arxiv link + code repo link
- [ ] Real-robot future-work discussion (Sec 8 limitations)

### Honest framing established in draft
- Codebook-Bayes is presented as **OOD rejector** (strict 0.2, favor-winner
  1.0 reported side-by-side, per E9 + G5).
- Ridge-LDA is **strict-argmax winner** (G5 strict top-1 = 1.0).
- The two methods are **complementary**, not competing.
- Phase A leak audit and retraction discipline is a standalone section
  (Sec 8) — methodological contribution.

## Conclusion
Paper draft scaffolding ready. Next: fill in Phase H results (when H1+H2
complete) and finalize n=10 numbers (after Phase F completes). Node stays
active until the paper draft is fully populated.

## Plots
<!-- N/A — this node is documentation-prep, not an experiment -->

## Limitations
- Skeleton-only; no real writing done yet. Each section currently has
  placeholder paragraphs + TODOs.
- Numbers may change when Phase G is re-run with n=10 (rather than n=3
  preliminary).
- Project page demos are HTML placeholders only — no actual video players
  or t-SNE plot wired up yet.

## Next directions
- [ ] After Phase F=10/10 and G/H complete: replace all TODO markers
- [ ] Generate the 6 figures via `paper/figures/regen.sh` (to be written)
- [ ] Wire up the 4 interactive demos in `paper/page/index.html`
- [ ] Final pass on related work (paper still needs Cambrian, Dreamer4 cites)
- [ ] Compile main.tex and verify all `\cite` resolve
