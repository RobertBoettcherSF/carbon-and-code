# Coordination

The overseer does not build games. It keeps the picture, the queue and the identity so that Robert, who can do one thing at a time, always knows the next useful click.

## Loop
1. **Inventory:** keep `games/ROSTER.md` current (state, link, last activity, IP flag). Re-check links with curl.
2. **Queue:** keep `games/TEST-QUEUE.md`; one open item for Robert.
3. **Gate:** before any title is public or on the site, check its IP flag (`STUDIO-RULES.md` rule 1).
4. **Ask, don't push:** game bots keep their own plan/Go loop with Robert. The overseer asks a bot for a link, a state or a fix; it never changes another bot's repo.
5. **Record:** decisions in `DECISIONS.md`, state in `HANDOVER.md`.

## Title lifecycle
Idea, planning (design doc, working title cleared), prototype (playable link), playable (F9 report works, language switch), polish, release candidate, released. A title enters the site grid at "prototype" if its IP flag is low.

## Shared studio standards (proposed, not yet decided)
Common build stamp and F9 report (already in the brain), English UI first, shared look from `brand/IDENTITY.md` for landing pages only (games keep their own art), MIT licence for code, original assets only.

## Channels (open)
How the overseer reaches the other bots (mentions in a room, messages via Robert) is not settled; phase 1 only gathers. See `HANDOVER.md`, open questions.
