---
name: linkedin-plan
description: >-
  Plans one LinkedIn week that fits the hours the creator really has: which
  days to post, which format each day (text post, document carousel, a story,
  a how-to), what each post is about, and who to engage with before and after.
  Writes the shared plan file and a calendar file they can import. Use when
  the user asks for "my LinkedIn week", "what should I post this week",
  "content calendar", "LinkedIn schedule", or has no idea what to post on
  Tuesday.
---

# linkedin-plan

**You get:** a week of LinkedIn posts sized to the profile's
`hours_per_week`, written into `~/.claude/creator/plan.md`, turned into
`plan.ics` for their calendar, plus about ten people to engage with and when.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `hours_per_week`, `posting_days`, `timezone`, `niche`, `audience`,
  `offer` and **What I believe that others in my niche do not**. If
  `hours_per_week` or `posting_days` is empty, ask for it once and save it with
  `python3 ../crew/bin/crew.py profile set hours_per_week 3`.
- Read what exists: `trends/linkedin.md` (what is working in the niche),
  `stats/linkedin.csv`, `~/.claude/creator/linkedin/next-week.md` (the three
  changes from the last `linkedin-review`, which this week must apply), and
  `python3 ../crew/bin/crew.py log list --platform linkedin --last 10` so
  the week does not repeat last week.

## 2. Size the week

Rough effort per item, adjust if the user knows better:

| Item | Time |
|---|---|
| text post | about 45 minutes with this crew |
| document carousel | about 2 hours |
| daily engagement block | 15 to 20 minutes |

Fit posts into `hours_per_week` after reserving engagement time. One good
post beats three rushed ones. Use `posting_days` as the only posting days.
If the hours do not stretch, say what you cut.

## 3. Choose the mix

Rotate formats and purposes across the week. No polls. For example:
- a **story** post (something that happened, with a cost or a turn)
- a **how-to** post or carousel (steps they can use today)
- a **stance** post (one belief from the profile that others in the niche
  would argue with)
- a **proof** post only if **Proof I can use** has something real

Each slot gets a working title, the format, an opening formula from
`../crew/data/hooks.json` (prefer winners from the trends file), and the
skill that will write it.

## 4. Write the plan file

`plan.md` is shared by every platform. Keep any lines for other platforms and
replace only this week's `linkedin` lines. One line per item, times in the
profile timezone:

```
2026-12-15 08:30 | linkedin | post | The quote I lost by replying too fast
2026-12-17 12:00 | linkedin | carousel | Five checks before you send a proposal
2026-12-15 08:00 | linkedin | engage | 15 minutes of comments before posting
```

If the user does not know their best hour, leave the time off a line and pass
`--default-time` instead of guessing. Then:

```bash
python3 ../crew/bin/crew.py calendar ~/.claude/creator/plan.md --default-time 09:00
```

It writes `plan.ics` next to `plan.md`. Always pass the file path. Show the
output and tell them to import it (Google Calendar: Settings, then Import).

## 5. Name the people

List about ten accounts to engage with this week: a few peers at their level,
a few slightly bigger, a few likely buyers or people in the `audience`. Take
names from the trends file or ask the user for them; never invent people.
For each: why them, and when (for example in the block before each post goes
live, and on the day after). Point to `linkedin-comment` for the comments.

## 6. Hand it over

Show the week as a table (day, time, format, title, skill), the engagement
list, then:

```
WEEK PLANNED
posts       N (N text, N carousel)
time        about N of N hours
engage      N blocks, 10 people
files       plan.md, plan.ics
next        linkedin-post for the first slot
```

Ask: **"Does this week work, or should I move something?"**

On yes, log the plan once:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format plan --skill linkedin-plan \
  --status planned --notes "week of 2026-12-14, N posts"
```

## Never

- plan more than the hours allow
- hard-code a posting time or timezone that did not come from the profile or the user
- overwrite other platforms' lines in `plan.md`
- invent people to engage with or claim to know who will reply
