---
name: linkedin-trends
description: >-
  Finds out which LinkedIn posts are working in the creator's niche right now:
  collects 10 to 30 recent posts, sorts them by how much each outperformed
  that author's usual result (not by raw reach), names the opening formulas that
  keep winning, and shows how to use them without copying anyone. Use when the
  user asks "what is working on LinkedIn", "what's trending in my niche",
  "which hooks are working", "find me post ideas", or before planning a week.
---

# linkedin-trends

**You get:** a ranked table of posts that outperformed their own author,
saved as `~/.claude/creator/trends/linkedin.md` so every other LinkedIn skill
reads it, and a short list of openings to adapt in the user's own voice.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience` and `language`. Write the summary in the profile
  language unless the request names another.
- If `trends/linkedin.md` already exists and is under two weeks old, show it
  and ask whether to refresh it.

## 2. Collect the sample

Ask the user to gather 10 to 30 posts from the last few weeks, from 5 or more
accounts in their niche, including smaller accounts. They can paste them, or
you can read pages they point you to. For each post you need:

| Column | What to put |
|---|---|
| account | the author's name |
| followers | from their profile |
| median | that author's typical number on recent posts, same metric as `views` |
| views | the post's number: impressions if the author shared them, otherwise reactions |
| hook | the first line, exactly as written |
| url | link to the post |

LinkedIn rarely shows impressions publicly, so most rows will use reactions.
That is fine as long as `views` and `median` use the **same** metric on each
row: count reactions on the author's last 8 to 10 posts and take the middle
value. Leave `median` empty only if you cannot get it; the tool then falls
back to followers, which is a weaker comparison and is marked with `*`.
Keep extra columns (for example `reactions`) if useful; the tool ignores them.

Write it tab-separated as `li-trends.tsv` with exactly that header row:

```
account	followers	median	views	hook	url
```

Never estimate a number you did not see. Leave a cell empty instead.

## 3. Rank

```bash
python3 ../crew/bin/crew.py trends li-trends.tsv --platform linkedin --save
```

By default only posts at 2x or more of their baseline count. Use `--min 1.5`
for a small sample. Show the full output. The ranking is the point: a post
with modest reach that tripled its author's usual result tells you more than
a famous account's average day.

## 4. Read the pattern

From the saved table, write up to five findings, each tied to rows:
- which formulas appear more than once among the winners
- what the winning openings share (a number, a named cost, a direct claim,
  a short length, a first-person story)
- what the losers have in common, if anything stands out
- any `unclassified` winners: describe their shape in plain words

## 5. Adapt, do not copy

For the top three patterns, write one opening the user could actually post,
built from **their** proof and **their** topic. Keep the structure, change the
subject, the numbers and the wording. If an adaptation still reads close to
the original, rewrite it. Score them:

```bash
python3 ../crew/bin/crew.py hook adapted.txt --platform linkedin --detail
python3 ../crew/bin/crew.py polish adapted.txt --report
```

## 6. Hand it over

Show the ranked table, the findings, then the adapted openings, then:

```
TRENDS SAVED
sample      N posts, N accounts
winners     N at 2x or more of their own baseline
top formula [name] x N
file        ~/.claude/creator/trends/linkedin.md
next        linkedin-post or linkedin-plan using these openings
```

Ask: **"Want me to turn the best one into a post?"**

If they pick one and approve the finished post, the post skill logs it.

## Never

- copy another creator's line, story or carousel and present it as the user's
- rank by raw reactions across accounts of very different size
- make up follower counts, medians or reactions to fill the table
- scrape behind a login or use tools that break LinkedIn's terms
