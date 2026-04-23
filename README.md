<p align="center">
  <h1 align="center">TheSUSS</h1>
  <p align="center">Two Claude Code skills that make dev life less boring.</p>
  <p align="center">
    <a href="https://github.com/Hadar01/TheSUSS/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" />
    </a>
    <a href="https://github.com/Hadar01/TheSUSS/stargazers">
      <img src="https://img.shields.io/github/stars/Hadar01/TheSUSS?style=social" alt="GitHub Stars" />
    </a>
    <a href="https://github.com/Hadar01/TheSUSS/forks">
      <img src="https://img.shields.io/github/forks/Hadar01/TheSUSS?style=social" alt="GitHub Forks" />
    </a>
    <img src="https://img.shields.io/badge/Claude-Code_Skills-blueviolet?logo=anthropic" alt="Claude Code Skills" />
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" />
  </p>
  <p align="center">
    <a href="#sus--find-the-imposters">/sus</a> &bull;
    <a href="#changelog--release-notes-people-actually-read">/changelog</a> &bull;
    <a href="#install">Install</a>
  </p>
</p>

---

## `/sus` — Find the Imposters

Your codebase is full of code that's **lying to you**. Functions that don't do what their name says. Tests that test nothing. Try/catch blocks that catch everything and do nothing. `/sus` finds them all.

> **Think of it as a code review that's actually fun to read.**

<details>
<summary><b>See example output</b></summary>

```
> /sus

🚨 EMERGENCY MEETING 🚨
SUS REPORT — 7 imposters found among 142 crewmates

📛📛📛 CRITICAL — THE DOUBLE AGENT
auth/middleware.ts:142 — catchError()
This try/catch catches EVERYTHING and logs NOTHING.
It's not error handling — it's evidence destruction.

   try {
     await validateSession(req);
   } catch (e) {
     // TODO: handle this
   }

VERDICT: Log the error. Or at least acknowledge it existed.

📛📛 WARNING — THE EMPTY SUIT
tests/payments.test.ts:67 — "should handle edge cases"
   expect(true).toBe(true);
This test has never failed. This test CAN never fail.
This test is a participation trophy.

VERDICT: Write a real assertion or delete this line.

📛 MINOR — THE COSPLAYER
config/features.ts:12 — ENABLE_NEW_UI: false
This flag has been false since August 2024.
The "new" UI is the ONLY UI since January 2025.
This flag is not guarding anything. It's just vibing.

VERDICT: Remove the flag. Delete the old code path. Move on.
```

</details>

### What it catches

| Category | What it finds |
|----------|--------------| 
| **The Liar** | Functions that don't do what their name says |
| **The Empty Suit** | Tests that test nothing |
| **The Ghost** | Dead code, stale feature flags, ancient TODOs |
| **The Double Agent** | Security holes, silent error swallowing, hardcoded secrets |
| **The Cosplayer** | Misleading comments, lying variable names |
| **The Sleeper Agent** | Time bombs — race conditions, memory leaks, unbounded queries |

### Usage

```bash
/sus                        # full repo scan
/sus src/auth               # scan a directory
/sus api/routes.ts          # scan a single file
/sus --critical-only        # only the scary stuff
/sus --category=security    # focus on one category
```

---

## `/changelog` — Release Notes People Actually Read

Turns your git history into **changelogs humans enjoy reading**. Not a git log dump. Real release notes with personality.

### 5 tones, pick your audience

**`--tone=fun`** (default) — for product pages and Twitter
```
🚀 Faster Checkout
Remember how checkout was three steps? Now it's one.
Your conversion rate sends its regards.

🐛 Bug Fixes
- Login no longer logs you out on Tuesdays.
  Yes, specifically Tuesdays. We don't want to talk about it.
```

**`--tone=investor`** — for founder updates and board decks
```
Revenue Impact:
- New checkout flow: estimated +8-12% conversion rate
- Batch API endpoint enables enterprise pipeline

Bottom Line: Revenue-impacting features + infrastructure investment.
```

**`--tone=dramatic`** — for demo days and Slack hype
```
⚡ v2.4 — THE RECKONING

We rebuilt checkout from scratch. Three steps? In this economy?
Cart abandonment just lost its best friend.
```

Also: `--tone=professional` (enterprise/B2B) and `--tone=minimal` (just bullets).

### Formats

Output as `--format=markdown` (default), `slack`, `tweet`, or `html`.

### Usage

```bash
/changelog                                  # last 2 weeks, fun tone
/changelog --since=v1.0.0                   # since a tag
/changelog --since=v2.3.0 --tone=investor   # investor-ready
/changelog --format=tweet --tone=dramatic   # tweet-ready
```

---

## Install

**Global (all projects):**
```bash
# One-liner
git clone https://github.com/Hadar01/TheSUSS.git /tmp/thesus && \
  mkdir -p ~/.claude/skills && \
  cp -r /tmp/thesus/.claude/skills/sus ~/.claude/skills/ && \
  cp -r /tmp/thesus/.claude/skills/changelog ~/.claude/skills/ && \
  rm -rf /tmp/thesus
```

**Single project only:**
```bash
# From your project root
git clone https://github.com/Hadar01/TheSUSS.git /tmp/thesus && \
  mkdir -p .claude/skills && \
  cp -r /tmp/thesus/.claude/skills/sus .claude/skills/ && \
  cp -r /tmp/thesus/.claude/skills/changelog .claude/skills/ && \
  rm -rf /tmp/thesus
```

**Manual:** Each skill is one file. Copy `SKILL.md` into `~/.claude/skills/<name>/SKILL.md`. Done.

No dependencies. No config. No build step.

---

## Why

**`/sus`** — Linters find syntax problems. `/sus` finds logic problems. A linter won't tell you that `formatData()` secretly deletes database rows, or that your test suite is 90% `expect(true).toBe(true)`.

**`/changelog`** — Every product needs release notes. Nobody writes them because it's boring. Make them fun to write and people actually read them.

---

## Contributing

PRs welcome:
- New `/sus` categories
- New `/changelog` tones
- Real-world screenshots of hilarious findings

## License

MIT
