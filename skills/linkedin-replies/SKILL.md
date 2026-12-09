---
name: linkedin-replies
description: >-
  Sorts the comments under the creator's own LinkedIn post into potential
  buyers, real disagreement, peers, supporters and noise, then drafts replies
  in the order that keeps the conversation (and the post's reach) going. Use
  when the user pastes comments from their post and says "help me reply",
  "how do I answer this comment", "someone pushed back", "who should I reply to
  first", or has a post that is getting more comments than they can handle.
---

# linkedin-replies

**You get:** every comment sorted into five groups, a reply order, and a
draft reply for each comment worth answering, written so the thread grows
instead of ending.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `offer`, `audience`, `language`, **How I sound**, **Proof I can use**
  and **Off limits**. Reply in the language the commenter used.

## 2. Get the thread

Ask for the post text and the comments, each with the commenter's name,
headline if shown, and roughly when it was posted. Note which comments
already have replies.

## 3. Sort them

| Group | Signs |
|---|---|
| **Prospect** | describes the problem the user's `offer` solves, asks how it works, says "we have this issue too" |
| **Challenger** | disagrees with a reason, adds a counterexample, asks a hard question |
| **Peer** | someone in the niche adding their own angle or experience |
| **Supporter** | agrees or thanks, without much detail |
| **Noise** | one-word reactions, unrelated self-promotion, bots, hostile without a point |

A Challenger with a real argument is a gift: it keeps people reading.
Hostility with no argument is Noise.

## 4. Order the replies

1. **Prospects** first, publicly, then suggest a DM only if they invited one.
2. **Challengers** next: thoughtful disagreement draws the longest threads.
3. **Peers**, especially those whose network overlaps the `audience`.
4. **Supporters**: short, specific, ideally with a question back.
5. **Noise**: no reply, or hide or report spam on LinkedIn.

Within a group, go oldest first. Answering in the first hour or two after
posting usually helps the post most, so reply to the top of the list first.

## 5. Draft each reply

- respond to what they actually said, using a detail from their comment
- add one new thing: an example, a number from **Proof I can use**, a nuance
- for Challengers: grant what is right, then hold or adjust the point
  honestly. Changing your mind in public is allowed
- end with a short question when you want the thread to continue
- no links in public replies unless they asked; then suggest the first comment
- one to four lines each

Put all replies in `replies.txt`, then:

```bash
python3 ../crew/bin/crew.py polish replies.txt --report -o replies.txt
python3 ../crew/bin/crew.py check replies.txt
```

Fix every flag by hand. Make sure no two replies open the same way.

## 6. Hand it over

Show a table (commenter, group, reply yes or no), then the replies in order,
each in a code block with the name it answers, then:

```
REPLIES READY
comments    N
prospects   N   challengers N   peers N
replies     N drafted, in send order
skip        N noise
next        linkedin-dm for prospects who asked to talk
```

Ask: **"Send these in this order, or adjust any first?"**

On yes, log the batch once:

```bash
python3 ../crew/bin/crew.py log add --platform linkedin --format replies --skill linkedin-replies \
  --url "link to the post" --notes "N replies, N prospects"
```

Add each Prospect to `~/.claude/creator/linkedin/dm-threads.md` with the
date and what they said, so `linkedin-dm` can follow up.

## Never

- reply with the same line to several people
- argue with someone who is only trying to provoke; leave it
- claim results, clients or numbers the user has not given
- pitch in public replies when the person only asked a question
- post anything: the user replies on LinkedIn themselves
