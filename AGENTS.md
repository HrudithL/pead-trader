# AGENTS.md

This file is the shared memory for every AI tool working in this repo — Claude Code,
Codex, and any other agent that reads `AGENTS.md`. Keep it in git, at the repo root,
so every clone, branch, and `git worktree` checkout sees the same instructions. Don't
fork a separate copy per tool; if a tool needs its own entrypoint (e.g. Claude Code's
`CLAUDE.md`), make that entrypoint a one-line pointer to this file instead of
duplicating content.

## Worktrees

When working on multiple tasks in parallel, use `git worktree add` rather than
juggling branches in one checkout. Since this file is tracked in git, every worktree
gets an identical copy automatically — no extra setup needed per worktree. Convention:
worktrees live as sibling directories, e.g. `../<repo>-worktrees/<task-slug>`.

## Project-specific notes

- **What it is:** post-earnings-announcement drift (PEAD) research on WRDS (IBES/CRSP/Compustat) and OptionMetrics data, 1996-2013: equity long/short books, an options book, blends of the two, and a paper-trading engine.
- **Framework:** one strategy = one file under `pead/strategies/{equity,options,portfolio}/`, auto-registered. Engines are in `pead/engines/`, data and metrics in `pead/core/`, reports in `pead/reporting/`, live trading in `pead/live/`. `pead/research/` is an archive; nothing imports from it.
- **Commands:** `python -m pead list | run <name|class|family:x> | compare | portfolio | live`, and `python -m pytest tests -q`. Results go to `results/<strategy>/`; the leaderboard is `results/leaderboard.md`.
- **Environment:** results reproduce only under the default Python 3.12 / pandas 3. Raw data is a real copy (no links) with its master on `D:`; `data/` holds small tracked files and big derived data is git-ignored.
- **Read first:** `docs/REPO_MAP.md`, then `docs/FIXES.md`. Four methodology defects were fixed (leverage cap, decile look-ahead, option mid fills, full-sample holding periods), so older numbers are overstated. They are kept as `*_legacy` / `*_prefix_fix` and must not be quoted as current.
- **Current best:** `steady_drift_plus` (long-only, no borrowing, no look-ahead; see `docs/STEADY_DRIFT.md`). Open items are in `docs/ROADMAP.md`.
- **Caveats:** short-borrow fees, financing and market impact are not modeled. Strategy constants are partly in-sample. `validated` means the engine reproduces the original script, not that the strategy has an edge.
