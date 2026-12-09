---
name: linkedin-carousel
description: >-
  Builds a LinkedIn document post (the swipeable PDF carousel): slide copy with
  a cover that earns the first swipe, approved by the user before anything is
  rendered, then real 1080x1350 slides and slides.pdf, plus the post text that
  goes above it. Use when the user wants a LinkedIn carousel, a document post,
  "turn this into slides", a PDF post, a step-by-step or a framework people
  will save.
---

# linkedin-carousel

**You get:** a `slides.pdf` you can upload as a LinkedIn document post, built
from copy you approved slide by slide, and a short post to sit above it.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `brand_color`, `handle_linkedin`, **How I sound**, **Proof I
  can use** and **Off limits**. Write in the profile language unless the
  request names another.
- Read `~/.claude/creator/trends/linkedin.md` if it exists.

## 2. Check the idea suits slides

Carousels do best when the content has steps, a sequence or a comparison:
a process, a checklist, a before and after, mistakes in order. A single
opinion is a text post: say so and offer `linkedin-post` instead.

If proof is missing, ask once. Never fill gaps with invented figures: write
`{{your number}}`.

## 3. Write the copy (no rendering yet)

Plan 6 to 10 slides. Each slide is one block, separated by a line with `---`,
with the headline on a line starting `#`:

```
# The cover promise in under 8 words
One line that says who it is for
---
# 1. First step as an instruction
One or two short lines. 30 words or fewer.
---
# Your turn
One question or one next step
```

| Slide | Job |
|---|---|
| Cover | a specific promise or result, readable as a thumbnail in the feed |
| Slide 2 | proves the cover was worth it, no warm-up |
| Middle | one step or point per slide, numbered so progress is visible |
| Last but one | the summary a reader would screenshot |
| Last | one ask: a question, a follow, or the link that lives in the first comment |

Score two or three cover lines the way the post skill does:

```bash
python3 ../crew/bin/crew.py hook covers.txt --platform linkedin --detail
```

## 4. Polish, then get approval

```bash
python3 ../crew/bin/crew.py polish slides.txt --report -o slides.txt
python3 ../crew/bin/crew.py check slides.txt
```

Fix what the report flags by hand. Show the slide copy as a numbered list and
ask: **"Is the copy right before I make the slides?"** Do not render until
they say yes. Changing text after rendering means rendering again.

## 5. Render

```bash
python3 ../crew/bin/crew.py slides slides.txt --out carousel --size portrait
```

Optional: `--color "#hex"` (defaults to `brand_color`), `--handle "Name"`
(defaults to the profile handle), `--dark`. Show every line it prints. Fix
any slide it says runs past the safe area or carries too many words, then
render again. If it says Chrome was not found, tell the user to open
`carousel/slides.html` in a browser and use Print, then Save as PDF.

## 6. Write the post above it

Short: the opening line, two or three lines on why the slides matter, one
ask. Then run the same checks as any post:

```bash
python3 ../crew/bin/crew.py preview caption.txt --platform linkedin
python3 ../crew/bin/crew.py polish caption.txt --report -o caption.txt
python3 ../crew/bin/crew.py check caption.txt
```

## 7. Hand it over

Give the path to `slides.pdf`, the post text in a code block, then:

```
CAROUSEL READY
cover       [formula] score / band
slides      N at 1080x1350, warnings 0
file        carousel/slides.pdf
post        cut ok, human score PASS
next        linkedin-plan to slot it into the week
```

Ask: **"Upload this, or change a slide first?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format carousel --skill linkedin-carousel \
  --hook "Formula Name" --first-line "the cover line"
```

Remind them: upload the PDF as a document and give it a title, since LinkedIn
shows that title on the post.

## Never

- render before the copy is approved
- cram a slide past the warning the tool prints
- put invented statistics on a slide, where they look most like fact
- use logos, photos or charts the user has no right to share
- post anything: the user uploads it
