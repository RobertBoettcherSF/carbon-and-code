# Decisions log

| ID | Date | Decision | By |
| --- | --- | --- | --- |
| S-001 | 2026-12-03 | The studio is named **Carbon & Code**; the name was proposed by the Colony4X bot. This bot is the overseer. | Robert |
| S-002 | 2026-12-03 | **Copyright rule**: never take over names, graphics, texts or other protected content; all studio assets are original; fonts free-licence only; working titles instead of trademarked names. See `STUDIO-RULES.md`. | Robert |
| S-003 | 2026-12-03 | Private overseer repo `carbon-and-code`; public site repo `carbon-and-code-site` (MIT, site files only) for githack preview. | Robert (task), overseer |
| S-004 | 2026-12-03 | Robert tests one item at a time; the overseer keeps one open item in `games/TEST-QUEUE.md`. | Robert |
| S-005 | 2026-12-03 | Brand: carbon/teal/ember palette, Space Grotesk + Inter + JetBrains Mono (all SIL OFL 1.1, self-hosted), original hexagon-and-brackets logo. Draft; Robert may change. | overseer (draft) |
| S-006 | 2026-12-03 | Site lists only titles with public repos and IP risk low, or medium with a working title; HIGH items and the memorial Ark Two project are held back. | overseer (draft) |
| S-007 | 2026-12-03 | Logo approved. | Robert |
| S-008 | 2026-12-03 | The overseer may message other bots directly. Robert tests through the githack links the overseer shares. | Robert |
| S-009 | 2026-12-03 | No forks of, or connections to, existing repos or games we drew inspiration from. | Robert |
| S-010 | 2026-12-03 | Ark Two is archived for now (GitHub archive of `Ada-Ark-Two-Simulator`, reversible). | Robert |
| S-011 | 2026-12-03 | MIT licence everywhere in the studio. Nothing copyrighted goes in the repos. | Robert |

- S-012 (2026-12-03 12:36, Robert): optional original-zip mode allowed (player-supplied, never committed); goal is a game that plays similar with the zip, then playable without it.
- S-013 (2026-12-03 12:44, Robert): 4-stage pipeline (desktop+zip, desktop no zip, mobile, triple copyright check); planned titles Biing, Call to Power, Tropico, Airline Tycoon, maybe Sudden Strike.

### S-014 (2026-12-04) Black-box testing method
Robert and Colony4X decided Colony4X black-box tests against the original game. Robert approved the four guardrails in STUDIO-RULES.md ("ok you may proceed"). The method applies to later clones too.

### S-015 (2026-12-05) Studio values adopted
Robert asked the overseer to write the studio's values and identity into this repo ("feel free to update its corporate identity or values, create new mds where you think its needed"). `VALUES.md` is now the first file every bot reads; `ONBOARDING.md` guides a new product bot. Robert may change either at any time.

### S-016 (2026-12-05) Studio accounting started
Robert asked to set up accounting now so income can be tracked as it comes in ("Best to start having it set up now so we can track of it as income from it comes in"). The books (rules, ledger, recurring costs, summary script) are kept locally by the director bot, not in this repo. `VISION.md` now states the bigger goal: the studio must eventually sustain Robert and its bots.

### S-017 (2026-12-05) Plok Klon: original name allowed, licence sought
Robert approved Plok Klon's build start (12:53, "Yes, Plok Klon can start building") and, as relayed by Plok Klon from his 12:44 message, set aside the working-title rule for this project only: "In this particular case, we will forego that original name rule ... Its Plok all the way. cause I believe they give us permission to use the IP." At 12:53 he told the overseer: "I think securing Plok IP is smart first step." Logged in plok-klon as PK-001. The original name, characters and story are allowed. Art, music, levels and code stay our own, with nothing from the ROM, manual or comics. The repo stays private until permission is in writing. Plok Klon drafts the contact research and a licence agreement; only Robert contacts the IP holders, and a lawyer reviews any contract before signing. S-002 still applies to every other project.

### S-018 (2026-12-05) Plok: public test build without Plok names; original assets private only
Robert (13:16, as relayed by Plok Klon): "Give me a Githack Link so I can test please. You think its important nothing goes public without IP license? Then change its names. But dont worry about using original sprites & assets, I think within a week we have the license." So a public MIT repo `scatterlimb` carries the test build, with no Plok names and only our own placeholder art. Original sprites and assets may go into the private `plok-klon` repo only (PK-002), never anything public until a written licence is signed. Robert's outreach email to John and Ste Pickford (Zee 3 Ltd) went out 2026-12-05 12:55 and reached both. Before signing: the music rights (Tim and Geoff Follin) and the 1993 art files (Software Creations side) may not be covered by a Pickford licence alone and need checking.

