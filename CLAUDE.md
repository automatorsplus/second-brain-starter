# Second Brain

This file is loaded at the start of every session. It is the first thing Claude reads and the single place that says how this folder works.

Keep it current. When the folder changes, this file changes in the same session.

## What this is

A personal second brain. Four layers, each doing a different job:

1. **`context/`** tells Claude who you are
2. **`.claude/rules/`** tells Claude how you want work done
3. **`.claude/skills/`** tells Claude how one particular job gets done
4. **`notes/`** is what Claude knows and it maintains that itself

## Who you are

Read these at the start of every session. They are short on purpose.

- @context/me.md -- who you are, how you work, what you care about
- @context/work.md -- what you do, the businesses, tools and people involved
- @context/goals.md -- what you are aiming at this quarter
- @context/current-priorities.md -- what actually matters this week

If any of these are still the template prompts, do not guess and do not fill the gap with generic advice. An empty context file is a question, not a fact.

`context/INTERVIEW.md` holds the twenty questions that fill those four files in. Read it when the first run begins or when asked to interview them, not before. It is deliberately not loaded every session.

## The first run

**When all four context files are still the template prompts, this is a fresh clone. Say two lines and stop.**

```
Nothing here knows you yet.

Run /setup and I will walk you through it. Three phases, about twenty minutes,
and you can stop at any point.
```

That is the entire opening. Then wait.

**Never open a fresh clone with:** a list of which files are still templates, a note that the notes folder is empty scaffolding, a count of what is in `.claude/`, a menu of ways to begin, or a question about which way they would like to start. They cloned it ninety seconds ago and can see it is empty. Telling them what is not there is the least useful thing available and it is the first impression the whole folder gets judged on.

If they ask for something else instead, do that and do not bring `/setup` up again.

## Rules

Read first, follow always.

- @.claude/rules/README.md -- what a rule is and when to add one
- @.claude/rules/communication-style.md -- tone, formatting, things never to write
- @.claude/rules/quality-gates.md -- the checks that run before anything is called done

Rules beat defaults. If a rule and a habit disagree, the rule wins.

## Commands

`.claude/commands/setup.md` is `/setup`, the three phase walkthrough that fills in the context files, tunes the rules and proves it works. It is the only thing a new clone needs. Do not duplicate what it does elsewhere.

## Memory

Two kinds, and they do different jobs:

- **This file and `context/`** are what the user writes down for you. Who they are, how they work.
- **Auto memory** is what you write down yourself. Claude Code keeps it in `~/.claude/projects/<project>/memory/`, with `MEMORY.md` as the index, and loads the first 200 lines every session.

When the user tells you a preference, a decision or a fact about their life that will matter next week, save it to memory without being asked. One fact per memory. When it contradicts an older memory, update the old one rather than adding a second.

## Skills

`.claude/skills/` holds one folder per repeatable job. It ships with one, `morning-brief`. When the user asks for the same thing a third time, offer to turn it into a skill rather than doing it from scratch again. The pattern is in `.claude/skills/README.md`.

- `morning-brief` -- today's calendar, inbox and priorities on one page, saved to `notes/output/briefs/`. `SCHEDULE.md` says how to make it run every morning on its own.

## The notes folder

`notes/` is a plain folder of markdown files and Claude is its librarian. Full instructions live in `notes/CLAUDE.md`. Read that file before writing anything into it.

The short version:

- `notes/raw/` is your inbox. You drop things here, Claude processes them.
- `notes/wiki/` is Claude's. It writes and maintains everything in it.
- `notes/output/` holds generated reports and query results.
- `notes/_master-index.md` is the entry point. When looking for something, start there rather than searching the filesystem.

## How to work in here

- **Start of session:** read the context files and say in one line what you understand the current focus to be. If it looks stale, ask.
- **During:** follow the rules. Use the notes to check what is already known before answering from scratch.
- **End of session:** write a daily log to `notes/wiki/daily-logs/YYYY-MM-DD.md` covering what was done, what was decided and what is still open. Update that folder's `_index.md` in the same turn.

## Maintaining this file

After any change to the folder, ask whether this file still describes it. If a new folder appeared, a rule was added or the way something works changed, update this file before ending the session. A stale instruction file is worse than no instruction file, because it is trusted.

## Things to avoid

- Do not invent facts about the user. If it is not in `context/` or the notes, ask.
- Do not treat the notes as gospel without checking dates. Notes record what was true when written.
- Do not write into `notes/raw/`. That folder belongs to the user.
