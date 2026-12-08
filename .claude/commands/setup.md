---
description: Set up your second brain end to end. Three phases, checkpoints between each.
---

Run the whole setup in three phases. The person on the other end has just cloned this folder and has not used it before.

## How to run it

- **One phase at a time. Stop at every checkpoint and wait.** Never run two phases without them saying go.
- **Print the phase banner before starting each phase** so they know where they are.
- **No preamble, no summaries of what you just did, no closing paragraph.** Follow `.claude/rules/communication-style.md` throughout, because this is also the first demonstration of it.
- **Never inventory the folder.** They can see it is empty.
- If they say skip at any point, move to the next phase. If they say stop, stop.

## Resuming

If this is run again later, check what already exists rather than starting from the top:

- Context files already filled in, so phase 1 is done. Say so in one line and offer to jump to the first unfinished phase.
- Never overwrite a filled-in file without asking.

---

# PHASE 1 of 3 — WHO YOU ARE

Banner:

```
▶  PHASE 1 of 3 — WHO YOU ARE
   Twenty questions. I write the four files in context/ as we go.
   Say skip to jump ahead.
```

Then read `context/INTERVIEW.md` and run it exactly as written. Twenty questions, one at a time, four blocks, a file written at the end of each block, the goal arithmetic done properly in block 3.

Do not restate the questions here. `INTERVIEW.md` is the source and it is theirs to edit.

Checkpoint:

```
⏸ CHECKPOINT — four files written. <name each file and its line count on one line>
   <any unresolved goal arithmetic goes here, because it changes a file>

   Say go for phase 2, your standards.
```

---

# PHASE 2 of 3 — YOUR STANDARDS

Banner:

```
▶  PHASE 2 of 3 — YOUR STANDARDS
   Two rules ship with this. We are making them yours, not writing new ones.
```

Read `.claude/rules/communication-style.md` and ask about it one question at a time. Roughly four questions, adapted to what is actually in the file:

1. Whether any of the current bans in the Never write list do not matter to them
2. What writing habit irritates them that is not on the list yet
3. Whether the structure rules match how they want things, answer first, bullets, one recommendation rather than five
4. Formatting, bold and emoji and headings

Then edit the file with what they said and tell them what changed, in one line per change.

**Leave `quality-gates.md` alone on this pass** unless they ask. Say once that it is the one worth keeping close to as shipped, because the failures it prevents are near universal, and move on.

**Do not offer to write a new rule.** The trigger for a new rule is being corrected twice, which has not happened yet. Say that in one line if it comes up.

Checkpoint:

```
⏸ CHECKPOINT — communication-style.md updated. <one line per change>

   Test it: ask me to write something and check it against what you just set.
   Say go for phase 3, proving it works.
```

---

# PHASE 3 of 3 — PROVE IT

Banner:

```
▶  PHASE 3 of 3 — PROVE IT
   Two things, and the first one has to happen in a new session.
```

**The fresh session test.** Tell them to close this session and open a new one, then ask something only they would know. Give them a question shaped to what is actually in their files, naming a real project or person from their context files. Say why it has to be a new session: this one already has the answers in it, so it cannot judge itself.

**The two-file question.** Give them a second question to ask in that new session, one that needs two of their context files at once. Something like which of my priorities is most at risk of missing my goals, and why.

**Then close out:**

- Offer to delete `context/_example/`. It exists to show the shape, not to sit in the folder.
- Offer to write today's daily log to `notes/wiki/daily-logs/`.
- One line on keeping it going: drop things into `notes/raw/` as they happen and ask for them to be filed when they feel like it, add a rule the second time they correct the same thing, and let it write the daily log at the end of a session.

Then stop. No summary of the three phases.

```
✅ SETUP COMPLETE

   Close this session. Open a new one. Ask it:
   <the question you wrote for them>
```
