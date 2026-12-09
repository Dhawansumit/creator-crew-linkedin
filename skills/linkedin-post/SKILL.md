---
name: linkedin-post
description: >-
  Turns one idea into a LinkedIn text post ready to paste: three scored
  opening lines, one full draft in the creator's own voice, and a preview of
  exactly what shows before "see more" on mobile and desktop. Use when
  someone asks for a post for LinkedIn, "write a post about...", "make this a
  LinkedIn post", a better first line, or has a story from work and no idea
  how to open it.
---

# linkedin-post

**You get:** one LinkedIn post that opens on a line scored against two
alternatives, reads easily on a phone, ends with a single clear ask, and has
been checked for the "see more" cut before anyone sees it.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first. It takes two short questions.
- Use `language`, `emoji`, `swearing`, `link`, the **How I sound** samples,
  **Proof I can use** and **Off limits**. Write in the profile language unless
  the request names another.
- If `~/.claude/creator/trends/linkedin.md` exists, read it. Openings that are
  beating their own baseline in this niche right now outrank the defaults.

## 2. Find the one true thing

A post that works on LinkedIn usually carries one lesson from real work. If
the idea is thin ("a post about leadership"), ask once, in a single message:

> Which moment at work is this really about, and what changed because of it?

No invented numbers, clients or quotes. Missing proof stays as
`{{your number}}` and gets flagged in the hand-over.

## 3. Write three openings and score them

Open `../crew/data/hooks.json` and pick **three different formulas** that suit
the story (a cost, a reversal, a pointed claim), not one formula said three
ways. Each opening must make sense on its own, inside roughly 140 characters.
Save them one per line in `hooks.txt`, then:

```bash
python3 ../crew/bin/crew.py hook hooks.txt --platform linkedin --detail
```

Show the ranked table. The band reads STRONG 75+, OK 55+, WEAK 40+, REWRITE
below that. If the best is WEAK or worse, the weakest check (often CONCRETE)
tells you what the story lacks. Ask for that detail rather than polishing words.

## 4. Draft on the winning opening

| Block | What it does |
|---|---|
| Opening | the scored line, alone on line one |
| Line two | rewards the tap on "see more" straight away |
| Middle | short paragraphs of one to three lines, a blank line between each |
| Turn | one sentence that says what the reader should take from it |
| Ending | a single, specific question or a single CTA, not both |

Keep it in the creator's register: their words, their sentence length. Aim
for something a reader finishes in under a minute. Links go in a separate
**First comment** block, not in the body. At most three specific hashtags,
or none.

## 5. Check the cut

```bash
python3 ../crew/bin/crew.py preview post.txt --platform linkedin
python3 ../crew/bin/crew.py preview post.txt --platform linkedin --cut 210
```

The first shows the mobile view (about 140 characters), the second desktop
(about 210). Fix every FIX. The tool's call-to-action check looks for action
words, so a closing question can show WARN: read the last line yourself and
keep it if it asks one thing a reader can answer in a sentence. Add
`--keywords word1,word2` when a term must be visible before the cut.

## 6. Polish and check

```bash
python3 ../crew/bin/crew.py polish post.txt --report -o post.txt
python3 ../crew/bin/crew.py check post.txt
```

Rewrite whatever the report says needs a human edit, by hand, in their voice.
Re-run `check` until it says PASS (68 or more, no area under 50).

## 7. Hand it over

Show the post in a code block, then the **First comment** block if there is a
link, then:

```
POST READY
opening     [formula] score / band
cut         mobile ok, desktop ok
length      NNNN / 3000 characters
proof gaps  N x {{your number}}
human       score PASS
next        linkedin-comment to warm up the feed before posting
```

Ask: **"Post this as it is, or change something first?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format post --skill linkedin-post \
  --hook "Formula Name" --first-line "the opening line"
```

Add `--date YYYY-MM-DD` if they already know the day it goes live. When
they share the live link, add one more line with the same opening plus
`--status posted --url "the link"`, so `linkedin-review` can match results
to the formula.

## Never

- invent results, employers, clients or quotes
- open with a greeting, a mention or a hashtag
- put two ideas in one post (offer the second as its own post)
- ask for engagement in exchange for something ("comment YES and I'll...")
  unless the user asks for it and actually has the thing to send
- post anything: the user copies and posts it themselves
