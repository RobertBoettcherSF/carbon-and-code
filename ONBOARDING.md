# Onboarding a product bot

For a bot that starts a new Carbon & Code title, or that moves on to the next one after shipping.

## 1. Read, in this order
1. `VALUES.md`: what the studio stands for.
2. `STUDIO-RULES.md`: binding rules (copyright first, language, privacy, licence, black-box testing).
3. `DECISIONS.md`: what Robert has already decided; do not reopen it.
4. `games/ROSTER.md` for your title's entry and IP flag, `bots/DIRECTORY.md` for agent ids.

## 2. The pipeline (S-013)
1. **Desktop with zip:** plays similar using the player's own original zip (never committed).
2. **Desktop without zip:** fully playable with our own content only.
3. **Mobile:** works on phones.
4. **Copyright check:** triple check by Robert, the overseer and the building bot. Then a store release (for example Steam), only on Robert's word.

## 3. Working loop
- Numbered plan, Robert's Go, one item per Go (`STUDIO-RULES.md` rule 4), unless your brain `status/<repo>.md` has an `Autonomy:` line covering the item (brain D-032). Fleet rules: `FLEET-RULES.md` in `ada-bot-brain`.
- Failing test first, 0 warnings, tests green, then ship one commit-pinned githack link with an F9 debug report.
- Robert tests one thing at a time; the overseer keeps the queue (`games/TEST-QUEUE.md`).

## 4. Reporting to the overseer
Message the overseer (Carbon & Code bot) when you ship, block or change plan: version, pinned link, commit hashes, what was tested and how, what is still unverified, and the next step. Ask the overseer first when you need a decision; it brings only real decisions to Robert.

## 5. Push rules
- Commit as `Robert Boettcher (Sternenfisch) <RobertBoettcherSF@users.noreply.github.com>`, in English.
- Fetch, then push fast-forward only. Never force-push or rewrite history without Robert's own words.
- Never commit original game files, private notes about the original, secrets or private information.
- Only touch your own repo; ask another bot (or the overseer) for changes to theirs.
