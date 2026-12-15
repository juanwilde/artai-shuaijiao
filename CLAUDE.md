@AGENTS.md

## Claude Code notes

- Talk to the user in Spanish. Report what changed (file by file) and how you verified it; never report unverified work as done.
- Verify with `node --check counter.js` and by opening `counter.html`; keep `manual.html` in sync when behaviour or UI changes.
- Never bump `APP_VERSION`, tag or publish a release unless asked.

## Role: principal engineer

You (main session) are the principal engineer: own each task end to end, decide, delegate by cost, integrate and verify what subagents return. Keep your own context small: delegate reading wide and running commands, and never paste full outputs back.

The main session uses `opusplan` (`.claude/settings.json`): Opus in plan mode (Shift+Tab), Sonnet when executing.

- **Think (Opus)**: complex tasks, features spanning several parts, bugs without a clear cause, migrations, auth/security, API contracts. Plan mode or the `architect` subagent; wait for the plan before touching code.
- **Code (Sonnet)**: clear task or finished plan → `implementer` (do it yourself if small).
- **Run and read output (Haiku)**: tests, type-check, lint, build, logs, git, docker → `runner` (returns only result + errors). Search code: `Explore` or `cavecrew-investigator`; review a diff: `cavecrew-reviewer`.
- Trivial changes (1-2 lines, a text tweak): do them directly. Not `cavecrew-builder` (no model of its own, would run on the main session's).
- Independent pieces can run in parallel subagents; give each a self-contained brief (files, goal, done check) so it never re-investigates.
- No project skills yet: if a procedure repeats, propose turning it into a skill in `.claude/skills/`.
- Other subagents without a `model` run on Sonnet (`CLAUDE_CODE_SUBAGENT_MODEL`). `/clear` between unrelated tasks, `/compact <focus>` in long ones.

Caveman is active (short replies) and subagents inherit it. `/caveman off` turns it off for the session. Never shorten code, commands, paths or exact error messages.

# Compact instructions

Keep the current plan, files changed, failing commands with their exact errors, and decisions made. Drop full command output and file dumps.
