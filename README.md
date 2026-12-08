# Write like you

Two free Claude skills for using AI on team messages without turning your team into a bunch of bots talking to each other.

**[Download find-your-voice.zip](https://github.com/zakkonanz-creator/write-like-you/releases/latest/download/find-your-voice.zip)** · **[Download check-before-send.zip](https://github.com/zakkonanz-creator/write-like-you/releases/latest/download/check-before-send.zip)**

## What they do

**find-your-voice** reads 20 to 40 messages you actually typed and writes down how you write: how long your messages are, how you open and close, the words you use, and the ones you never would. Then it drafts Slack messages, DMs and emails that sound like you, so your rewrite takes a minute instead of ten.

**check-before-send** proofreads a message before it goes out. It catches the slips that hurt ("thjanks", "the the", Tuesday Dec 9 when Dec 9 is a Wednesday, a price that doesn't match the doc you shared) and leaves your style alone. Lowercase, no full stops, "lmk", emoji: all fine. If it isn't sure a fact is wrong, it asks instead of guessing.

They work together. Once you have a voice file, the checker reads it and stops "fixing" the way you naturally write.

## How I use AI for messages

- AI drafts in my voice. I read it and rewrite it before it goes out.
- If a message is really just AI passing information along, that's fine. I say so with a "(drafted with Claude)" line.
- I never dress an AI message up as a personal one. People can tell, and it hurts culture.
- AI checks me. It doesn't talk for me.

## Install

**Claude (web or desktop app)**
1. Download the two zips above.
2. In Claude, open Settings and find Skills (under Capabilities). Make sure skills are turned on.
3. Upload each zip.
4. Start a chat and say "find my voice". Paste in 20 to 40 of your own messages when it asks.
5. Save the `my-voice.md` it gives you into a Project, so every chat in that Project can use it.

**Claude Code**
```bash
git clone https://github.com/zakkonanz-creator/write-like-you
cp -r write-like-you/skills/* ~/.claude/skills/
```
Or add it as a plugin: `/plugin marketplace add zakkonanz-creator/write-like-you`, then `/plugin install write-like-you`.
Your voice file is saved to `~/.claude/my-voice.md`.

## Good to know

- **Use your own messages, from before you wrote with AI if you can.** AI-written samples teach it the AI's voice, not yours. The skill sets those aside.
- **Take private things out of the samples first:** customer names, numbers, emails, anything HR.
- **These run when you ask.** They don't watch your Slack or send anything for you.
- **When a draft doesn't sound like you, say so.** It adds a correction to your voice file, and corrections win.

MIT licence. By Zak Konanz.
