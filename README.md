# Outbound GTM System
### Built with Claude Code + Opus 4.8

A complete outbound function — from ICP to booked call — running inside Claude Code.

7 skill files. One config. Your entire GTM motion, no team required.

---

## What this replaces

| Skill | The human role it covers | What it costs to hire that |
|---|---|---|
| 01 — ICP Discovery | Research analyst / ICP strategist | $3,000–5,000/mo |
| 02 — List Strategy | Data / sales ops | $2,000–4,000/mo |
| 03 — Prospect Voice | Researcher + first-line writer | $2,000–3,000/mo |
| 04 — Content Engine | Content writer | $3,000–5,000/mo |
| 05 — Outreach Copy | Copywriter | $3,000–5,000/mo |
| 06 — Conversation Playbook | Senior SDR | $5,000–8,000/mo |
| 07 — Call Closer | Sales trainer / manager | $3,000–5,000/mo |
| **Total** | | **$21,000–35,000/mo** |

Your API bill: a rounding error.

---

## How it works

Each skill is a `.md` file that lives in your Claude Code workspace. When you call a skill, Claude Code reads it and executes the task — using your `config.md` as the memory layer that makes everything specific to your product and ICP.

**The skills talk to each other.**

Skill 01 outputs an ICP profile → Skill 02 uses it to build your list → Skill 03 researches priority prospects → Skill 05 uses all of that to write the sequence → Skill 06 handles what comes back → Skill 07 preps you for the call.

One system. Every step connected.

---

## Setup (5 minutes)

### Step 1 — Clone the repo

```bash
git clone https://github.com/[your-handle]/outbound-gtm-system
cd outbound-gtm-system
```

### Step 2 — Open in Claude Code

```bash
claude
```

### Step 3 — Fill in your config

Open `config.md` and fill in your product details, ICP hypothesis, and best customer examples.

This is the only file that's personal to you. Everything else is the system.

### Step 4 — Run your first skill

Tell Claude Code:
> "Run ICP discovery"

It will read `01-icp-discovery.md` and `config.md` and output your full ICP profile.

From there, follow the prompts at the end of each skill — they tell you exactly what to run next.

---

## The full workflow

```
config.md (fill this in once)
    ↓
01-icp-discovery.md    → Who to target
    ↓
02-list-strategy.md    → Where to find them + buying signals
    ↓
03-prospect-voice.md   → How they talk about their pain (run per prospect)
    ↓
04-content-engine.md   → Content that does double duty as outreach fuel
    ↓
05-outreach-copy.md    → Full sequences — LinkedIn + email, SalesRobot-ready
    ↓
06-conversation-playbook.md  → What to say when they reply
    ↓
07-call-closer.md      → Discovery prep + close script + follow-up email
```

---

## How to use the skills

**Run a skill by telling Claude Code what you need:**

```
"Run ICP discovery"
"Build my list"
"Research this prospect: [LinkedIn URL]"
"Create content from this: [paste or URL]"
"Write my outreach sequence"
"They replied — what do I say? [paste reply]"
"I have a call tomorrow with [Name] at [Company], prep me"
```

Claude Code reads the relevant skill file and executes the task using your config as context.

---

## File structure

```
outbound-gtm-system/
├── README.md                        ← you're here
├── config.md                        ← fill this in first
└── skills/
    ├── 01-icp-discovery.md
    ├── 02-list-strategy.md
    ├── 03-prospect-voice.md
    ├── 04-content-engine.md
    ├── 05-outreach-copy.md
    ├── 06-conversation-playbook.md
    └── 07-call-closer.md
```

---

## Requirements

- Claude Code (install: `npm install -g @anthropic-ai/claude-code`)
- Anthropic API key (set as `ANTHROPIC_API_KEY`)
- Opus 4.8 (set as your default model — this system is built around its reasoning depth)

Optional but useful:
- Apollo.io account (for Skill 02 list-building filters)
- LinkedIn Sales Navigator (for Skill 02)
- SalesRobot account (for Skill 05 sequence setup)

---

## Customization

Everything in `config.md` is yours to edit.

The skill files work as-is for most B2B outbound use cases. If you want to adapt them:
- Edit the output format sections to match your internal templates
- Add your own ICP signals to Skill 02
- Add objection-specific responses to Skill 06 based on what you actually hear

If you build something better, open a PR.

---

## Built by

[The LinkedIn DM Scientist](https://linkedin.com/in/anushkagupta) — data-driven outbound content for agency founders and GTM operators.

Tool it plugs into: [SalesRobot](https://salesrobot.co) — LinkedIn outreach automation.

---

*This system was built with Claude Code + Opus 4.8. That's not marketing — it's how the skill files were written, tested, and structured. Use the same setup to run them.*
