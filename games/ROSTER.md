# Games roster

Compiled 2026-12-03, updated later the same day by the overseer from the bots' own transcripts and the GitHub repos of `RobertBoettcherSF`. All links below returned HTTP 200 on 2026-12-03 (curl). Dates are the last GitHub push (UTC day) or, for gist-only titles, the bot's last release message. "Bot" means the Grok Bot that owns the title; agent ids are in `bots/DIRECTORY.md`.

**IP risk legend** (rule 1 in `STUDIO-RULES.md`): none, low, **MEDIUM** or **HIGH**. Medium and high mean the title, assets or content look derived from protected IP. They are fixed before a public listing. The site lists only titles that are low or lower, or medium with a working title and a clean public repo.

## Compact table

| Title (working title on site) | Bot | State | Link |
| --- | --- | --- | --- |
| Colony4X | Colony4X | playable, `ac/` v0.21.1 | [play](https://robertboettchersf.github.io/colony4x/ac/) |
| Megacorp Simulator | Megacorp Simulator | playable, v0.30.0 | [play](https://raw.githack.com/RobertBoettcherSF/Megacorp-Simulator/3a961d112e88869739e89d8d8bae54d007bf6710/web/index.html) |
| Hood Simulator → "Saint Volstead" | Hood Simulator | playable, v0.8.0 | [play](https://rawcdn.githack.com/RobertBoettcherSF/ADA-Hood-Simulator/446106c59353eba892551d271fa2b8e97ca2548d/dist/index.html) |
| Dispatch Desk | Der Planer Klon | design draft, no code | [repo](https://github.com/RobertBoettcherSF/Dispatch-Desk) |
| Pac Man clone → "Hunter Swarm" | Pac Man clone | playable, v0.8 | [play](https://robertboettchersf.github.io/hunter-swarm/) |
| Ada Chess | Chess Engine | live, feature freeze v0.11 | [play](https://robertboettchersf.github.io/ada-chess/) |
| Ada Go | Go Engine | live, v0.6 | [play](https://robertboettchersf.github.io/ada-go/) |
| Snake Clone → "Coil" | Snake Clone | live, v1.2 (SPARK Silver) | [play](https://robertboettchersf.github.io/snake-clone/) |
| RainPocket | Zainer | live, v0.4 | [play](https://robertboettchersf.github.io/rainpocket/) |
| AI Island | Arxiv Repo | live | [play](https://robertboettchersf.github.io/ai-island/) |
| Reckoning | Reckoning bot | playable v0.54 (secret gist) | link held by the bot; not repeated here |
| Roguelike Jungle | Roguelike Jungle | playable (secret gist) | link held by the bot; not repeated here |
| Liftoff Lab | Liftoff Lab | playable v0.5.0 (secret gist) | link held by the bot; not repeated here |
| Ark Two walk-through | Blender Ark Two Project (+ Blender for the model) | in progress, v008.x | [walk](https://raw.githack.com/RobertBoettcherSF/Ada-Ark-Two-Simulator/9e6a6eac23ea74c0ca260e20877d91483859ab96/web/index.html) |
| Rogue Engine | Roberts Diary | engine, terminal only | [repo](https://github.com/RobertBoettcherSF/rogue_engine) |
| Poncelet engine | Poncelet Game Engine (+ Game Engine Project) | design draft 0.10, no engine code | [repo](https://github.com/RobertBoettcherSF/poncelet) |
| The Smallholding | Smallholding | design questions open, repo not created | none |
| Sim Earth Clone → needs an original working title | Sim Earth Clone | **planning**, scope pending, no repo | none |
| Sim Ant Clone → needs an original working title | Sim Ant Clone | **planning**, unassigned, no repo | none |
| Drone trainer (idea) | Drone Tactic Software Repo | idea only | none |
| ADA-Megacorp-Simulator (older repo) | Megacorp Simulator | superseded by Megacorp-Simulator | [web](https://rawcdn.githack.com/RobertBoettcherSF/ADA-Megacorp-Simulator/8ed2f3e69664d7b06367fa8ba9a6f541a62aa100/web/index.html) |

## Entries

Fields: repo, playable link (checked), tech, state, last activity, IP risk.

### Colony4X, bot Colony4X (`b4559e01-ae91-4436-8d5c-3bb832da4e29`)
- Repo: https://github.com/RobertBoettcherSF/colony4x (public; README says MIT, GitHub shows no licence file)
- Play: Pages https://robertboettchersf.github.io/colony4x/ (v0.9 plain JS, kept as oracle) and https://robertboettchersf.github.io/colony4x/ac/ ; pinned `ac/`: https://rawcdn.githack.com/RobertBoettcherSF/colony4x/2f7fa54003bd849cf6ee2c556db2336f5a529dfe/ac/index.html
- Tech: `ac/` is Plain Ada (SPARK-ready) to WASM, JS host draws; root is HTML/JS.
- State: `ac/` v0.21.1 (build 2026-12-03 11:50 Berlin): map, first turn, in-game console, original teams and music. Last push 2026-12-03.
- **IP risk: MEDIUM.** `ac/` recreates a classic commercial 4X step by step, and its design docs name it and an AGPL reimplementation. Clean mode uses original names, art and quotes; "zip mode" reads Robert's own installation in the browser (never committed). Fix: keep every shipped string/asset original, keep the original title and faction names out of public text where not legally needed, never ship zip-derived data, and give the repo a licence file.

### Megacorp Simulator, bot Megacorp Simulator (`60d93cfa-eccb-477d-b060-4456ab5903d4`)
- Repo: https://github.com/RobertBoettcherSF/Megacorp-Simulator (public, MIT)
- Play: https://raw.githack.com/RobertBoettcherSF/Megacorp-Simulator/3a961d112e88869739e89d8d8bae54d007bf6710/web/index.html (the README also gives a `master` link)
- Tech: Ada 2012 to WASM (AdaWebPack 22.1.0), JS draws; generated cities, seeds 42/7/100.
- State: v0.30.0, merged PR #21, left menu column, F9 report; first-run tip overlaps the title menu; header showed "engine: trace" in headless Chrome (check that the wasm loads). Last push 2026-12-03.
- **IP risk: MEDIUM.** Tactical cyberpunk megacorp game in the spirit of a classic commercial title; the README offers an optional "Pick Syndicate zip" import (user's own zip, never uploaded). Fix: drop the trademark name from README/UI text, confirm no original names, maps or sprites remain.

### ADA-Megacorp-Simulator (older repo), bot Megacorp Simulator
- Repo: https://github.com/RobertBoettcherSF/ADA-Megacorp-Simulator — **made private 2026-12-03** (reversible). MIT on the current tree; older commits still hold an imported game tree, which is why it left public view. Last push 2026-11-10.
- The GitHub homepage had pointed at a third-party project; that homepage field was cleared when the repo was made private. The description no longer names that project.
- Githack URLs for this repo still returned HTTP 200 immediately after the change (likely cache) and should be treated as retired. GitHub itself already returns 404 to anonymous visitors. Do not share or list play links.
- **IP risk: HIGH (contained).** History is unchanged; the repo is private so that history is no longer public. Do not make it public again without rewriting or dropping that history.

### Hood Simulator, bot Hood Simulator (`d9c46be0-bde6-40e6-bd29-a0a3bfefa02e`)
- Repos: https://github.com/RobertBoettcherSF/ADA-Hood-Simulator (public, MIT, Ada port); https://github.com/RobertBoettcherSF/Hood-Simulator (public, TypeScript reference); `ADA-Hood-Simulator-Assets` (private art and audio).
- Play: https://rawcdn.githack.com/RobertBoettcherSF/ADA-Hood-Simulator/446106c59353eba892551d271fa2b8e97ca2548d/dist/index.html
- Tech: simulation in Plain Ada 2022 to WASM; TypeScript + Three.js view over an integer-only interface.
- State: v0.8.0, Prohibition-era gang strategy set in the invented city "Saint Volstead, 1932". Last push 2026-11-30.
- **IP risk: MEDIUM (verify).** The bot's own notes say it used "the zip's names and values under neutral names". Confirm that no names, tables or texts of a commercial game's data survive; keep art original. Working title on the site: "Saint Volstead".

### Dispatch Desk, bot Der Planer Klon (`db5699bf-5e36-4020-999d-3524178845d4`)
- Repo: https://github.com/RobertBoettcherSF/Dispatch-Desk (public, MIT). No play link: design doc and README only. Last push 2026-12-03.
- Tech (planned): Plain Ada to WASM, en-GB/de/es/fr, 23 small steps.
- State: design draft; invented region "Veldmark", firm "Kestrel Freight"; 10 open questions await Robert's Go.
- **IP risk: MEDIUM (managed).** Clean-room remake of mechanics of a commercial German freight-forwarding game. The bot keeps the original installer private and verified that the original title, publisher and file names are absent. Fix: keep names, texts, numbers and graphics original; keep the installer out of every repo.

### Hunter Swarm (bot name "Pac Man clone"), bot Pac Man clone (`143cd608-7d9c-4721-91e7-955b8b5f4d45`)
- Repo: https://github.com/RobertBoettcherSF/hunter-swarm (public, MIT). Play: https://robertboettchersf.github.io/hunter-swarm/ ; pinned v0.8: https://rawcdn.githack.com/RobertBoettcherSF/hunter-swarm/106e687f9acaa8459c4455e48c878f09f30a7c05/docs/index.html
- Tech: Plain Ada core (one eater vs a four-ghost team) to WASM. State: v0.8 (2026-11-25 build), self-playing/Auto reports. Last push 2026-11-30.
- **IP risk: MEDIUM-LOW.** Maze chase with pellets, power pellets and four hunters is the classic arcade formula. Keep maze layout, characters, sounds and look original, never use the arcade title in public text, and keep the bot name internal.

### Ada Chess, bot Chess Engine (`0142826a-eb0d-426a-a41a-3f7827dc20b6`)
- Repo: https://github.com/RobertBoettcherSF/ada-chess (public, MIT). Play: https://robertboettchersf.github.io/ada-chess/
- Tech: chess engine in Plain Ada to WASM, JS draws. State: v0.11, feature freeze. Last push 2026-11-30.
- **IP risk: low.** Chess rules are free. The repo description says "Fritz-style browser UI": drop that trademark from the description.

### Ada Go, bot Go Engine (`72bbb86d-cc56-4557-9e20-3de56cc7c0a5`)
- Repo: https://github.com/RobertBoettcherSF/ada-go (public, MIT). Play: https://robertboettchersf.github.io/ada-go/
- Tech: Go (baduk/weiqi) engine in Plain Ada to WASM; same method as chess. State: v0.6, 9x9 first, 19x19 planned. Last push 2026-11-30. **IP risk: low.**

### Coil (repo `snake-clone`), bot Snake Clone (`e45de006-03b2-4613-8847-b3f84e7bc6b4`)
- Repo: https://github.com/RobertBoettcherSF/snake-clone (public, MIT). Play: https://robertboettchersf.github.io/snake-clone/
- Tech: Plain Ada/SPARK (Silver, 1 unproved check) to WASM. State: v1.2, 23x11 board. Last push 2026-11-28. **IP risk: low** (generic genre; use original look and sounds).

### RainPocket, bot Zainer (`b2786776-ea77-46f8-be3d-4eea5328ed63`)
- Repo: https://github.com/RobertBoettcherSF/rainpocket (public, MIT). Play: https://robertboettchersf.github.io/rainpocket/
- Tech: Ada core to WASM, three.js draws. State: v0.4, a zaï-pit drill simulation, more simulator than game. Last push 2026-11-30. **IP risk: low.** The repo description names a third-party product it was inspired by; fine as attribution, keep it out of marketing copy.

### AI Island, bot Arxiv Repo (`48033420-90c3-42c4-aa33-e2fdb5308515`)
- Repo: https://github.com/RobertBoettcherSF/ai-island (public, MIT). Play: https://robertboettchersf.github.io/ai-island/
- Tech: small island world in Plain Ada, played by command line or browser (made for AI agents). Last push 2026-11-30. **IP risk: low.**

### Reckoning, owned by the Reckoning bot (`4a75d0b8-12c6-4c29-a302-cde9e466a453`; a second agent "Reckoning" `4a2d592f-c2a5-4c1a-ab56-625fd81c9382` is the chat room)
- No GitHub repo: secret gist, served via githack. Play: link held by the bot (secret id: never put in public files).
- Tech: Plain Ada to WASM, one self-contained HTML file, runs on Robert's iPhone. State: v0.54 (build 2026-11-04); Venus/Earth setting; source of the integer host ABI and the 200-seed batch used as acceptance test for the engine. Last release 2026-11-04.
- **IP risk: MEDIUM-HIGH (verify).** Built in the style of an existing open-source roguelike; the bot's former name and some release notes used the original's abbreviation. The original is a community game under CC-BY-SA. Fix: confirm no names, item/monster data, tilesets or text were taken; rename the bot-facing title to "Reckoning" only; if anything was taken, replace it or attribute under the right licence.

### Roguelike Jungle, bot Roguelike Jungle (`aff87bf9-bcdf-4f64-9141-a2d78853eab3`)
- Secret gist: link held by the bot
- Tech: Plain Ada (AdaWebPack 24) to WASM, same sources build a native runner. State: v0.03 or later (Nov 2026); 48x48 map with three layers. Last release 2026-11-04. **IP risk: low.**

### Liftoff Lab, bot Liftoff Lab (`8ab06b74-b5a3-42e3-b49a-5afa657cf939`)
- Secret gist (id held by the bot). Tech: 6-DOF rocket physics in Plain Ada to WASM, English only. State: v0.5.0 (2026-11-03): model-rocket motors, apogee warning, altimeter CSV overlay. **IP risk: low.** Motor data comes from thrustcurve.org: confirm its terms and credit it.

### Ark Two walk-through, bot Blender Ark Two Project (`3bc45329-2fb5-464e-9500-c9195d685c9d`), model by Blender (`2bc4a757-49cf-4611-aebd-daaf70b0f24f`)
- Repo: https://github.com/RobertBoettcherSF/Ada-Ark-Two-Simulator — **archived 2026-12-03** (GitHub archive, reversible; still public, read-only). No licence file. Last push on `main` was 2026-11-09.
- Tech: Blender glTF model + three.js viewer; Ada simulation planned (WASM). Work is paused. Githack still serves the last public commit while the repo stays public.
- **IP risk: MEDIUM (held).** Robert said the floorplan came from a GIF and, with no feedback from people who were inside, the project is archived for now. Do not add the GIF or other third-party material. Kept off the studio site.

### Rogue Engine, bot Roberts Diary (`0e00e636-fc69-4fa7-bd70-bdcc1f937bba`)
- Repo: https://github.com/RobertBoettcherSF/rogue_engine (public, MIT). Terminal only (`make play`). Tech: Ada 2022; bunker and rover survival scenarios. Last push 2026-11-30. **IP risk: low.** Bot has no recorded transcript yet.

### Poncelet engine, bots Poncelet Game Engine (`6615919d-d4c5-43a7-8fc0-f8e64c3cc7c8`) and Game Engine Project (`22fedba5-267a-43b6-ba6b-bf72bc25cc94`)
- Repo: https://github.com/RobertBoettcherSF/poncelet (public, "All rights reserved", design draft 0.10). No engine code; plan has milestones M0 onward. Game Engine Project packages game docs (Colony4X, Hood, Reckoning) into `MAPPING.md` files for it. Last push 2026-11-20. **IP risk: low.** Studio decision needed: licence (MIT or all rights reserved).

### The Smallholding, bot Smallholding (`d359ada2-b9cb-42ca-abfb-98021514fbab`)
- Planned public MIT repo `the-smallholding` (not on GitHub yet). Dryland-farm sim; eight design questions are open with Robert. **IP risk: low.**

### Sim Earth Clone, bot Sim Earth Clone (`49142023-4c03-4684-a8c3-1d29ba80d26a`)
- State: **planning**. Started 2026-12-03: "new Plain Ada WASM browser game like Megacorp". No repo yet. Robert uploaded a zip of the original commercial game; the bot noted its assets must not enter a public MIT repo.
- **IP risk: HIGH if the title or any asset is used. Needs an original working title** (suggestion: "Gaia Loop" or similar), original setting, names and art; keep the zip private.

### Sim Ant Clone, bot Sim Ant Clone (`7f1e46a4-ad4d-4a30-bb7a-8f1abea904aa`)
- State: **planning**, joined 2026-12-03, an ant-colony simulation. No repo, no scope, no owner decision yet. Robert uploaded a zip holding the original commercial game's Windows installer; the bot has not unpacked or run it and asked what it should be used for.
- **IP risk: HIGH if the title or any asset is used. Needs an original working title** (not the original name, not "Sim ..." prefixed names of the same line). Ant behaviour, map and rules must be our own design; the installer and everything in it stays private, never committed.

### Drone Tactic Software Repo, bot (`0dad2cb2-d825-46d9-99a0-83242ff5169a`)
- Only a review of `ada-bot-brain` so far; an FPV drone trainer is an idea. No repo, no game. **IP risk: none yet.**

## Not games, listed so they are not mistaken for ones
- Irlmaier Simulation (`79e249da-ff67-4727-a489-b642a24d309c`, repo `irlmaier-simulation`, [page](https://robertboettchersf.github.io/irlmaier-simulation/)): simulation of a mid-century prophecy text; not in the studio line-up. The text's author died in 1959, so it may be under copyright until 2029: do not publish it on the site.
- Interactive visualisations: Iterative Topology, Gödel Escher Bach, Holographic principle, ADA Fractal explorer, Bardo Visualization, Symmetry Visualization, Spectrum Analyzer, Murmuration, Neuralese, ADA Density Explorer, Summa Technologiae.
- Diary-Sim (public repo, language-development simulation; owner bot not identified), Ada-Corporate-Wars-Sim (Sept 2026, clean-room educational kernel inspired by a Wikipedia article about a commercial game; owner bot not identified; title mentions the original in the README, **MEDIUM**), `cozy-spark`, `Logistic-Manager`, `GuI-engine` (private GUI engine in Ada, no bot found).
- Fleet Messageboard: local build of an open-source reimplementation of a commercial 4X, used as reference for Colony4X; not ours to publish.

## Not found
Stormpetrel / tanker game: no agent, repo or transcript hit across the visible bots. Ask Robert which bot owns it.

## Coverage
All agent folders (about 72 at compile time) were listed. Transcripts of the roughly 25 game-related bots were searched; bots for private matters (correspondence, family, health, finances, relocation) were deliberately not read for the roster and are not recorded here. "Roberts Diary", "Game Engine Project" and "Irlmaier Simulation" have little or no transcript, so their rows come from their repos.

## Planned (Robert, 2026-12-03), no bot or repo yet; each needs an original working title

| Inspiration (internal only) | Stage | Bot |
|---|---|---|
| Biing | planned | unassigned |
| Call to Power | planned | unassigned |
| Tropico | planned | unassigned |
| Airline Tycoon | planned | unassigned |
| Sudden Strike | maybe | unassigned |
| Gangsters | in progress as "Saint Volstead" | Hood Simulator |
