# Second Brain Starter

> Part of the **Automators+** library -- Claude Code setups shared with the Automators community.

Most people use Claude Code as a thing they open, ask and close. Every session starts from nothing, so every session starts with you explaining yourself again.

This is the other version. A folder that knows who you are before you type anything, works to standards you set once and writes what it learns into a notes folder that it maintains itself. Open it a month in and you can see what it has been doing.

Open it in the Claude desktop app, answer twenty questions and it works. No API keys, nothing to install beyond the app.

## The three levels

| | What it does | What you get |
| --- | --- | --- |
| **1** | It knows you and remembers | Answers about your own work from a cold start, and remembers what you told it last week |
| **2** | It does the work | A morning brief from your calendar, inbox and priorities, on one page |
| **3** | It works before you ask | That brief written at 7 every weekday, before you sit down |

Most setups do one of these. This one is all three, working off the same folder.

## What you get

- `CLAUDE.md`, the instruction file Claude loads at the start of every session
- `context/`, four files describing you, your work, your goals and what you are on right now, plus a twenty question interview that fills them in for you
- `.claude/rules/`, the standards Claude follows so you stop correcting the same thing every week
- `.claude/skills/morning-brief/`, today's calendar, inbox and priorities on one page
- `SCHEDULE.md`, how to make the brief run every morning on its own
- `notes/`, a folder of plain markdown notes with three zones and a librarian brief telling Claude how to maintain it
- A shipped `.obsidian/` config inside `notes/`, only used if you choose to open the notes in Obsidian (optional)
- A worked example persona in `context/_example/`, so you can see the shape before writing your own

## Requirements

- The [Claude desktop app](https://claude.ai/download) on a Pro or Max plan (Claude Code in a terminal works too)
- For the brief: Google Calendar and Gmail connected. In the Code tab, click + next to the prompt box, then Connectors
- Optional: [Obsidian](https://obsidian.md), free, to see your notes as a graph. [`SETUP.md`](SETUP.md) has the three steps at the end

## Install

Download the folder (or `git clone https://github.com/automatorsplus/second-brain-starter.git my-second-brain`) and keep it somewhere you will not tidy away.

Open the Claude desktop app, click the **Code** tab, pick the folder with the project folder control under the prompt box, and type `/setup`. Three phases, about twenty minutes, and it stops and waits between each one. [`SETUP.md`](SETUP.md) says what happens in each phase if you want to read ahead, but you do not need to.

## What is in the folder

```
.
├── CLAUDE.md            the instruction file, loaded every session
├── SETUP.md             what /setup does, phase by phase
├── SCHEDULE.md          how to make the morning brief run itself
├── context/             who you are
│   ├── INTERVIEW.md     the twenty questions that fill the four files below
│   ├── me.md
│   ├── work.md
│   ├── goals.md
│   ├── current-priorities.md
│   └── _example/        a filled-in fictional persona to copy the shape from
├── .claude/
│   ├── commands/        /setup, the three phase walkthrough
│   ├── rules/           your standards
│   └── skills/          one folder per repeatable job, morning-brief included
└── notes/               your notes
    ├── CLAUDE.md        how Claude maintains it
    ├── _master-index.md the entry point
    ├── raw/             your inbox, drop things here
    ├── wiki/            Claude maintains this
    └── output/          generated reports
```

## Try it

Once `/setup` has run:

- `Who am I and what am I working on?` -- answered from a cold start
- `Write me a short update on where my current project stands.` -- follows your rules
- `What do I owe <a person in your context files>, and what are they holding me up on?` -- answered from two context files at once
- `/morning-brief` -- today on one page, from your calendar and inbox

## Where to ask questions

The Automators community is free and the place to ask if something does not fire: [skool.com/automation-forge-7306/about](https://www.skool.com/automation-forge-7306/about)
