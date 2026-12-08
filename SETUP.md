# Setup

```
/setup
```

That is it. Three phases, about twenty minutes, and it stops and waits between each one so you can leave and come back.

The rest of this page is what happens in each phase, so you know what you are agreeing to. You do not need to read it first.

---

## Before you start

- The [Claude desktop app](https://claude.ai/download) on a paid plan (Pro or Max). Claude Code in a terminal works too
- This folder cloned somewhere you will actually keep it

Open the Claude desktop app, click the **Code** tab, pick this folder with the project folder control under the prompt box, then type `/setup`. In a terminal it is the same: `claude` in the folder, then `/setup`.

---

## Phase 1 — who you are

**Time:** fifteen minutes. **Result:** it answers a question about your own work without you setting the scene.

Twenty questions, one at a time, and it writes the four files in `context/` as it goes.

| File | What ends up in it |
| --- | --- |
| `context/me.md` | Who you are, where you are, how you like to work |
| `context/work.md` | What you do, the businesses, the tools, the people |
| `context/goals.md` | What you are aiming at this quarter |
| `context/current-priorities.md` | What actually matters this week |

The questions live in `context/INTERVIEW.md` and they are yours. Cut the ones that do not fit how you work, add ones that do.

Two things worth knowing before you start. It checks your goal numbers against each other, so if two of them cannot both be true you will hear about it here rather than in October. And short beats thorough throughout, because these files get read at the start of every session and length costs you every time.

There is a worked example in `context/_example/` if you want to see the shape first. Phase 3 offers to delete it.

## Phase 2 — your standards

**Time:** five minutes. **Result:** it produces something you do not have to rewrite.

Two rules ship with this folder and phase 2 makes the first one yours rather than writing a new one.

`.claude/rules/communication-style.md` is where every AI writing habit you find irritating gets banned once, instead of corrected every week. It asks you about four things, edits the file, and tells you what changed.

`.claude/rules/quality-gates.md` is left alone on the first pass. It is worth keeping close to as shipped, because the failures it prevents are near universal and you will not know which ones bite you until they do.

**Writing your own rules comes later, and the trigger is simple: you corrected the same thing twice.** Not once, and not a preference you think you might have. That means you will not write your first real one this week, and that is correct. The pattern is in `.claude/rules/README.md` when you want it, and it will remind you that a rule not linked from `CLAUDE.md` never loads.

## Phase 3 — prove it

**Time:** two minutes. **Result:** you know it worked rather than assuming.

It gives you two questions to ask and tells you to close the session first. That part matters. The session that just interviewed you already has the answers in it, so it will pass a test it has not earned.

One question needs your context files. The other needs two of your context files at once.

Then it offers to clear out the example persona and write today's daily log.

---

## Doing it by hand instead

Nothing here needs the command. If you would rather:

- Fill in the four files in `context/` yourself. `context/_example/` shows the shape.
- Edit `.claude/rules/communication-style.md` directly.
- Drop a file into `notes/raw/` and say `Compile everything in notes/raw into the wiki.`

Same result, more typing.

## Keeping it going

- Drop things into `notes/raw/` as they happen. Compile when you feel like it.
- Add a rule every time you correct the same thing twice, and link it from `CLAUDE.md`.
- Update `context/current-priorities.md` when your focus shifts. It goes stale faster than the other three.
- Let it write the daily log at the end of a session. That is what makes next week's version of you useful to it.

## If something does not fire

Ask in the free Automators community: [skool.com/automation-forge-7306/about](https://www.skool.com/automation-forge-7306/about)

## Optional: see it as a graph

Not needed for anything above. If you want to watch the notes connect as they grow:

1. Install [Obsidian](https://obsidian.md), free.
2. Open folder as vault, and pick the `notes/` folder inside this repo, not the repo root.
3. Press the graph icon in the left sidebar. You will see the master index in the middle with the topic indexes around it. New notes appear and link up as Claude files them.
