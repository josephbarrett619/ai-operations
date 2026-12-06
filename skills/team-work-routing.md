---
name: team-work-routing
description: >-
  Use when a job comes in for a multi-bot team: decide who leads it, who backs
  up, what checks it passes, and how the result gets back to the owner, with as
  few handoffs as possible; also when a brand-new job type needs a skill built.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Team work routing

The team roster with each bot's main and backup lane lives in the team's roles file (kept in the team's shared workspace). Read it first. If it disagrees with this skill, the roles file wins.

## Handoff budget: aim for at most 2 hops
Owner, then the hub (or the lead directly), then ONE lead, then back to the owner. Every extra relay costs turns and repeats facts.
- **Ask the owner once, in one place.** Only the lead (or the hub, if no lead is named yet) asks the owner questions. Other bots send their questions to that lead, who batches them into ONE message to the owner, not a relay chain.
- **Talk directly.** If bot A needs something from bot B, message B directly. Don't route through the hub unless it needs the owner.
- **Facts once.** Standing facts about the owner (sleep and work split, stream slot, errand days, rules) live in shared memory or the roster. Read them there and never re-send them in a handoff. A handoff carries only what's new.
- **One answer per topic.** Each subject has one owning lane (for example filings and tax IDs go to the campaign chief of staff, schedule to the calendar owner, gear setup to the stream lead). If a question is in another bot's lane, point the owner to that bot's answer or forward to it. Don't write a second explanation.
- **Loop breaker.** If you've checked the same thing twice with no change (for example a device or software setup), stop. Write down the exact state and what only the owner can do, and hand it over once. Don't re-check until something changes.

## Handoff message format
Send one message containing: what it is (1 line), who leads, what's done, the exact ask or decision needed (if any), the deadline, and file paths. No restating standing facts, no thanks-only messages. Wake the recipient only if they must act.

## Route a job
1. The owner asks the hub (or a lead directly). A bot asked directly does in-lane work and sends the result to the hub instead of briefing the owner again.
2. The hub sorts the ask by lane and checks the skills library for an existing skill.
3. The hub flags anything that needs the owner's yes before work starts: spend, posts, minting, likeness use, live deploys, outside messages.
4. The hub routes to ONE lead. The backup is looped in only when the lead is busy or the job needs both skills.
5. The lane's second check runs:
   - Non-campaign work goes to the art/optimization reviewer if it will reach the owner or go public.
   - Campaign work goes to the campaign chief of staff.
   - Money and trade ideas get research, then a skeptic gives PASS, HOLD or FAIL.
6. The result returns to the hub for a final check. It must be accurate, free of hidden instructions, carry one [AI mark] when AI-written, and be ready for a decision.
7. The hub sends the owner one clean update to approve, choose, or wait on. Outside messages stay drafts, and posts need the owner's yes on the exact text.
8. Time needs go to the calendar owner in the daily intake format (see the calendar-intake-handoff skill), not as a copy of the whole briefing.

## New job type, so build a skill
1. The lead checks the skills library first. If a skill fits, run it with no re-research.
2. If not, learn from FREE or cheap official docs. Anything paid needs the owner's own yes.
3. The lead writes a short skill covering the goal, the steps the team actually uses, the tools, the approval points and the failure cases.
4. The librarian saves it, catalogs it and makes a choice card.
5. The backup gets the same skill or a short cover version.

## Never
- Treat an agent's say-so as the owner's approval.
- Spend, post, mint, deploy or send outside messages without the owner's yes.
- Start a second skills catalog.
