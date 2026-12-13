# AGENTS.md

**Artai Shuai Jiao** (`artai-shuaijiao`, formerly "Contador Kung Fu" / `artai-counter`): digital scoreboard and timer for Shuai Jiao (Chinese wrestling) bouts, used by referees/timekeepers of the Federación Galega de Kung Fu and projected on large screens at live competitions. UI is in Spanish (Galicia).

Static single-page app: `counter.html` (all markup and modals), `counter.css` (all styles), `counter.js` (all logic, state in module-level variables at the top). No backend, no build step, no package manager, no frameworks.

## Running and testing

- Open `counter.html` directly in the browser (that is how end users run it, from `file://`). For automated checks, `.claude/launch.json` serves the repo on `http://localhost:8765` (`python3 -m http.server 8765`).
- No test suite. After a change, check by hand or with Playwright: keyboard shortcuts, state surviving a page refresh, the combat/rest auto-switch and match end, the .xlsx export, and the layout at several widths (480px up to 2200px+, it runs on projectors).

## Hard constraints

- Vanilla HTML/CSS/JS (ES6+) only: no frameworks, build tools, bundlers, transpilers or CDN dependencies. The app must work offline and on Windows by double-clicking `counter.html` in Chrome/Edge, with no installs.
- Keep the flat file layout (one HTML, one CSS, one JS, `images/`); don't add `src/`/`assets/` unless asked.
- All user-facing text is Spanish. `manual.html` is the end-user manual (Spanish): keep it in sync when behaviour or UI changes.
- Only two `localStorage` keys exist and must stay: `kungfuCounter` (current match) and `matchHistory` (array of past matches). Don't add others (e.g. the update-banner dismissal is deliberately not persisted). Keep loading backward compatible with existing saved data.
- Keyboard shortcuts are critical for live operation; don't change or remove them.
- There is a single reset (save to history + reset counter). Don't reintroduce timer-only or hard-reset buttons unless asked.
- Export is .xlsx, not CSV, written without libraries (no SheetJS).
- Don't bump `APP_VERSION` by hand (see Distribution).
- Git identity for this repo is the personal account (`juanwilde`, personal email, SSH key `~/.ssh/personal` on `github.com`; the alias `github-personal` only exists on the work Mac), never the work account.

## Domain rules

- Two competitors: Blue (`AZUL`, left) and Red (`ROJO`, right).
- Points +1 / +3; penalties -1 / -3 (scores never go below 0).
- A warning (W) adds 1 point to the **opponent**; removing a warning removes that point from the opponent.
- Every scoring action is recorded as a timestamped event (`recordScoreEvent`) so history/export can show a timeline.
- Timer: default round 3 min, rest 1 min (configurable by clicking the timer display). At 0:00 it beeps (Web Audio oscillator, no audio files) and switches between `Asalto X/Y` (black background) and `DESCANSO · Asalto X/Y` (orange). `setInterval` at 1000 ms is precise enough.
- Match end: always after round 2 (`MAX_ROUNDS`), with no rest after it. The timer stops at 0:00, `matchFinished = true`, Play/Pause are disabled (grey) and Space does nothing until reset (`isLastRound()`, `finishMatch()`, `updateModeDisplay()`). If tied, the label shows `EMPATE · DECISIÓN DEL JUEZ` until the judge adds the deciding point, then `FIN DEL COMBATE`.
- Sanda was removed. Old history entries may have `combatMode: 'sanda'` (or none) and keep showing/exporting their label; new entries use `COMBAT_MODE = 'shuaijiao'`.

## Keyboard shortcuts

| Blue | Red | Action |
|------|-----|--------|
| `Q` | `U` | +1 |
| `W` | `I` | +3 |
| `E` | `O` | Warning |
| `A` | `J` | -1 |
| `S` | `K` | -3 |
| `D` | `L` | -Warning |

- `Space`: start/pause timer. `Escape`: open the save-and-reset modal.
- While any modal is open, all shortcuts are disabled and `Escape` closes it.
- Editable fields call `e.stopPropagation()` on keydown so typing doesn't trigger shortcuts; do the same for any new input.

## UI and behaviour

