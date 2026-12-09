---
name: linkedin-profile
description: >-
  Gives a LinkedIn profile a score from 0 to 100 using a 13-point rubric
  (headline, About, Featured, banner, photo, experience, skills, custom URL,
  follow setup, activity, recommendations, contact path) and then rewrites the
  parts that cost the most points first. Use when the user says "review my
  LinkedIn profile", "fix my headline", "rewrite my About", "why is nobody
  following me", "audit my profile", or is about to start posting and wants
  the profile ready for visitors.
---

# linkedin-profile

**You get:** a score out of 100 with the reason for every point lost, then
new copy for the sections that matter most, in the order to fix them.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). Rubric: `rubric.json` in this folder.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience`, `offer`, `link`, `language`, **Proof I can use**
  and **Off limits**. Write in the profile language unless the request names
  another (some people keep LinkedIn in a different language: ask if unsure).

## 2. Get the profile

Ask them to paste each section as text: headline, About, Featured items,
experience entries, top skills, URL, whether visitors see Follow or Connect,
and how often they posted last month. Screenshots of the banner and photo
help. Never ask for a password or to log in as them. Anything not shared is
scored zero and marked "not seen".

## 3. Score it

Read `rubric.json`. Give each criterion full, half or zero points using its
descriptions, and write one line of evidence for each score. Be strict: a
kind score helps nobody. Show a table:

| Criterion | Points | Out of | Why |
|---|---|---|---|

Total it. Rough reading: 80+ ready for visitors, 60 to 79 leaking followers,
under 60 fix before posting more.

## 4. Order the fixes

Sort by **points lost multiplied by how many visitors see it**. The headline
shows up beside every post and comment, so it usually goes first, then the
photo, About opening, Featured and banner. Effort counts too: a two-minute
fix (custom URL, follow button) moves up if it costs points.

## 5. Rewrite, fix-first

For each section in that order:

**Headline** (LinkedIn allows roughly 220 characters; the first 60 or so show
in most places). Write three versions using different angles (outcome for
whom, method, proof). Score them as openings:

```bash
python3 ../crew/bin/crew.py hook headlines.txt --platform linkedin --detail
```

**About.** First lines speak to the reader's situation; then proof from the
profile (or `{{your number}}`), what they offer, one next step. Check what
shows before "see more":

```bash
python3 ../crew/bin/crew.py preview about.txt --platform linkedin
```

**Featured, banner, photo, experience, skills, URL, follow setup.** Give
concrete instructions: what to pin and in which order, what the banner should
say, which three skills to move to the top, the exact custom URL to request.

Then polish every piece of new copy:

```bash
python3 ../crew/bin/crew.py polish rewrite.txt --report -o rewrite.txt
python3 ../crew/bin/crew.py check rewrite.txt
```

## 6. Hand it over

Show the score table, then each rewrite in a code block in fix order, then:

```
PROFILE SCORED
score       NN / 100 (seen N of 13 sections)
fix first   headline, photo, about
gain        up to NN points if all fixes land
human       rewrite score PASS
next        linkedin-plan, so new visitors find fresh posts
```

Ask: **"Which of these will you change today?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format profile --skill linkedin-profile \
  --first-line "new headline" --notes "score NN/100 before"
```

Suggest re-running the score after the changes to see the new total.

## Never

- add job titles, employers, degrees or results the user did not give
- promise that a profile change will bring a set number of followers or leads
- copy another person's headline or About
- change the profile for them: the user edits LinkedIn themselves
