@AGENTS.md

## Claude Code notes

- Talk to the user in Spanish. Report what changed (file by file) and how you verified it; never report unverified work as done.
- Verify with `node --check counter.js` and by opening `counter.html`; keep `manual.html` in sync when behaviour or UI changes.
- Never bump `APP_VERSION`, tag or publish a release unless asked.
