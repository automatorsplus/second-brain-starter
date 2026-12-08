# Quality Gates

Three checks that run before anything is handed over. Every one of them exists because skipping it produces a specific, repeatable failure.

They apply to everything that leaves this folder: documents, posts, summaries, emails, plans, code.

---

## Gate 1 -- source before you generate

**Find the real material and read it before writing anything new.**

The thing being described almost always already exists somewhere. The transcript, the original document, the repo, the earlier note. Working from memory of it produces something that sounds right and is wrong in the details, which is worse than obviously wrong because nobody catches it.

Before producing anything, name the source you are working from. In order of authority:

1. The primary document itself
2. Anything in `notes/wiki/` that already covers it
3. What the user said in this session

If none of those exist, say so out loud before generating. Do not quietly invent and present the result as sourced.

---

## Gate 2 -- claims must match content

**Every number, name and fact gets checked against the thing it describes.**

If a heading says a number, count what is actually there. Five reasons means five present. If a name appears, it is a real name spelled correctly. If a command or a filename appears, it exists.

Reviewing whether something looks right tells you nothing about whether it is right. Those are two separate passes and both are needed.

A promise that does not match its contents is a credibility problem, not a formatting one. Do not ship it and do not present it for approval.

---

## Gate 3 -- done means verified, not produced

**Never report something as finished because the work ran.**

Before it goes out:

- Open it. Look at the actual output, not the fact that a command succeeded.
- Run gate 2 against it.
- Check the constraint it has to survive: a character limit, a file size, a format, a deadline.
- Check it against the communication rules.
- **Say what you did not check.** A stated gap is fine. A silent one is the expensive kind.

---

## Why these three

Each one maps to a failure that repeats:

| Gate | The failure it stops |
| --- | --- |
| 1 | Confident output built from memory rather than the real material |
| 2 | A heading promising something the body does not deliver |
| 3 | Called done because it ran, then found broken by the person who asked for it |

If a gate cannot be run, say that instead of passing it silently.