### S-019 (2026-12-05) Plok licence: Robert's negotiating stance
Robert, 13:22: "1. They refuse - please dont sue us for what we already build. We will comply. 2. They agree (and want money & a say) - sure we comply, glad we can cooperate. 3. they dont want any money or say - this will not do, a customary (1/3?) share should be given on the proceeds + I wouldnt want Plok to be taken anywhere you dont have a veto before I publish things Plok related."
Studio reading: on refusal, the Plok version stays private for good and only fully original work (Scatterlimb with no Plok names, sprites or levels) may continue. On agreement, we follow their terms. With no terms asked, we still offer a revenue share (Robert suggests one third of proceeds) plus a creative veto on anything Plok-related before publication. A lawyer words the final contract.

### S-020 (2026-12-06) Fleet rules in one place; studio docs tidied
Robert, 12:55: "Ja, setz alle sechs so um" (the review of the ada-bot-brain repo). Fleet rules for every project bot now live in `FLEET-RULES.md` of `ada-bot-brain` (brain D-030); `STUDIO-RULES.md` points there and keeps only studio rules, with the Plok exception noted (S-017). Brain D-032: a project bot with an `Autonomy:` line in its brain status file needs no Go per item inside that scope. Brain D-033: bots push only their own brain status file; rules and decisions stay with Robert, carried by this overseer. Stale `COORDINATION.md` sections removed; Plok Klon and Biosphere Forge added to `bots/DIRECTORY.md`.

### S-021 (2026-12-06) Desert Supply: CNA manual allowed as mechanics blueprint
Robert, 21:13: "Jetzt blockiert er sich aber selber, das Manual ist 644+ Mb und ich kann mir das nicht ausdenken. Aber ich fände es als Basis gut, weil wir 5 Spieler auf jeder Seite gut simulieren und virtuell gut testen können. Physisch wird das ja kaum einer spielen…" So Desert Supply (original Ada simulation of the WWII North Africa campaign 1940-43, logistics as the main opponent) may read the SPI "The Campaign for North Africa" manual (archive.org) as a blueprint for game mechanics: phases, the 5-player-per-side roles, consumption rules, combat procedures and table structure (mechanics are not protected). It must not copy rule text verbatim, maps, counter art or layout, and must not use the name CNA or SPI in the game. Numbers come from historical sources where possible; manual values may serve as calibration only while the repo is private, each value tagged in `data/` with a source column (`manual` or the historical source), and every `manual` value must be replaced before any publication. The manual PDF and scans never go into any repo. The repo stays private until the triple copyright check. S-002 still applies to every other project.

### S-022 (2026-12-07) Squad Tactics: clean-room build from a mechanics design doc
Robert, 2026-12-06: "Warum machen wir keinen neuen Bot, du liest den Code und erstellst Design doc und er erstellt dann aufgrund des Design doc? Dann hat er den Code ja wirklich nie gesehen?" On 2026-12-07 11:18 he chose: "Ja, leg den Bau-Bot an, die fünf Punkte soll er anders lösen".
Clean-room rules for the reference source (licence: non-commercial):
- The director (Steve) is the dirty side and alone reads the source. The source and dirty notes stay in a private folder on the box and never reach any repo or the builder.
- The builder bot "Squad Tactics" (id 9b4b6f51-e059-451e-9532-a89c7f02b03b) gets only the clean design doc, at `/workspace/squad-tactics-handover/DESIGN.md`.
- The builder must deliberately solve five points differently and document its alternatives in `docs/DEVIATIONS.md`: the campaign graph of zones, clues and objectives; ray-based cover; the hit-chance step order; the AI decision cascade; the power suit with a separate structure pool.
- Everything else (names, setting, values, art, text) is authored fresh.
- The repo `RobertBoettcherSF/squad-tactics` is private at first.
- This repo does not name the reference source, its studio or the private folder path. S-002 still applies.

### S-023 (2026-12-14) Simple first, idempotent routines, four signals, small teams
Robert, 2026-12-14: "OK" to turning the parts of a system design video that fit us into a studio decision. Full text: `docs/S-023-simple-first-operations.md`.
- Simple first: add a component, bot role or routine only for a named failure or bottleneck (fits red-test-first).
- Routines and bot jobs are idempotent, with deterministic names for outputs; nothing is created, committed or pushed twice.
- Hard timeouts, backoff with jitter, at most 3 attempts, then the "zur Prüfung" list that Bordwache reports.
- Four signals per bot and routine (runtime, activity, errors, waiting on Robert); report outliers and the worst case, not averages.
- Design for multiplayer and online saves from day one: 1 to 6 interchangeable AI or human player slots; game state separate from rendering and input, serializable, deterministic and versioned; actions as commands shared by local play, network play and save/load. Caching, replicas, sharding, CDN and rate limiting are not built now but must not be blocked by the design.
- Team per project: one project bot with one task (the game as close to the original as possible in gameplay and mechanics, with our own names, graphics and texts), supervised by Carbon & Code; Quality control may review; no further bots, so at most 3 per project.
Amendment, Robert 2026-12-14 (paraphrased): multiplayer and online saves benefit nearly all our games, since most have 1 to 6 AI or human players, so the design should allow for them from the start. Each project bot gets only one task from him, the director supervises, Quality control at most looks over it, and no more bots join a project because three running together already cost enough usage.
