# Rules

Standards Claude follows in this folder. Every file in here is loaded through `CLAUDE.md`, so a rule written once applies from then on.

## What a rule is for

**A rule exists because something went wrong once.**

That is the whole test. You corrected the same thing twice, so instead of correcting it a third time you write it down. The correction stops being your job.

Rules are not preferences you might like. If you cannot point at the thing that went wrong, it is probably not a rule yet.

## When to add one

- You have given the same feedback twice
- Something shipped with a mistake in it that a check would have caught
- You have a standard that is obvious to you and invisible to everyone else

## When not to add one

- It only applies to one task. Say it in the task.
- It is really a preference with no cost when broken. That is bloat and bloat makes the real rules harder to follow.
- It contradicts a rule that already exists. Fix the old one instead of stacking a new one on top.

## How to write one

Keep it to one page. Longer than that and it stops being read.

```markdown
# <Rule name>

## The rule
<What to do, in one or two sentences. Plain and testable.>

## Why
<The thing that went wrong. Name it. A rule with a reason survives, a rule without one gets ignored.>

## How to apply
<What this looks like in practice. Two or three bullets.>
```

## Linking it, which is half the job

**Writing the file is step one of two. Step two is adding it to the rules list in `CLAUDE.md`.**

`CLAUDE.md` names each rule file individually. A rule that is not named there is never loaded, so it never applies. Nothing errors and nothing warns you. The rule simply sits in the folder doing nothing while you assume it is working, which is worse than not having written it.

Both steps happen in the same turn. A rule is not written until it is linked.

## What ships with this folder

- `communication-style.md` -- how Claude writes
- `quality-gates.md` -- the checks that run before anything is called done

Both are a starting point. Rewrite them to suit you. The second one is worth keeping close to as-is, because the failures it prevents are near universal.
