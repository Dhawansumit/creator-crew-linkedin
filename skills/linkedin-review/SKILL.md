---
name: linkedin-review
description: >-
  Post-mortem on recent LinkedIn posts from the creator's real analytics
  export: imports the file, ranks posts by engagement rate and by multiple of
  their own median (not raw impressions), connects results to the opening
  formulas in their log, and ends with three changes for next week's plan. Use
  when the user says "how did my posts do", "review my LinkedIn analytics",
  "what worked last month", "why did this post flop", or has downloaded their
  LinkedIn analytics.
---

# linkedin-review

**You get:** a clear read of which posts beat your own normal and why,
which openings keep working for you, and three specific changes that the
next `linkedin-plan` will use.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `posting_days` and `niche`. Write in the profile language.
- Read `~/.claude/creator/linkedin/next-week.md` if it exists, to check
  whether last time's changes were tried.

## 2. Get the export

Explain how: on LinkedIn, open the analytics for posts or for the creator
profile, choose the date range, and use Export. The file usually arrives as
`.xlsx` with several sheets. Ask them to open it and save the sheet that lists
individual posts as CSV. Never ask for their login.

The tool needs at least three posts and a column for impressions. Reactions,
comments and reposts are picked up if present.

## 3. Import it

```bash
python3 ../crew/bin/crew.py stats linkedin.csv --platform linkedin --save
```

Show the output, including the `columns used` line: if a column was matched
wrongly, say so. LinkedIn exports often have no post text, so the "title" may
be the post URL; that is fine. The `--save` copy goes to
`~/.claude/creator/stats/linkedin.csv` for `crew-report`.

## 4. Rank two ways

The tool ranks by multiple of their own median impressions. Also rank by
engagement rate (reactions, comments and reposts divided by impressions), using
the JSON:

```bash
python3 ../crew/bin/crew.py stats linkedin.csv --platform linkedin --json
```

Sort `posts` by `engagement_rate` yourself. A post high on both lists is a
real winner. High reach but low engagement often means a broad opening that
did not deliver. Low reach but high engagement means the idea was right; the
opening or timing was not. Ignore raw impressions as a measure of quality.

## 5. Connect to what was written

```bash
python3 ../crew/bin/crew.py log list --platform linkedin --last 40 --json
```

Match log entries to posts by URL first, then by date. For each matched post
note its `hook_formula`. Then report:
- which formulas show up among posts at 1.5x or more of the median
- which formulas show up at the bottom
- weekday pattern from the stats output (only if 2+ posts per day)
- anything the user remembers (topic, a big account commenting)

With fewer than about ten matched posts, call these hints, not conclusions.
Never fill gaps with guessed numbers.

## 6. Three changes

Write exactly three, each concrete and testable next week, for example:
- "Open two posts with Price Tag; it led your top three"
- "Move Thursday's post to Tuesday, your Tuesday multiple was 2.0x"
- "Turn the best-engagement post into a carousel"

Save them to `~/.claude/creator/linkedin/next-week.md` with today's date,
the numbers behind each, and how to tell next time whether it worked.

## 7. Hand it over

Show both rankings, the formula findings and the three changes, then:

```
REVIEW DONE
posts       N, median NNNN impressions
winners     N at 2x or more, best N.Nx
formulas    top [name], bottom [name]
changes     3 saved to linkedin/next-week.md
next        linkedin-plan, which reads those changes
```

Ask: **"Plan next week with these three changes?"**

On yes, log the review and hand over to `linkedin-plan`:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format review --skill linkedin-review \
  --status done --notes "N posts, 3 changes saved"
```

## Never

- judge posts by raw impressions alone
- invent numbers for posts missing from the export
- claim a cause from one post; say "worth testing"
- ask for their LinkedIn password or to log in for them
