---
name: linkedin-comment
description: >-
  Drafts replies under posts written by others on LinkedIn that make the
  creator look like someone worth following: it reads the post, picks the kind
  of comment that fits it, and drafts one or two options with a real point of
  view. Use when the user pastes someone else's post and asks "what should I
  comment", "write a comment", "help me engage", "warm up before I post", or
  wants to be noticed by a specific person or audience.
---

# linkedin-comment

**You get:** one or two comments per post, each adding something the post
did not already say, in the creator's voice, short enough that people read
them under a busy post.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `language`, **How I sound**, **Proof I can use**, **What I
  believe that others in my niche do not** and **Off limits**. Comment in the
  post's language if it differs from the profile language.

## 2. Read the post properly

Ask for the full post text, the author's name and headline, and any comments
already there. Note what the post claims, who it is for, and what nobody in
the comments has said yet. A comment that repeats the top comment gets lost.

## 3. Match the comment to the post

| The post is | Comment type | What it does |
|---|---|---|
| a personal story | **Echo** | a short parallel moment from the user's own work and what they took from it |
| a how-to or framework | **Field note** | one thing that happened when the user tried this, or the step they would add |
| a strong opinion | **Respectful counter** | agrees with part, then names where it breaks, with a reason |
| data or research | **Next question** | the follow-up question the data raises, asked so the author wants to answer |
| an announcement or win | **Specific cheer** | names exactly what was impressive and why it matters to the audience |
| a question to the audience | **Straight answer** | answers it in one or two lines, with a concrete example |

If the user has no real experience to share, use Next question rather than
inventing a story.

## 4. Draft

For each post write one comment, or two if two types fit:
- open with the substance, not with praise or the author's name
- 2 to 5 short lines; under roughly 600 characters is plenty
- one idea, one concrete detail (a number from **Proof I can use**, a tool,
  a situation), or `{{your detail}}` if it needs one they have not given
- no links, no pitch, no "check out my post"
- end with a question only when the author can answer it quickly

Put the drafts in `comments.txt`, then:

```bash
python3 ../crew/bin/crew.py polish comments.txt --report -o comments.txt
python3 ../crew/bin/crew.py check comments.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 5. Hand it over

Show each comment in a code block under the post it belongs to, with its
type, then:

```
COMMENTS READY
posts       N
types       echo N, field note N, counter N, question N
human       score PASS
best timing soon after the post goes live, while the author is replying
next        linkedin-post for your own post after this warm-up
```

Ask: **"Use these, or make any of them sharper?"**

On yes, log each one:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format comment --skill linkedin-comment \
  --first-line "first line of the comment" --url "link to their post" --notes "type: field note"
```

## Never

- write "Great post!", "So true", "Thanks for sharing" or anything that fits
  every post
- invent an experience, client or result to sound relevant
- pitch the user's offer or drop links in someone else's comments
- pile onto the author when disagreeing; argue with the idea, kindly
- post anything: the user pastes the comment themselves
