# Evidence — Neon Match-3, built by an LLM across 5 governed batches

This records the actual run, so *"coded by Claude Opus 4.8, under a Matrix Builder contract"*
is verifiable rather than asserted.

## Environment

| | |
|---|---|
| Contract engine | `agent-generator` 0.2.0 (the `mb` CLI) |
| Coder driver | GitPilot (`gitcopilot`) — `gitpilot generate` |
| LLM provider / model | `claude` / **`claude-opus-4-8`** (Anthropic Claude Opus 4.8) |
| Endpoint | `https://api.anthropic.com/v1/messages` (`anthropic-version: 2023-06-01`) |

## The 5 batches

Each batch ran: `mb next` → `mb prompt --coder gitpilot` → `gitpilot generate` (Opus 4.8,
given the contract + the current file + the batch spec) → `mb check`. The allow-list for every
batch was **`frontend/index.html` only**; the model never wrote outside it.

| # | Batch | Result file | `mb check` | Matrix Commit |
|---|---|---|---|---|
| 1 | Foundation (8×8 board, 7 colour+shape gems, render, no initial matches) | 12,517 B | approved · 100 | `mc-8200e9006db3` |
| 2 | Swap + match detection (tap/swipe, valid-swap-only, 3+ runs) | 24,616 B | approved · 100 | `mc-eb05dc6d6f40` |
| 3 | Clear + gravity + refill + cascades + scoring/combos + reshuffle | 30,471 B | approved · 100 | `mc-c6326ada66b2` |
| 4 | Juice: tween/fall animations, particles, shake, WebAudio, mobile/DPR | 41,314 B | approved · 100 | `mc-ae0fc4388e80` |
| 5 | Levels/moves/target, start/complete/game-over, high score, a11y, credit | 56,398 B | approved · 100 | `mc-721814e1b8c7` |

```text
$ mb timeline
Match-3 Under Contract  v1.0.0
  Batch 01  Foundation                                  ✓ commit 001 mc-8200e9006db3
  Batch 02  Swap and match detection                    ✓ commit 002 mc-eb05dc6d6f40
  Batch 03  Clear, gravity, cascades, scoring           ✓ commit 003 mc-c6326ada66b2
  Batch 04  Juice: animations, particles, sound, mobile ✓ commit 004 mc-ae0fc4388e80
  Batch 05  Levels, moves, screens, high score, polish  ✓ commit 005 mc-721814e1b8c7
```

## A representative batch (Batch 3 — the resolve loop)

```text
$ export GITPILOT_PROVIDER=claude GITPILOT_CLAUDE_MODEL=claude-opus-4-8
$ export ANTHROPIC_API_KEY=sk-ant-…          # redacted, temporary, rotated after
$ mb next "Clear, gravity, cascades, scoring"
$ mb prompt --coder gitpilot
$ gitpilot generate -m "$(cat coder-prompts/gitpilot.md) + current file + batch spec" -o .
Provider: claude · Model: claude-opus-4-8
  Created: frontend/index.html (30470 bytes)
$ mb check frontend/index.html
MATRIX_STATUS: approved  score=100
  committed mc-c6326ada66b2
```

## Independent checks

- After **every** batch, the extracted `<script>` passed `node --check` (valid JavaScript) and
  the file ended with a complete `</html>`.
- Final headless-Chromium smoke test: **zero runtime errors**; the board renders, swaps resolve,
  cascades trigger combos, the HUD and screens work, the footer reads
  "coded by GitPilot - under a Matrix Builder contract".

## Tooling note

GitPilot's Anthropic provider needed an explicit `max_tokens` for these large single-file
generations; a configurable `GITPILOT_MAX_TOKENS` was added to `gitpilot/llm_provider.py`
(branch `fix/anthropic-max-tokens`). The Anthropic key used was temporary and has been rotated.
