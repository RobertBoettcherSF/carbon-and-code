# S-023 Simple first, safe routines, four signals, small teams

Status: adopted 2026-12-14 (Robert: "OK"), amended the same day by Robert (sections 5 and 6). Applies to the studio, every project bot and every routine.

Inspiration only: Zachary Huang's system design guide on YouTube, https://www.youtube.com/watch?v=AhPWujejHCs . Nothing here is copied from it; these are our own rules for our own setup.

## 1. Simple first
- Start with the smallest version that works.
- Add a component, bot role or routine only when you can name the exact failure or bottleneck it fixes. Write that failure down first, just like the red-test-first rule for code.

## 2. Idempotent routines and bot jobs
- Running a job twice gives the same result as running it once. Nothing is created, committed, pushed or sent twice.
- Generated outputs get deterministic names or keys (for example project + ISO week), so a rerun finds and updates the existing output instead of adding a copy.
- Check before acting: does the file, commit, issue or draft already exist?

## 3. Failure handling
- Every external call or long step has a hard timeout.
- Retry with exponential backoff plus random jitter, at most 3 attempts in total.
- After the third failure, stop. Put the item on the "zur Prüfung" (needs review) list with the job, time and error. Bordwache, the read-only watch bot, reports that list. No endless retries.

## 4. Four signals per bot and routine
1. Runtime: how long the last run took.
2. Activity: date of last activity and commits since the last report.
3. Errors: failed runs, timeouts and items on "zur Prüfung".
4. Waiting on Robert: open items that need his decision, and how old they are.

Report outliers and the worst case (slowest run, longest silence, oldest open item), not averages.

## 5. Design for multiplayer and online saves from day one
Amended by Robert on 2026-12-14: most of our games have 1 to 6 players, each AI or human, so multiplayer and online saves pay off almost everywhere. Design for them now so that adding them later takes minimal effort.
- A game has 1 to 6 player slots. Each slot can be AI or human, and the two are interchangeable.
- Keep game state separate from rendering and input.
- Game state is serializable, deterministic and versioned.
- Player actions are commands (messages). Local play, network play and save/load all use the same command path.
- Caching, replicas, sharding, CDNs and rate limiting are not built now, but the design must not block them later. This is a design rule, not a feature to build now.

## 6. Team per project
Amended by Robert on 2026-12-14.
- Exactly one project bot per project, with one task: the game as close to the original as possible in gameplay and mechanics. It uses its own names, graphics and texts under the studio's top rule (no copying protected content, see `STUDIO-RULES.md` section 1).
- Carbon & Code (the director bot) supervises the project bot.
- Quality control may review the work.
- No further bots per project, because of usage cost. That makes at most 3 bots per project.
