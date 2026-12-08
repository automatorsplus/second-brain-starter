# Skills

This is where your own skills go. It ships with one, `morning-brief`, as a worked example of the shape.

A rule tells Claude how to do everything. A skill tells it how to do one thing, properly, every time. Anything you ask for repeatedly and then correct in the same way is a skill waiting to be written.

## The shape

One folder per skill, each with a `SKILL.md`:

```
.claude/skills/
  weekly-update/
    SKILL.md
  meeting-notes/
    SKILL.md
    examples/
```

`SKILL.md` opens with frontmatter. The description is what decides whether Claude reaches for it, so write it as the trigger rather than the summary:

```markdown
---
name: weekly-update
description: Write the Monday update from the week's daily logs. Use when asked for a weekly update, a status update or a summary of the week.
---

# Weekly Update

## When to use this
## What it needs
## Steps
## What good looks like
```

## Writing your first one

Do not write skills up front. Wait until you have asked for the same thing three times, then say to Claude:

```
Turn what we just did into a skill in .claude/skills/. Read the last few times I asked for this and capture what I corrected.
```

The corrections are the valuable part. That is the difference between a skill and a prompt you saved.

## Where they fit

- `context/` is who you are
- `.claude/rules/` is how you want everything done
- **`.claude/skills/` is how one particular job gets done**
- `notes/` is what is known

A skill that duplicates a rule is noise. A rule that only applies to one job should have been a skill.
