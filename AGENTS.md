# Agent instructions: task_tracker

Single source of truth for every AI agent (Claude Code, Codex, Gemini CLI, Copilot, Cursor, ...). `CLAUDE.md` and `GEMINI.md` only point here; edit rules in this file.

## Project

PHP + MySQL task and time tracker (hours, travel and parking costs per employee and customer). UI text is Dutch.

## Rules

- Owner is Pooyan. Reply to him in Persian, short and plain. Keep code, identifiers and tool/command names in their original form.
- Read `README.md` before non-trivial work. Do not invent structure that the repo does not show.
- Never commit secrets, tokens, keys, `.env` files or customer data.
- Work on your own branch; push to `main` only when Pooyan says so.
- Run the repo's tests/checks (if any) before pushing.
- Before stopping, state what you changed, which checks you ran and what is still open (final reply and commit message).
- Related repos and shared conventions: `pooyan6/pooyan-knowledge`, `vault/40_Procedures/agent-bestanden.md`.
