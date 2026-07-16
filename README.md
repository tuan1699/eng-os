# English OS (`eng-os`)

> Learn English by using it, not by studying it.

A personal English-learning system for a software engineer. Instead of memorizing grammar,
it turns my **daily conversations with Claude Code** into personalized lessons — synced across
all my machines via this GitHub repo.

**Long-term goal (2 years):** work comfortably in an international team — meetings, PR
descriptions, design docs, technical interviews — thinking in English, not translating from
Vietnamese.

---

## How it works — 3 layers

| Layer | Where | Synced? | Purpose |
|-------|-------|---------|---------|
| **1. Behavior** | `~/.claude/CLAUDE.md` | per machine (from `CLAUDE.snippet.md`) | Claude speaks English & corrects me in **every** repo/session |
| **2. Skill** | `~/.claude/skills/eng-os` → symlink to `skill/` | via this repo | `eng report` / `eng weekly` commands |
| **3. Data** | `~/.claude/eng-os/` (this repo) | via GitHub | journal, mistakes, reports, vocabulary |

Everything lives under `~/.claude/` so any session — in any work repo — can reach it by
**absolute path**. That's the key: I chat across many different repos, so the journal can't be
relative to whatever repo I happen to be in.

---

## Setup on a new machine

**Prerequisites:** `git`, a GitHub account with access to this repo (SSH key or `gh auth login`),
and Claude Code installed.

```bash
# 1. Clone the data repo to the fixed absolute path
#    SSH:                git clone git@github.com:tuan1699/eng-os.git ~/.claude/eng-os
#    gh / HTTPS:         gh repo clone tuan1699/eng-os ~/.claude/eng-os
git clone git@github.com:tuan1699/eng-os.git ~/.claude/eng-os

# 2. Register the skill (symlink the skill folder into Claude's skills dir)
mkdir -p ~/.claude/skills
ln -s ~/.claude/eng-os/skill ~/.claude/skills/eng-os

# 3. Install the behavior layer (global CLAUDE.md)
#    If you already have a ~/.claude/CLAUDE.md, APPEND instead of overwrite:
cp ~/.claude/eng-os/CLAUDE.snippet.md ~/.claude/CLAUDE.md
#    already have one? ->  cat ~/.claude/eng-os/CLAUDE.snippet.md >> ~/.claude/CLAUDE.md
```

Verify:

```bash
ls -l ~/.claude/skills/eng-os        # should show the symlink -> ../eng-os/skill
test -f ~/.claude/CLAUDE.md && echo "behavior layer installed"
git -C ~/.claude/eng-os remote -v    # should point to github.com/tuan1699/eng-os
```

> If your OS/setup doesn't follow symlinks in the skills dir, copy instead:
> `cp -r ~/.claude/eng-os/skill ~/.claude/skills/eng-os` (then remember to re-copy after
> `git pull` changes the skill).

---

## Daily workflow

The system separates the **habit** (needs willpower — kept tiny) from the **machinery**
(Claude does it automatically).

### ☀️ Morning — the keystone habit (0 minutes extra)

> **Every message I send Claude while working, I type in English.**

I already talk to Claude all day to do my job — so English costs no extra time. This is the one
habit that must never break. *"After I open Claude Code, my first message is in English."*

### 🌙 Evening — the ritual (~15 min, right before I close the laptop)

1. Type **`eng report`** → Claude generates today's Daily Report and pushes it here. *(0 min — Claude)*
2. Read the report: grammar mistakes, repeated mistakes, better expressions. *(~5 min)*
3. Learn **one** micro grammar point that today's mistakes point to — I don't choose it,
   my mistakes do. *(~7 min)*
4. Write **2–3 lines** in the journal. *(~3 min)*

### 🛟 Bad day — "never miss twice"

On a brutal day the **only** required thing is: *I spoke English with Claude today.* Report and
journal become optional. The streak survives on the keystone habit, not on the 15-min ritual.
Skipping one day is fine; skipping two in a row is the alarm.

### 📅 Sunday — weekly review (~15 min)

Type **`eng weekly`** → Claude reads the week's journals and writes
`reports/weekly/YYYY-Www.md`: most repeated mistakes, grammar progress, vocab growth, fluency
trend, and **one focus** for next week.

---

## Commands

| Say to Claude | What happens |
|---------------|--------------|
| `eng report` | Generate today's daily report → `journal/…` + update `mistakes/…` + `STREAK.md` → commit & push |
| `eng weekly` | Generate this week's review → `reports/weekly/…` → commit & push |

(Any session, any repo — the skill uses absolute paths.)

---

## Repo structure

```
eng-os/
  README.md              this file
  CLAUDE.snippet.md      behavior layer (copy to ~/.claude/CLAUDE.md)
  STREAK.md              never-break-the-chain log
  skill/SKILL.md         the eng-os engine (report / weekly)
  grammar/               one file per grammar topic (rule + examples + practice)
  playbooks/             situational scripts (standup, code review, PR, interview…)
  journal/YYYY/MM/        daily reports
  mistakes/              mistake logs per category; repeated ones bubble up
  vocabulary/            shopify / backend / ai / daily-life word banks
  reports/weekly/        weekly reviews
  prompts/               reusable prompts (review, interview…)
```

---

## Sync & conflicts

The skill runs `git pull --rebase --autostash` before writing and `git push` after. Journal
files are **per-day**, so two machines almost never touch the same file. If a push is rejected,
just `git -C ~/.claude/eng-os pull --rebase` then `git -C ~/.claude/eng-os push`.

---

## Core principles

1. English is a tool — I use it to solve problems, I don't "study" it.
2. Learn by doing — every real conversation is a lesson.
3. Claude is my teammate — pair programmer, reviewer, mentor, interviewer.
4. Focus on **repeated** mistakes, not every mistake.
5. **Consistency beats intensity** — 10 minutes every day > 2 hours every weekend.
