---
name: linkedin-inbox
description: >-
  Sorts a pasted LinkedIn inbox into buyers, hiring contacts, fellow creators,
  collaboration offers, favours, scripted outreach and junk, shows the clues
  that gave away a templated sequence, and drafts replies only for the
  messages worth answering, most valuable first. Use when the user pastes DMs
  or says "sort my inbox", "which messages should I answer", "is this a real
  lead", "help me reply to these", or is behind on LinkedIn messages.
---

# linkedin-inbox

**You get:** every message in one of seven piles, the reasoning for anything
marked as scripted, and ready-to-edit replies for the few that deserve one,
in the order to send them.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `offer`, `audience`, `niche`, `link`, **How I sound** and **Off
  limits**. Reply in the language each sender wrote in; otherwise use the
  profile language.
- Read `~/.claude/creator/linkedin/dm-threads.md` if it exists, so a known
  contact is not treated like a stranger.

## 2. Get the messages

Ask them to paste the threads, newest first, with the sender's name and
headline if visible. Never ask for a login or offer to open their account.
If there are more than 30, take the 30 most recent first.

## 3. Sort into piles

| Pile | What it looks like |
|---|---|
| **Buyer** | describes a problem the user's `offer` solves, asks about price, scope or timing |
| **Hiring** | a recruiter or hiring manager with a named role |
| **Fellow creator** | someone in a similar niche reaching out as a peer |
| **Collaboration** | podcast, guest post, co-hosted event, sponsorship, joint project |
| **Favour** | wants advice, an intro, feedback or a quick call, with nothing in return |
| **Scripted** | part of a templated outreach sequence (see step 4) |
| **Junk** | scams, crypto, fake job offers, link-only messages |

One pile per message. When torn between Buyer and Favour, ask: would solving
this be something they would normally pay for?

## 4. Explain every Scripted verdict

Name the clues you saw, for example:
- a pitch arriving straight after connecting, with no sign they read anything
- placeholders gone wrong (wrong name, `{company}`, a different niche)
- "just bumping this to the top of your inbox" follow-ups at fixed gaps
- praise that would fit any profile ("your content is impressive")
- a calendar link before any question about the user's situation

Two or more clues is Scripted. One clue alone: say it might be, and keep it
in its own pile.

## 5. Rank and draft

Order: Buyer, then Collaboration that fits the niche, then Hiring if the user
is open to it, then Fellow creator, then Favour. Scripted and Junk get no
draft: suggest archiving them, or a one-line polite no if the user prefers.

For each reply worth sending:
- answer what they actually asked in the first line
- one question that moves it forward (budget, date, the real problem)
- no links unless they asked for one; the profile `link` only if relevant
- short enough to read on a phone without scrolling

Put all drafts in `replies.txt`, then:

```bash
python3 ../crew/bin/crew.py polish replies.txt --report -o replies.txt
python3 ../crew/bin/crew.py check replies.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 6. Hand it over

Show the piles as a table (name, pile, one-line reason), then the drafts in
send order, each in its own code block, then:

```
INBOX SORTED
messages    N
buyers      N   collaboration N   hiring N
reply now   N drafts, best first
archive     N scripted, N junk
next        linkedin-dm to track the buyer threads
```

Ask: **"Which of these do you want to send?"**

For each reply they approve, add a line to
`~/.claude/creator/linkedin/dm-threads.md` (name, pile, date, what was sent,
next step) and log it:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format dm-reply --skill linkedin-inbox \
  --first-line "first line of the reply" --notes "pile: buyer"
```

## Never

- send anything: the user copies each reply into LinkedIn
- quote a price, date or promise that did not come from the user
- label someone a scammer in a reply; just do not reply
- pass on personal details from one thread into another
