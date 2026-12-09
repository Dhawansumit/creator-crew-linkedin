---
name: linkedin-dm
description: >-
  Writes respectful one-to-one LinkedIn outreach: a short connection note, the
  opening message once they accept, and no more than two follow-ups, with
  every thread tracked in a simple file so nobody gets chased twice. Use when
  the user wants "a connection note", "message this person", "reach out to a
  prospect", "follow up on LinkedIn", "they accepted, now what", or wants to
  contact a specific person without sounding like a sales bot.
---

# linkedin-dm

**You get:** a connection note short enough to fit, a first message that is
about the other person, and at most two gentle follow-ups, all written for
one real person and tracked in `~/.claude/creator/linkedin/dm-threads.md`.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `offer`, `audience`, `language`, `link`, **How I sound**, **Proof I can
  use** and **Off limits**. Write in the recipient's language if the user
  says it differs.
- Read `~/.claude/creator/linkedin/dm-threads.md` if it exists. If this
  person is already in it, continue that thread instead of starting over.

## 2. Learn about the person

Ask for their name, headline, one recent post or comment of theirs, and why
the user wants to talk to them (buyer, peer, collaborator, hiring). If there
is no genuine reason that relates to them, tell the user plainly: people
skip messages that are not about them.

## 3. The connection note

LinkedIn caps notes at roughly 200 characters on free accounts, and has
limited how many notes free accounts can send; both change, so keep it well
under. One reason you are reaching out that is about them, nothing to sell:

```
Your post on {{their topic}} matched what I see with {{audience}}. I write
about {{niche}} too. Would be good to be connected.
```

Count it: `wc -m < note.txt` (characters, including spaces).
Sending no note is also fine when there is shared context already.

## 4. The opener, once connected

- thank them briefly, then refer to something specific of theirs
- one useful thing: an observation, a resource they would want, a question
- one small, easy ask at most, such as a question they can answer in a line
- no calendar link, no pitch, no attachment in the first message

## 5. Follow-ups (two at most)

| When | What |
|---|---|
| 5 to 7 days of silence | add value: a relevant post, a short idea, a result from **Proof I can use** |
| about 10 days after that | a short, easy close: "No worries if the timing is off" |

After the second follow-up, the thread stops. If they say no, stop at once
and mark the thread closed.

## 6. Polish

Put every message in `dm.txt`, then:

```bash
python3 ../crew/bin/crew.py polish dm.txt --report -o dm.txt
python3 ../crew/bin/crew.py check dm.txt
```

Fix flags by hand. Read each message as the recipient: does it sound like it
was written only for them?

## 7. Hand it over

Show the note, the opener and the follow-ups, each in a code block
with the day to send it, then:

```
OUTREACH READY
to          Name, reason
note        NNN characters
messages    first + N follow-ups
human       score PASS
next        linkedin-inbox when they reply
```

Ask: **"Send the note now, or change it?"**

On yes, add or update a block in `~/.claude/creator/linkedin/dm-threads.md`:

```
## Name (headline)
reason: buyer | stage: note sent | sent: 2026-12-15 | next: check on 2026-12-22
```

and log it:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format dm --skill linkedin-dm \
  --first-line "first line of the note" --notes "to: Name, stage: note"
```

## Never

- send messages for the user or suggest automation tools, bots or mass sends
- write a third follow-up, or follow up after a no
- pretend to have met, worked with, or been referred by someone
- invent mutual connections, results or clients
- ask for anyone's login or scrape personal contact details
