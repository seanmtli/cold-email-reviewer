# Cold Email Reviewer

A Claude skill that scores your cold networking and outreach emails before you hit send.

Paste a draft — an informational-interview request, a coffee-chat ask, alumni or
mutual-connection outreach, a "reaching out about a role" email — and Claude grades it on
**six dimensions**:

1. **The Ask** — can they say yes in 10 seconds?
2. **Evidence of Homework** — do you prove you actually know something about them?
3. **Commonality** — real shared thread, or manufactured filler?
4. **Length** — does it drag or repeat itself?
5. **Template Test** — could this exact email go to five other people?
6. **Voice & Tone** — sounds like a person, or like a generator?

You get a tight **Report Card** with a Strong / Okay / Weak on each, the single biggest lever
to pull, and a plain "ready to send?" verdict. It's a **critique tool, not a drafter** — it
tells you what to fix, it doesn't write the email for you (unless you ask).

## What you need

This is a skill that runs **inside Claude** — it isn't a standalone app. You need Claude, and
skills require a **paid Claude plan**. If you don't have Claude yet, jump to
[Don't have Claude yet?](#dont-have-claude-yet).

---

## Install — Claude Code (terminal)

```bash
git clone https://github.com/seanmtli/cold-email-reviewer.git
mkdir -p ~/.claude/skills
cp -r cold-email-reviewer/networking-email-reviewer ~/.claude/skills/
```

That's it. `~/.claude/skills/` is your **personal** skills folder, so the skill is now
available in every project.

Use it in Claude Code either way:

- Type `/networking-email-reviewer`, **or**
- Just paste an email and say *"review this cold email."*

> If Claude Code was already running when you first created `~/.claude/skills/`, restart
> `claude` so it picks up the new folder. Edits to an existing skill are picked up live.

---

## Install — claude.ai (web or desktop app)

Requires **Pro, Max, Team, or Enterprise** with **Code execution** turned on.

1. Turn on code execution: **Settings → Capabilities**, enable **Code execution**.
2. Download **[`networking-email-reviewer.zip`](networking-email-reviewer.zip)** from this repo
   (click the file, then **Download**).
3. In Claude: **Settings → Capabilities → Skills → Upload skill**, and select the zip.
4. Test it — start a chat, paste a draft email, and ask for feedback.

The zip is already packaged the way claude.ai expects (the skill folder as the single
top-level entry), so no unzipping or repackaging is needed.

---

## Don't have Claude yet?

**Use it in your browser (claude.ai):**
Sign up at **[claude.ai](https://claude.ai)**. Skills need a paid plan (Pro, Max, Team, or
Enterprise) with code execution enabled, then follow the
[claude.ai install steps](#install--claudeai-web-or-desktop-app) above.

**Use it in your terminal (Claude Code):**

```bash
npm install -g @anthropic-ai/claude-code
```

Needs [Node.js](https://nodejs.org). Then run `claude` in any project folder. Claude Code
requires a paid Claude plan or API access. Full docs:
**[code.claude.com/docs](https://code.claude.com/docs/en/skills)**.

---

## How to use it

1. Paste your draft email and ask Claude to review it.
2. Answer the two intake questions it asks — *why* you're really reaching out, and what your
   *commonality* with the person is (if any). Honest answers here make the feedback sharp.
3. Read the Report Card and fix the biggest lever first.

**Optional — make it sharper:** the first time you use it, Claude may ask for 2–4 of your own
real cold emails (some that worked, some that didn't) to calibrate against your instincts
instead of generic best-practice advice. Worth doing if you send outreach often.

---

## License

MIT — see [LICENSE](LICENSE). The skill itself lives in
[`networking-email-reviewer/SKILL.md`](networking-email-reviewer/SKILL.md).
