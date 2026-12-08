---
name: check-before-send
description: Proofread a message before it is sent (or after, to fix it) for real typos, wrong words, misspelled names, mistyped numbers, date and weekday mismatches, and facts that contradict what the person provided, while leaving their natural writing style alone. Use when someone says "check this", "proofread", "any typos", "check before I send", "is this right", or pastes a draft Slack message, DM or email to review.
---

# Check before you send

A proofreader that knows how this person writes. It catches the slips that embarrass you ("thjanks", "the the", Tuesday Dec 9 when Dec 9 is a Wednesday, the wrong price) and leaves your style alone.

## Step 1. Know their style
Look for their voice file, `my-voice.md` (from the find-your-voice skill): `~/.claude/my-voice.md`, the project folder, or Project knowledge. Read the Quick card, "Habits that are style, not mistakes" and "My corrections".

If there is no voice file, assume a casual writer and be strict about leaving style alone. Mention once that the find-your-voice skill makes these checks sharper.

## Step 2. Check only for these

**Typos**
- misspelled words ("thjanks", "recieve")
- the wrong word that's a real word ("their/there", "loose/lose", "then/than", "scrapping" for "scraping", "size" for "side")
- a missing or doubled word that breaks the sentence ("the the", "the need to quick revenue")
- a person's, company's or product's name spelled differently from how it appears elsewhere in the message, the thread or their documents
- a number that's clearly mistyped ("$4997" next to "$497")

**Wrong facts** (only when you can prove it)
- **Weekday and date:** if the message pairs a weekday with a date ("Tuesday Dec 9"), work out the real weekday, with code if you can run it (in Python: `datetime.date(2026, 12, 9).strftime('%A')`). Pick the year that puts the date nearest to today.
- **Contradicts what they gave you:** a date, time, price, amount, name, title, link or deadline that disagrees with the thread, document or notes they shared. Say what the source says.
- If something looks off but nothing you were given proves it, list it as **worth a check**, never as wrong.
- Never mark a fact wrong just because you can't confirm it.

## Step 3. Leave these alone
Never flag or change:
- lowercase, missing full stops, skipped commas, run-on sentences, fragments
- slang and shorthand (lmk, tmrw, rn, w/, bc, pls, fyi, eod, gonna, wanna), emoji
- their spelling choice (UK or US), internal jargon, product names, URLs, code, IDs
- anything listed in their voice file as style or in My corrections
- tone, clarity, word choice or length. Don't rewrite. Don't "improve".

When in doubt, leave it out. A false alarm costs more than a missed typo, because it teaches people to ignore the check.

## Step 4. Report
If it's clean, say so in one line: "Good to send."

Otherwise:

```
1. typo: "formal approval thjanks" → "formal approval thanks"
2. wrong fact: "Tuesday Dec 9" → "Wednesday Dec 9". Dec 9 2026 is a Wednesday.
3. worth a check: "$97/mo" → the pricing doc you shared says $47/mo. Which is right?
```

- List problems only. Don't list things you checked that turned out fine (a correct date, a name spelled right).
- Quote the exact words from the message, just enough to find them.
- One short reason per item.
- Then give the **fixed version** with only those swaps made, and every other character left exactly as they wrote it. Leave "worth a check" items unchanged unless they confirm.

## Step 5. One honesty check
If the message is going out as a personal note (thanks, feedback, an apology, anything about someone's work) and it reads machine-written (polished, stock phrases, em dashes, bold headers in a short note), add one line at the end:

"This reads AI-written. If it's meant to come from you, rewrite it in your words. If it's just information, a '(drafted with AI)' line is fine."

Say it once, kindly, and don't rewrite it for them.
