# Test queue (Robert tests one thing at a time)

The overseer keeps this list in order. Only the first open item is ever put in front of Robert. When he reports (F9 JSON, a screenshot, "OK"), the item is closed and the next one is offered. Links are commit-pinned.

Order rule: (1) fixes that unblock a public listing (IP flags), (2) playable titles with an open Go, (3) new playable builds, oldest first.

| # | Title | What to test | Link | Status |
| --- | --- | --- | --- | --- |
| 1 | Megacorp Simulator v0.30.0 | first-run tip over the menu; header says "engine: trace" (does the wasm load?) | https://raw.githack.com/RobertBoettcherSF/Megacorp-Simulator/3a961d112e88869739e89d8d8bae54d007bf6710/web/index.html | waiting for Robert's report |
| 2 | Colony4X `ac/` v0.21.1 | first turn: move, found base, end turn | https://rawcdn.githack.com/RobertBoettcherSF/colony4x/2f7fa54003bd849cf6ee2c556db2336f5a529dfe/ac/index.html | open |
| 3 | Hunter Swarm v0.8 | reports from real runs | https://rawcdn.githack.com/RobertBoettcherSF/hunter-swarm/106e687f9acaa8459c4455e48c878f09f30a7c05/docs/index.html | open |
| 4 | Ark Two v008.x | awaits Go for the 9-item list; no test yet | n/a | blocked on Go |

Filled from the bots' latest messages on 2026-12-03; the bots, not this list, are the truth for what is newest. Next phase: the overseer asks each bot for its current pinned link instead of reusing these.
