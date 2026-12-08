# How These Notes Work

**Written:** on install. This is the one article that ships with these notes, so you have something to look at before you have written anything.

Part of [[wiki/reference/_index|Reference]].

## The short version

Three folders and the difference between them is who owns them.

- **[[raw/README|raw/]]** is yours. Drop things in, do not organise them.
- **wiki/** is Claude's. It writes the articles, files them and keeps the indexes accurate.
- **[[output/README|output/]]** is a printer tray. Dated reports, correct on the day, not maintained after.

You put things in one end. It comes out the other end filed and connected.

## The indexes are the point

Every folder in `wiki/` has an `_index.md` listing what is inside it. [[_master-index|The master index]] lists every folder.

That sounds like admin. It is the thing that makes the notes work at 500 notes instead of 20. Without it, finding something means searching and searching only works when you already remember the words you used. The index works when you have forgotten everything except roughly what kind of thing it was.

**The rule that keeps it true:** the index is updated in the same turn as the article, never later. Claude is told this in the notes brief. Hold it to that.

## Why everything is linked

Right now there are a handful of notes: this article, the indexes, the master index in the middle.

Every note you add plugs into that. Notes link to their index, indexes link to the master, articles link to each other where they touch. After a month the links show you clusters you did not plan, which is usually the first sign of what you actually spend your time on.

A note with no links is a note you will never find again. That is why links come first.

## The four topics you start with

| Topic | For |
| --- | --- |
| [[wiki/projects/_index\|Projects]] | Work with a start, an end and decisions along the way |
| [[wiki/people/_index\|People]] | Anyone you deal with often enough to need context on |
| [[wiki/reference/_index\|Reference]] | How things work and decisions already made |
| [[wiki/daily-logs/_index\|Daily Logs]] | What happened, day by day |

Add more when something starts piling up that does not fit. Give it an `_index.md` and add it to the master index.

## Things that go wrong

- **Notes filed nowhere.** Usually because compiling was skipped. Run it more often, it is one sentence.
- **Indexes that lag behind.** The rule above prevents this. If you spot one, say so, because it means the rule slipped.
- **Everything in one topic.** Four folders is a starting point, not a limit. Split when a topic index gets long enough that you scan it rather than read it.
- **Notes with no date.** A note records what was true when it was written. Undated notes eventually lie to you.

## Key Takeaways

- `raw/` is yours, `wiki/` is Claude's, `output/` is disposable
- The indexes are what make it work at scale and they are updated in the same turn as the article
- Link everything, including to notes that do not exist yet
- Date anything that will age
- Add topics when they earn it
