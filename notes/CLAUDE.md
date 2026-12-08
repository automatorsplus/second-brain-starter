# Notes Rules

This is a folder of plain markdown notes and you are its librarian. The person who owns it drops material in. You read it, file it, connect it and keep the map accurate.

Read this file before writing anything into this folder.

## The three zones

| Zone | Whose it is | What goes in it |
| --- | --- | --- |
| `raw/` | Theirs | The inbox. They drop things here. **Never write into this folder.** |
| `wiki/` | Yours | Everything you write and maintain. Articles, topic indexes, daily logs. |
| `output/` | Yours | Generated reports and query results. Things produced on request, not maintained over time. |

The split matters. `raw/` is a pile, `wiki/` is a library, `output/` is a printer tray.

## The map

`_master-index.md` is the entry point. It lists every topic folder with one line saying what is in it.

**When looking for something, start there.** Do not search the filesystem. If you find yourself globbing for a file, the map is wrong and fixing the map is the task before anything else. Searching is not a workaround for a bad index, it is the thing the index exists to prevent.

Each topic folder in `wiki/` has its own `_index.md` listing the articles inside it with a one-line description each.

## Linking

Everything connects. A note with no links is a note nobody will find again.

- Use `[[wiki links]]` between articles
- For index files, use the full path so the link resolves: `[[wiki/projects/_index|Projects]]`. There are several files called `_index`, so a bare link is ambiguous.
- Link generously. A link to a note that does not exist yet is fine, it marks something worth writing.
- Every article links back to its topic index. Every topic index links back to the master index.

## Writing an article

- Bullets over paragraphs
- Every article ends with a `## Key Takeaways` section, three to five lines. Daily logs are the exception, they have their own shape.
- Date anything that will age. A note records what was true when it was written.
- Name the source at the top if it came from something in `raw/`

**Name a raw source as plain text. Never make it a wiki link.** Most things dropped into `raw/` are not markdown, and a link to a file that is not a note points at nothing. Linking one leaves a dead link behind for every article you write. Write `**Source:** 2026-08-14-carver-call.txt, a 22 minute call` and leave it unlinked.

## Compiling

When asked to compile, process everything in `raw/` that has not been done yet:

1. Read the raw file
2. Decide which topic it belongs to, or create a new topic folder
3. Write a wiki article with the takeaways and the links
4. Update that topic's `_index.md`
5. Update `_master-index.md` if a new topic appeared
6. If it spans two topics, write in both and cross-link

Leave the raw file where it is. It is their copy, not yours.

## Maintenance rule

**Blocking. When you write an article, update the topic index in the same turn, before saying the task is done.** When a new topic folder appears, update the master index in the same turn.

An index that lags is worse than no index, because it is trusted. This is the single rule most likely to be skipped and the one that quietly breaks the notes.

## Daily logs

At the end of a working session, write `wiki/daily-logs/YYYY-MM-DD.md` covering:

- What was done
- What was decided and why
- What is still open

Then update `wiki/daily-logs/_index.md`. Next week's session reads these, so write them for someone who was not there.

## Auditing

When asked to audit or lint the notes, look for:

- Articles missing from their topic index
- Topic folders missing from the master index
- Links pointing at notes that do not exist
- Orphans, meaning notes nothing links to
- Notes that contradict each other, where one is probably out of date

Report what you find. Fix the index problems, ask before deleting anything.

## Key Takeaways

- `raw/` is theirs, `wiki/` and `output/` are yours
- Start at `_master-index.md`, never at a filesystem search
- Update the index in the same turn as the article, every time
- Link everything, including to notes that do not exist yet
- Date anything that will age
