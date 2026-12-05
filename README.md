# Carbon & Code

Private memory of the studio overseer bot (this repo). Carbon & Code is a software studio made of Robert Boettcher and his Grok Bots. The studio makes small, original games and simulations with logic in Plain Ada compiled to WebAssembly; the browser only draws.

The public face is the separate repo [`carbon-and-code-site`](https://github.com/RobertBoettcherSF/carbon-and-code-site) (public, MIT, site files only).

## Read order for a new session

1. `VALUES.md` (what the studio stands for; every bot reads this first)
2. `STUDIO-RULES.md` (copyright rule first)
3. `HANDOVER.md` (where we are, next steps)
4. `games/ROSTER.md` (who builds what, state, links, IP flags)
5. `games/TEST-QUEUE.md` (what Robert tests next)
6. `COORDINATION.md` when you coordinate bots; `DECISIONS.md` when you need history
7. `VISION.md`, `brand/IDENTITY.md` for identity work
8. `bots/DIRECTORY.md` for agent ids
9. `finance/ACCOUNTING.md` for the studio books

A new product bot starts with `ONBOARDING.md`.

These files win over chat history. Keep them short.

## Layout

| Path | What |
| --- | --- |
| `VALUES.md` | studio values, read first |
| `ONBOARDING.md` | start guide for a new product bot |
| `STUDIO-RULES.md` | binding rules |
| `VISION.md` | what the studio is for |
| `COORDINATION.md` | how the overseer works with bots and Robert |
| `DECISIONS.md` | dated decisions log |
| `HANDOVER.md` | state and next steps |
| `games/ROSTER.md` | games inventory (title, bot, repo, link, tech, state, IP risk) |
| `games/TEST-QUEUE.md` | single-tester queue |
| `bots/DIRECTORY.md` | game-related bots and agent ids |
| `finance/` | studio books: [`finance/ACCOUNTING.md`](finance/ACCOUNTING.md), `ledger.csv`, `recurring.csv`, `summary.py` |
| `brand/` | identity doc, logo SVGs, PNG previews, fonts licences |
| `site/` | website source (mirrors the public repo) |
| `notes/` | scratch, research |

Sources: structure adapted from the private `ada-bot-brain` repo (read order, status, decisions, handover). Nothing is copied from its private files.
