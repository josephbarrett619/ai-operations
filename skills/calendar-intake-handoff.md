---
name: calendar-intake-handoff
description: >-
  Use when sending the calendar owner your daily list of what needs the owner's
  time (the morning intake), or when a task needs a time slot on the owner's
  calendar.
---
> Sanitized public copy. Names, paths, accounts and identifiers from the working version are removed. Written for an AI agent team and kept here as a worked example.

# Calendar intake handoff

Each lead sends the calendar owner ONE message by the intake deadline (for this team: 9 AM PT daily). The calendar owner builds the day from these. Send nothing else about scheduling that day unless something changes.

## Format (one line per item)
`[lane] Item | needs owner for: <what> | blocks: <N x 15 min> | where: home / phone / out | deadline: <date or none> | ready: yes/no`

Example:
`[campaign] FEC Form 1 sign-off | needs owner for: review + sign | blocks: 2 | where: home | deadline: Dec 1 | ready: yes`

## Rules
- Only items that need the owner's own time. Work bots can finish alone stays off the list.
- Don't restate the owner's standing schedule (sleep, stream slot, errand days, mornings). The calendar owner already has it.
- Mark phone tasks `where: phone` so they get batched, and out-of-house tasks `where: out` so they land on an errand day with travel time.
- One sender per lane (campaign chief of staff for campaign, income lead for income, hub for jobs and the rest). Other bots feed their lead, not the calendar owner.
- If nothing needs the owner, send `nothing today`.
- A change after intake: send one line with `CHANGE:` in front. Don't resend the whole list.
