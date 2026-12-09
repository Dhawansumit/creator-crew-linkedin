---
name: linkedin-repurpose
description: >-
  Turns one long piece (a video, podcast, talk, webinar, newsletter or blog
  post) into a week of standalone LinkedIn posts and one document carousel,
  each with its own scored opening, so nobody needs to have seen the original.
  Use when the user wants to reuse something: "get posts out of my video",
  "turn my video into LinkedIn posts", "get posts out of this newsletter", "I
  gave a talk, what can I post", or pastes a transcript or article.
---

# linkedin-repurpose

**You get:** four to five text posts and one carousel outline from a single
source, each built around a different idea from it, each opening on a line
that was scored, ready to slot into the week.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `posting_days`, **How I sound**, **Proof I can use** and
  **Off limits**. Write in the profile language unless the request names
  another, even if the source is in a different one.
- Read `~/.claude/creator/trends/linkedin.md` if it exists.

## 2. Get the source

Ask for the transcript or text. A timed transcript (`.srt`, `.vtt` or Whisper
`.json`) is best for video and audio. Confirm the material is the user's own
or that they have the right to reuse it.

## 3. Find the standalone ideas

If it is a timed transcript, let the toolkit find the strongest self-contained
moments first:

```bash
python3 ../crew/bin/crew.py shorts talk.srt --count 8
```

It is built for video clips, but the moments it ranks (strong opener, complete
thought) are often the best post seeds too. For plain text (a newsletter or
article), read it yourself and mark the passages that stand alone.

Pick five to six ideas that do not overlap. Look for:
- a story with a cost or a turning point
- a list or process (the carousel candidate)
- a claim people in the niche would argue with
- a mistake and what fixed it
- a number or result, only if it is in the source or **Proof I can use**

Every post must make sense to someone who never saw the original.

## 4. Score an opening for each idea

For each idea, write two openings using different formulas from
`../crew/data/hooks.json`, all in one file, then:

```bash
python3 ../crew/bin/crew.py hook openings.txt --platform linkedin
```

Keep the best per idea. Avoid using one formula more than twice in the week.
If an idea cannot reach OK (55+), drop it rather than force it.

## 5. Write the week

For each text post, follow the same shape as `linkedin-post`: opening alone,
short paragraphs, one ask. Mention the original only if it helps ("from my
talk last week"), and put any link in a first-comment note.

For the carousel, write slide copy in the `slides` format (blocks separated by
`---`, headline lines starting `#`) and hand it to `linkedin-carousel` to
approve and render.

Check every post:

```bash
python3 ../crew/bin/crew.py preview post1.txt --platform linkedin
python3 ../crew/bin/crew.py polish post1.txt --report -o post1.txt
python3 ../crew/bin/crew.py check post1.txt
```

Repeat for each file. Fix FIX lines and polish flags by hand.

## 6. Hand it over

Show each post in a code block with its formula and score, the carousel
outline, and a suggested order across `posting_days`, then:

```
WEEK FROM ONE SOURCE
source      type, length
posts       N text + 1 carousel outline
openings    best NN, lowest NN
human       all PASS
next        linkedin-plan to place them, linkedin-carousel to render
```

Ask: **"Which of these do you want to keep?"**

On yes, log each approved post:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format post --skill linkedin-repurpose \
  --hook "Formula Name" --first-line "the opening line" --status approved --notes "from: source title"
```

## Never

- invent quotes, numbers or stories that are not in the source or profile
- write a post that only works if the reader saw the original
- reuse the same opening formula in every post
- repurpose material the user does not have the right to use
- post anything: the user posts each one themselves
