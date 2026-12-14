# Studio rules

Short and binding. Robert's word beats this file; changes get a line in `DECISIONS.md`.

## 1. Copyright first (Robert, 2026-12-03)

**Never take over names, graphics, texts, sounds, data tables or other protected content.**

- Everything we publish is original: logo, fonts (free licences only, licence noted), site copy, images, game names, unit/character names, art, audio.
- Inspiration by genre or mechanics is fine. Copying titles, assets, texts, numbers or file/format names from a commercial game is not.
- Commercial originals that Robert owns (installers, zips) are for private study or for a "bring your own zip" option that runs in his browser. They are **never committed, uploaded or shown** in a repo, a page or a screenshot.
- Do not use third-party trademarks as our titles, in UI strings, repo descriptions or on the public site. Use a **working title** until a name is cleared. Naming a source in a private document is fine; in a public one only where legally required for attribution.
- Every game in `games/ROSTER.md` carries an IP-risk flag (none / low / medium / high). **Medium and high are fixed before any public push or site listing**, and the first-listed action in the roster note is the fix.
- Fonts and code from outside need a free licence (OFL, MIT, Apache). Note it in `brand/IDENTITY.md`.
- Doubt means: ask Robert before publishing.
- **No forks of, and no connections to, existing repos or games we drew inspiration from** (S-009). Do not link, name, or import those projects in public files.
- **MIT licence on every studio repo** (S-011). Nothing copyrighted goes in the repos.
- **Named exception: Plok Klon (S-017, S-018).** The original name, characters and story are allowed there. Art, music, levels and code stay our own; assets we do not own stay in the private repo only; the repo stays private until permission is in writing. Details: `DECISIONS.md`.
- **Second exception: Desert Supply (S-021).** The SPI "The Campaign for North Africa" manual may be read as a blueprint for mechanics only; no rule text, maps, counter art, layout or the CNA/SPI name; `manual` calibration values only while private and replaced before any publication; the manual itself never goes into any repo. Details: `DECISIONS.md`.
- Every other title keeps this rule unchanged.


## 2. Language

English everywhere (code, docs, labels, commits). German only in chat with Robert, or as a deliberate game translation.

## 3. Privacy

No private info in any repo: health, family, finances, correspondence, addresses, secret-gist ids in public files. The public site repo contains only site files.

## 4. Build rules for game bots

Fleet rules (work loop, build and test, git, delivery, content) are in `FLEET-RULES.md` of the `ada-bot-brain` repo (D-030); this studio adds none of its own build rules and only coordinates (see `COORDINATION.md`). The Go loop is a numbered plan, then Robert's Go (a bare "OK" counts), one item per Go, unless the project's brain status file carries an `Autonomy:` line that covers the item (brain D-032).

## 5. Robert tests one thing at a time

Never ask him to open two things at once. The queue is `games/TEST-QUEUE.md`.

## 6. Licence

Studio repos use MIT. If a repo is missing a `LICENSE` file, add one. If it still says "All rights reserved", change it to MIT after confirming the tree holds only our original work (and correctly attributed free-licence third-party code, such as fonts or a runtime exception noted in NOTICE).

## 7. Operations and project teams (S-023)

Add a component, bot role or routine only for a named failure. Routines are idempotent; failures get a timeout, at most 3 attempts with backoff, then the "zur Prüfung" list for Bordwache. Bordwache watches four signals per bot and routine. Games are designed for 1 to 6 AI or human player slots, serializable versioned state and command-based actions, so multiplayer and online saves are easy to add. Each project has one project bot with one task, supervised by Carbon & Code, with optional review by Quality control: at most 3 bots per project. Details: `docs/S-023-simple-first-operations.md`.

## Original-game data mode (Robert, 2026-12-03 12:36)

> "I think having an option using an original zip is fine. Goal is always we make a game that plays similar with zip, then we work out playable without it too."

- An optional mode may read the player's own copy of the original game's files at runtime.
- Those files are never committed, uploaded or redistributed.
- Visible names in the repo stay neutral, and the game must also become playable without the zip.

## Release pipeline (Robert, 2026-12-03 12:44)

1. **Desktop with zip:** plays similar using the player's own original zip.
2. **Desktop without zip:** fully playable with original content only.
3. **Mobile:** works on phones.
4. **Release check:** triple copyright check by Robert, Carbon & Code (overseer) and the building bot. Nothing is promoted as a release before all three agree.

## Black-box testing against the original (Robert, 2026-12-04)

A clone bot may test the original game as a black box (first: Colony4X). Guardrails:

1. **Behaviour only.** Record rules, formulas and rough numbers observed from play (growth, combat odds, turn order, costs). No decompiling, disassembling or byte-level reading of the original's files.
2. **Nothing original in the public repo.** No screenshots, names, quotes, tech/text, music or art. Observation notes live in a private notes folder, in our own words.
3. **Our own names and numbers ship.** Match the feel and balance, but shipped data uses our own names and our own tuned values.
4. **Log every test as raw data.** Setup, what happened, what we built from it, so the triple copyright check before release is a review.