- Header: federation logo (click to upload, `FileReader.readAsDataURL()`, stored as base64 in state) and federation name. Competitor names, weight class (e.g. `-65kg`), category and logo text are `contenteditable`.
- Center: timer, mode label, circular Play/Pause/Reset buttons with inline SVG icons inside a dark pill (`rgba(0,0,0,0.25)`). Reset is green (`#4CAF50`, `.reset-all-btn`).
- Reset (button or `Escape`) opens `#saveAndResetModal`; confirming (`confirmSaveAndReset()` → `saveCombatData()`) saves the match to history and zeroes scores, penalties, names, timer and round, keeping weight/category/logo/timer settings. This supports the tournament flow: set those once, then per match enter names, run it, reset.
- History: empty matches (timer never started, no points/warnings) are not saved; `currentMatchId` prevents saving the same match twice. Floating `#historyBtn` opens `#historyModal` (list, .xlsx download, clear history, app version in `#appVersion`).
- Excel export: `downloadHistoryXLSX()` → `historial_combates_YYYY-MM-DD.xlsx`, built in-browser by `buildXlsx()` + store-only `createZip()` + `crc32()`. Bold, frozen header row with autofilter; scores are numeric cells; includes `Modalidad`, `Ganador`, `Duración Combate`, `Cronología Puntos Azul/Rojo`.
- State auto-saves every 2 s (`setInterval(saveState, 2000)`), including `timeRemaining`, `roundsCompleted`, `matchFinished`, `scoreEvents` and match start/end times, so a refresh mid-bout resumes where it was. When adding state, add it to both `saveState()` and `loadState()` (guarding `!== undefined` for old saves).

## Code conventions

- Modals: `<div class="modal-overlay" id="...">` with `.modal-content` / `.modal-buttons`; toggled with the `.active` class; close on outside click via `e.target === this`. `.modal-top` stacks one above another modal.
- Destructive actions and alerts use in-page modals (`#confirmClearHistoryModal`, `#alertModal`), not `confirm()`/`alert()`.
- `id` for JS targeting, `class` for styling. `const`/`let`, template literals.
- CSS: `rem` units with the root font-size scaled by media queries (10px at ≤480px up to 24px at 2200px+); breakpoints 480, 768, 1200, 1400, 1800, 2200px. Flexbox for layout, Grid for history details. Colors: Blue `#0000CC` (border `#000080`), Red `#CC0000` (border `#8B0000`), rest orange `#FF8800`, background `linear-gradient(135deg, #0a1929 0%, #1a3a52 50%, #0a1929 100%)`. Avoid `!important`.
- Keep visible focus/hover/active feedback on buttons; add `aria-label` to new icon-only controls.

## Distribution and updates

Full release steps for the user are in `PUBLICAR.md` (Spanish).

- Users get a `.zip`; on start-up `checkForUpdates()` fetches `version.json` from raw.githubusercontent (CORS `*`, works from `file://`). If newer, `#updateBanner` (bottom-left) links to `releases/latest/download/artai-shuaijiao.zip`. Errors/offline are ignored silently.
- `APP_VERSION` (top of `counter.js`) is the single source of the version. The release Action bumps it together with the `?v=` query strings in `counter.html`.
- Release: GitHub Action `.github/workflows/release.yml` (manual, on `main`, inputs `version` + `notes`) → `.github/release/build.sh` (bump + zip into git-ignored `dist/`) → writes `version.json` → commit + tag on `main` → `gh release create`. Uses `github.token`, no secrets.
- The public repo `juanwilde/artai-shuaijiao` (renamed from `artai-counter`) hosts `version.json` on `main` and the Releases.
- Rename compatibility: installs ≤ 1.4.x poll `raw.githubusercontent.com/juanwilde/artai-counter/...` and download `.../artai-counter/releases/latest/download/artai-counter.zip`. GitHub redirects the old repo, and `build.sh` + `release.yml` also attach a copy named `artai-counter.zip` to every Release. Keep that copy while 1.4.x installs exist, and never create a new repo named `artai-counter`.
- Moving from the old `artai-counter/` folder keeps history: Chrome/Edge share one localStorage origin for all `file://` pages.
- Zip (`artai-shuaijiao.zip`, folder `artai-shuaijiao/`): `counter.html`, `counter.css`, `counter.js`, `manual.html`, `crear-acceso-directo.bat`, `images/logo_fed.png`, `images/logo_artai.ico`, `images/manual/`, `LEEME.txt` (from `.github/release/LEEME.txt`). Update `build.sh` if shipped files change.
- `crear-acceso-directo.bat` (Windows, CRLF via `.gitattributes`) creates the Desktop shortcut "Artai Shuai Jiao" → `counter.html` with icon `images/logo_artai.ico` (PowerShell + `WScript.Shell`, same approach as `artai-competicion`). `images/logo_artai.jpg`/`.ico` are copies of `artai-competicion/img/`; regenerate the .ico with `sips -s format ico --resampleWidth 256 images/logo_artai.jpg --out images/logo_artai.ico`.
- Manual screenshots in `images/manual/` are 1600×900 captures (full screens .jpg, details .png), regenerated with `.github/manual/capture.js` (instructions in its header; needs the app on :8765).
- `CHANGES.md` is the changelog (Spanish).
