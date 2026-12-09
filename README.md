<div align="center">

# Creator Crew for LinkedIn

**An AI content team for your LinkedIn, running inside Claude.**

Eleven skills that plan your week, write posts whose first lines survive the "see more" cut, render document carousels to PDF, triage your inbox, reply to comments, and learn from your own analytics. In your voice, in your language.

![License: MIT](https://img.shields.io/badge/license-MIT-6d4aff)
![Claude skills](https://img.shields.io/badge/Claude-skills-0f9d8a)
![No API keys](https://img.shields.io/badge/API%20keys-none-2f6fe4)
![Any language](https://img.shields.io/badge/language-any-d93b62)

<img src="assets/crew-flow.svg" alt="How the Creator Crew LinkedIn agents work together" width="100%">

</div>

## Start here (2 minutes, no coding)

**1. Install.** Pick whichever matches how you use Claude:

| You use | Do this |
|---|---|
| **Claude Code** (terminal or desktop app) | Type `/plugin marketplace add Dhawansumit/creator-crew-linkedin` then `/plugin install creator-crew-linkedin@creator-crew-linkedin` |
| **Claude Code, the lazy way** | Paste `https://github.com/Dhawansumit/creator-crew-linkedin` into Claude and say *"install these skills"* |
| **Manual** | `git clone https://github.com/Dhawansumit/creator-crew-linkedin.git` then copy everything in `skills/` into `~/.claude/skills/` |

**2. Set up once.** Type `/crew`. Claude asks two short rounds of questions (what you post about, who for,
which language, your timezone, how many hours a week) and asks for 2 or 3 of your own posts so it learns how
you sound. You only do this once: every skill reads the same profile.

**3. Just ask.** Commands are optional. Plain sentences work:

> *"write a LinkedIn post about what I learned from my first 10 clients"*

Nothing is ever posted for you. The crew drafts, checks and plans. You post.

## The 11 skills

| Skill | What it does |
|---|---|
| `/linkedin-post` | One idea into a post: scored openings, a full draft, and a preview of what shows before "see more". |
| `/linkedin-carousel` | Document posts: slide copy approved first, then a ready-to-upload PDF. |
| `/linkedin-inbox` | Sorts your messages, spots automated sequences, drafts the replies worth sending. |
| `/linkedin-trends` | Which openings are winning in your niche, judged against each author's usual numbers. |
| `/linkedin-plan` | The week, sized to your hours, exported as a calendar file with reminders. |
| `/linkedin-profile` | Grades your profile out of 100, then fixes the weakest parts first. |
| `/linkedin-comment` | Comments that build your reputation on other people's posts. Never "Great post!". |
| `/linkedin-replies` | Sorts the comments under your post and drafts replies in the order that matters. |
| `/linkedin-dm` | Connection notes, first messages and at most two follow-ups. No automation, no spam. |
| `/linkedin-repurpose` | One video, newsletter or talk into a week of standalone posts and a carousel. |
| `/linkedin-review` | Reads your LinkedIn analytics export and shows what beat your own median. |
| `/crew` | Shared home base: your profile, the polish pass, and which skill to use next. |

## Checked by real tools, not vibes

Every pack ships `crew.py`, one toolkit with 17 commands. It runs on plain Python 3.8+ with no installs,
no network and no API keys. The skills call it for you, but you can run it yourself too.

Every post is previewed the way a scrolling reader sees it, before you publish:

```
$ python3 skills/crew/bin/crew.py preview post.txt --platform linkedin
PREVIEW  LinkedIn post - what people see before they tap
  +----------------------------------------------------------------+
  | Most people think LinkedIn growth is about posting more. I     |
  | tested it for 60 days.                                         |
  |                                                                |
  | Posting daily got me 1,900 impressions a post. Posting ...     |
  | more                                                           |
  +----------------------------------------------------------------+
  (mobile cut shown at 140; desktop shows about 210)
  [  ok] opening            starts with the point
  [  ok] first word         no tag or mention at the very start
  [  ok] first line fits    81 chars of 140 visible
  [  ok] length             290 / 3000 chars
  [  ok] hashtags           0 (aim for 3 or fewer, specific ones)
  [  ok] call to action     found near the end
  [  ok] links              none in the body
  [  ok] white space        short paragraphs
```

Every draft also passes through the **polish** step before you see it. It removes AI filler phrases and
the hidden characters that keyboards never type. Unlike simple find-and-replace cleaners, it **keeps** the
joiners that emoji such as family and flag sequences need, and the ones that Hindi, Bengali, Arabic and
other scripts use inside words:

```
$ python3 skills/crew/bin/crew.py polish draft.txt --report
We use solid tools, it's a big shift.

------------------------------------------------------------
POLISH REPORT  (language: en)
  hidden characters removed: 0
  typography fixes: 3
       1 x em dash
       2 x curly single quote
  word swaps: 4
       1 x "in today's fast-paced world" -> '(cut)'
       1 x 'game-changer' -> 'big shift'
       1 x 'leverage' -> 'use'
       1 x 'robust' -> 'solid'
```

## What makes Creator Crew different

- **Set up once.** Your voice, language and timezone live in one profile that every skill reads.
- **Any language.** Set it in your profile, or override per request (*"write this one in Spanish"*). Checks that
  only make sense in English are skipped, and the report says so.
- **Your week lands in your calendar.** Plans export to a `.ics` file with reminders for Google, Apple or Outlook calendars.
- **Learns from your own numbers.** Import the analytics export from the app; the crew compares each post with
  *your* median, not someone else's follower count, and links results to the hook formulas you used.
- **Real files, not just text.** Document carousels render to a ready-to-upload PDF. Plans render to a calendar file.
- **Honest by design.** No invented numbers, results or testimonials. Missing proof shows up as `{{your number}}`.
- **Tested.** `python3 -m unittest discover tests` runs the toolkit's test suite.

## Your data stays yours

Everything the crew remembers lives in `~/.claude/creator/` on your own machine: your profile, a log of what you
approved, your plan, trend notes and imported stats. Nothing is uploaded, and no social media login is ever needed.

## Tutorials

Video walkthroughs (installing, first setup, and each skill) are coming soon and will be linked here.

## FAQ

**Does it post for me?** No. It never asks for your passwords. You stay in control of what goes out.

**Do I need to know Python?** No. Claude runs the tools. You just talk to it.

**Windows?** Yes, anywhere Claude Code and Python 3.8+ run.

**Can I change the word lists or hook formulas?** Yes. They are plain JSON in `skills/crew/data/`, and you can add
your own words in `~/.claude/creator/lexicon-<language>.json` without touching the repo.

## License

MIT. See [LICENSE](LICENSE).
