---
name: find-your-voice
description: Learn how a person actually writes from their own messages and save it as a voice file (my-voice.md), then draft Slack messages, DMs and emails that sound like them. Use when someone says "find my voice", "learn how I write", "build my voice file", "write this like me" or "draft this in my voice", or before drafting any message they will send as themselves.
---

# Find your voice

Two jobs:
1. **Build the voice file** (once, then top it up). Read real messages the person typed and write down how they write.
2. **Draft in their voice** (any time). Write a message the way they would, then hand it back for them to read and rewrite.

The point is not to send more AI messages. It's to get a first draft that already sounds like you, so the rewrite is quick and the message that goes out is yours.

## Job 1: Build the voice file

### Step 1. Get real samples
Ask for 20 to 40 messages they typed themselves. A mix works best:
- Slack or Teams messages to teammates (short ones count)
- DMs
- a few emails to customers or partners, and a few to teammates
- one or two announcements or longer posts, if they have them

Tell them:
- **Older is better.** Messages from before they used AI to write are the cleanest. Anything AI drafted teaches the AI's voice, not theirs.
- **Leave the mess in.** Typos, missing full stops, lowercase, slang. That is the voice. Don't tidy it.
- **Take out anything private.** Customer names, phone numbers, emails, money figures, health or HR details. Swap them for [name], [amount] and so on.

If they have a Slack or email connector turned on, you may offer to pull their own sent messages instead, but only theirs, only with a clear yes, and still skip anything private.

### Step 2. Drop the samples that read AI-written
Set aside any sample with two or more of these, and say how many you set aside:
- em dashes or en dashes inside sentences, or semicolons
- "I hope this finds you well", "Great question", "Absolutely!", "Let me know if you have any questions", "Feel free to reach out"
- bold labels or headers in a short message, or tidy three-part lists
- words like leverage, seamless, streamline, delve, comprehensive, game-changer, "excited to announce"
- every comma and capital perfectly in place in a quick chat message

If almost everything gets set aside, tell them and ask for older messages.

### Step 3. Write the voice file
Write `my-voice.md` with these sections. Base every line on the samples. Never guess.

```
# How <first name> writes

## Quick card
5 to 8 plain lines someone could follow in 30 seconds: length, how they open, how they ask,
how they push back, how they sign off, punctuation habits, what they never do.

## Length
Typical length for: Slack/chat, DMs, emails, announcements. Give word ranges.

## Openings and closings
How messages start and end in each context, quoted from the samples ("Hey team,", "KK", "Cheers,").
Note where there is no sign-off at all.

## Habits that are style, not mistakes
Casing, dropped full stops, skipped commas, abbreviations (lmk, tmrw), emoji, spelling (UK or US).
A proofreader must leave these alone.

## Words they use
Their real phrases and verbs.

## Never
Words, phrases and formats they never use. Always include the AI tells from Step 2.

## Examples
3 to 6 short messages copied word for word from the samples (only with their OK, private details removed).

## My corrections
Empty at first. Each time they say "that doesn't sound like me", add a dated line here. These win over everything above.
```

Rules for the file:
- Describe, don't polish. If they write "can you pls send it thanks!", the file says so.
- Quote examples exactly. Never "improve" a quote.
- Keep it under about 1,200 words so it fits anywhere.

### Step 4. Save it where it will be used
- **Claude Code:** save to `~/.claude/my-voice.md` (or the project folder if they prefer).
- **Claude.ai or the desktop app:** give it as a file to download. Suggest they add it to a Project's knowledge, or paste the Quick card into their personal preferences, so every chat can use it.
- Tell them the **check-before-send** skill reads this same file, so it stops "fixing" their natural style.

Then show them the Quick card and ask: "Does this sound like you? What's off?" Put their answers under My corrections.

## Job 2: Draft in their voice

1. Load `my-voice.md` (ask for it if you can't find it). If there is none, offer to build it first, or draft plainly and say it isn't in their voice yet.
2. Ask only what you truly need: who it's to, what they need to say, and anything the reader must do.
3. Write it the way they would: their length, opening, closing and habits. Follow My corrections first.
4. Only use facts they gave you. If something is missing (a date, a price, a name), leave a clear gap like [date?] instead of making it up.
5. Hand it back with one line: "Read it and make it yours before you send." Don't send it for them.

### Is this a message from you, or from AI?
Help them be honest about it:
- **From them** (feedback, thanks, anything personal or sensitive): it's a draft. They rewrite it in their own words before it goes.
- **Just passing information along** (a status, a link, a summary): it's fine to send it as AI. Suggest a plain label at the end, like "(drafted with Claude)".
- **Never** dress an AI message up as a personal one. People can tell, and it costs trust.
