---
name: morning-brief
description: Write today's morning brief from your calendar, your inbox and your priorities, and save it to notes/output/briefs. Use when asked for the morning brief, what's on today, what's my day looking like, or when a scheduled task runs it at the start of the day.
---

# Morning brief

One page that tells you what today is about before you open anything else.

## What to read

1. `context/current-priorities.md` and `context/goals.md`. These decide what matters. Everything else gets ranked against them.
2. **Today's calendar.** Use the Google Calendar connector: every event from midnight to midnight in the user's timezone, with start time, title and who else is on it.
3. **The inbox.** Use the Gmail connector: unread threads from the last 24 hours, newest first, up to 30. Skip newsletters, receipts and notifications unless they need a reply.
4. **Yesterday.** The newest file in `notes/wiki/daily-logs/`, for anything left open.

If a connector is not connected, say so in one line at the top of the brief and carry on with what you have. Never invent an event or an email.

If it is after midday, start the brief with one line saying it is a catch-up brief. A scheduled run that missed 7:00 because the computer was asleep runs when it wakes, and the reader should know the morning has gone.

## What to write

Save to `notes/output/briefs/YYYY-MM-DD.md`. Create the folder if it is missing. If today's file exists, replace it.

```
# Morning brief, <weekday> <date>

## The one thing
<one sentence: the single most important thing today, tied to a priority>

## Today
- <time> <event>, <who>: <one line on what to bring or decide>

## Needs a reply
- <sender>: <subject>, <why it matters, one line>

## Carried over
- <open item from yesterday's log>
```

Rules:
- Five items at most under each heading. If there are more, keep the five that touch a priority.
- Plain sentences. No filler, no motivational lines, no summary at the end.
- Anything you could not check, say so rather than guess.

## Finish

Reply with the path to the brief and **The one thing**, nothing else.
