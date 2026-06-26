<div align="center">

<h1>💎 Match-3 — Under Contract</h1>
<h3>A polished neon match-3 puzzle — built with GitPilot, one governed batch at a time.</h3>

<p><a href="https://gitpilot.ruslanmv.com"><b>GitPilot</b></a> generated <code>frontend/index.html</code> across <b>5 governed batches</b> — and <i>only</i> that file — with every step bound by a <a href="https://github.com/agent-matrix/matrix-builder">Matrix Builder</a> contract and validated by <code>mb check</code> <b>before</b> it could land.</p>

<p>
  <a href="https://ruslanmv.com/match-3-under-contract/"><img src="https://img.shields.io/badge/%E2%96%B6_PLAY_NOW-ff00d4?style=for-the-badge&amp;labelColor=07060f&amp;color=ff00d4" alt="Play now"></a>
  &nbsp;
  <a href="EVIDENCE.md"><img src="https://img.shields.io/badge/5_batches-all_approved_score_100-21e600?style=for-the-badge&amp;labelColor=07060f" alt="5 batches approved"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/built_with-GitPilot-D95C3D?style=flat-square&amp;labelColor=1C1C1F" alt="Built with GitPilot">
  <img src="https://img.shields.io/badge/contract-Matrix_Builder-ffb000?style=flat-square&amp;labelColor=1C1C1F" alt="Matrix Builder">
  <img src="https://img.shields.io/badge/validation-mb_check-21e600?style=flat-square&amp;labelColor=1C1C1F" alt="mb check">
  <img src="https://img.shields.io/badge/license-MIT-3ddc97?style=flat-square&amp;labelColor=1C1C1F" alt="MIT">
</p>

<img src="assets/screenshot.png" alt="Neon Match-3 — the real game running" width="380">

</div>

---

## 💎 [Play it now → ruslanmv.com/match-3-under-contract](https://ruslanmv.com/match-3-under-contract/)

One self-contained HTML file. No install, no build. **Mobile + desktop.**

**Swap** adjacent gems, using tap-tap or swipe, to line up **3+**. Chain **cascades** for combo multipliers. Hit the **target score** before you run out of **moves** to clear the level.

Features: 7 colour-and-shape gems, colourblind-friendly design, valid-swap-only logic, gravity + **cascades**, combo multipliers, particle bursts + screen-shake, **WebAudio** SFX with mute toggle, levels / moves / target score, high score via localStorage, start / level-complete / game-over screens, neon CRT styling, and fully responsive DPR-aware rendering.

---

## Built with GitPilot across 5 governed batches

This project was generated through a contract-first workflow.

Each batch followed the same loop:

`mb next` → `mb prompt --coder gitpilot` → `gitpilot generate` → `mb check` → immutable Matrix Commit

GitPilot handled the implementation work batch by batch, while Matrix Builder constrained the scope, verified the output, and blocked anything that failed validation.

| # | Batch         | What GitPilot added                                                                        | Size  | Matrix Commit     |
| - | ------------- | ------------------------------------------------------------------------------------------ | ----- | ----------------- |
| 1 | Foundation    | 8×8 board, 7 colour+shape gems, render loop, no initial matches                            | 12 KB | `mc-8200e9006db3` |
| 2 | Swap + match  | tap/swipe swap, valid-swap-only logic, 3+ run detection                                    | 24 KB | `mc-eb05dc6d6f40` |
| 3 | Resolve loop  | clear, **gravity**, refill, **cascades**, scoring + combos, reshuffle                      | 30 KB | `mc-c6326ada66b2` |
| 4 | Juice         | tween + fall animations, particles, screen-shake, **WebAudio**, mobile/DPR support         | 41 KB | `mc-ae0fc4388e80` |
| 5 | Meta + polish | levels, moves, target score, start/complete/game-over screens, **high score**, a11y polish | 56 KB | `mc-721814e1b8c7` |

```text
$ mb timeline
Match-3 Under Contract  v1.0.0
  Batch 01  Foundation                                  ✓ mc-8200e9006db3
  Batch 02  Swap and match detection                    ✓ mc-eb05dc6d6f40
  Batch 03  Clear, gravity, cascades, scoring           ✓ mc-c6326ada66b2
  Batch 04  Juice: animations, particles, sound, mobile ✓ mc-ae0fc4388e80
  Batch 05  Levels, moves, screens, high score, polish  ✓ mc-721814e1b8c7
```

Every batch finished with `MATRIX_STATUS: approved score=100` and **zero out-of-scope edits**. Full transcript in [`EVIDENCE.md`](EVIDENCE.md).

---

## The GitPilot loop

```bash
pip install agent-generator gitcopilot crewai

# Configure GitPilot with your preferred provider and model.
# Example:
export GITPILOT_PROVIDER=your-provider
export GITPILOT_MODEL=your-model
export GITPILOT_API_KEY=your-api-key

mb init "A neon Match-3 puzzle, single self-contained HTML file" --quality standard

for batch in foundation swap resolve juice meta; do
  mb next "$batch"
  mb prompt --coder gitpilot
  gitpilot generate -m "$(cat coder-prompts/gitpilot.md) + current file + batch spec" -o .
  mb check frontend/index.html
done
```

---

## What's in this repo

```text
match-3-under-contract/
├── frontend/index.html          ← the whole game, generated with GitPilot
├── EVIDENCE.md                  ← the 5-batch run: sizes, verdicts, commits
├── coder-prompts/gitpilot.md    ← the contract-bound GitPilot prompt
├── .gitpilotrules               ← repo guardrails read by GitPilot
├── .mb/                         ← the Matrix Bundle: blueprint + 5 batches + 5 commits
├── .github/workflows/contract.yml ← CI: re-runs `mb check`, then deploys to Pages
└── README.md
```

---

## Why this matters

This repository is not just a game demo. It is a small, reproducible example of **AI-assisted software generation under contract**.

GitPilot produced the implementation, but the work was governed by Matrix Builder:

* one planned batch at a time
* one allowed file target
* validation before commit
* immutable Matrix Commit evidence
* fail-closed checks with `mb check`

The result is a playable browser game with a traceable build history: five batches, one file, zero out-of-scope edits.

---

## Links

* 🚁 **GitPilot** → [gitpilot.ruslanmv.com](https://gitpilot.ruslanmv.com)
* 🧩 **Matrix Builder** → [agent-matrix/matrix-builder](https://github.com/agent-matrix/matrix-builder)
* ⚙️ **Engine + `mb` CLI** → [ruslanmv/agent-generator](https://github.com/ruslanmv/agent-generator)
* 🕹️ **Also:** [Pong](https://github.com/ruslanmv/pong-under-contract) · [Tetris](https://github.com/ruslanmv/tetris-under-contract) — under contract
* ✍️ **The tutorial** → [ruslanmv.com/blog/match-3-under-contract](https://ruslanmv.com/blog/match-3-under-contract/)

---

<div align="center"><sub>Five batches. One file. Zero out-of-scope edits. Built with <a href="https://gitpilot.ruslanmv.com">GitPilot</a> by <a href="https://ruslanmv.com">Ruslan Magana Vsevolodovna</a> · MIT licensed</sub></div>
