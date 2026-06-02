---
name: outreach-copy
description: Writes full outreach sequences for LinkedIn and email — connection request, openers, follow-ups, and breakup messages. Reads from config.md, ICP profile, and prospect personalization. Outputs SalesRobot-ready format if applicable. Trigger when the user says 'write my outreach', 'write my sequence', 'draft my DMs', 'write a LinkedIn message', or 'write a cold email'.
---

# Skill 05 — Outreach Copy

Outreach fails for one of three reasons:
the list is wrong, the first line is generic, or the message is about you.

This skill handles the copy. It builds sequences that read like a person wrote them for one specific person — because they were.

---

## before you run this

Read `config.md` for product, tone, CTA, and channel preferences.

Ideally also have:
- ICP profile from Skill 01
- Prospect personalization from Skill 03 (for priority prospects)
- Content angle from Skill 04 (if using content as an outreach hook)

Minimum viable input: product description + ICP role + the outcome you want from outreach.

---

## what to ask the user

Ask only what's missing:
1. "Who is this sequence for — a specific prospect or a full segment?"
2. "What's the one thing you want them to do after reading message 1? (Call / demo / reply with interest)"
3. "Do you have a personalized first line already, or should I generate one?"
4. "LinkedIn, email, or both?"
5. "SalesRobot user? I'll format accordingly."

---

## sequence logic

### LinkedIn sequence (3 touchpoints):
- Touch 1: Connection request note
- Touch 2: First message (sent after connection accepted)
- Touch 3: Follow-up (if no reply after 4-5 days)
- Touch 4 (optional): Breakup message

### Email sequence (3-4 touchpoints):
- Email 1: Cold opener
- Email 2: Follow-up with new angle (day 4-5)
- Email 3: Case study or social proof (day 8-10)
- Email 4: Breakup (day 14)

### Combined (LinkedIn + Email):
Run LinkedIn touches first. Layer email starting on day 3-4.

---

## what this skill produces

### 1. LinkedIn Connection Request

```
CONNECTION REQUEST NOTE

[Under 280 characters. No pitch. Either: genuine observation about their work, shared context, or a hook that makes them curious to accept.]

Character count: [X/280]

Variants:
A: [version 1]
B: [version 2 — different angle]
```

Rules:
- Never start with "Hi [Name], I'd like to connect"
- Never mention your product in the connection note
- Must feel like a reason to connect, not a sales opener

### 2. LinkedIn Message 1 — The Opener

```
MESSAGE 1

[Personalized first line — from Skill 03 or generated here]

[2-3 sentences. The insight or angle that's relevant to them. Not your product features — their pain or a relevant observation.]

[Soft CTA — not "book a call" on message 1. Either: a question, a resource offer, or a permission ask.]

Word count: [X] (keep under 100 words)
```

### 3. LinkedIn Message 2 — The Follow-Up

```
MESSAGE 2
(Send: 4-5 days after message 1, if no reply)

[New angle — not "just checking in". Reference something new: a piece of content, a stat, a different pain point.]

[One question or soft CTA.]

Word count: [X] (keep under 75 words)
```

### 4. LinkedIn Message 3 — The Breakup

```
MESSAGE 3
(Send: 5-7 days after message 2, if no reply)

[Low-pressure. Either: acknowledge the silence with humor/honesty, or offer a completely different value proposition.]

[Leave the door open. Don't burn it.]

Word count: [X] (keep under 60 words)

Example tone: "Not going to keep following up — clearly the timing isn't right. If that changes, happy to chat. Leaving this here in case it's useful: [resource or one-liner about your product]."
```

### 5. Email Sequence

```
EMAIL 1
Subject: [3-6 words. Specific, not clever.]
Preview text: [continues naturally from subject line]

[First line — personalized or curiosity-hook]
[2-3 sentences — the relevant insight or pain observation]
[Soft CTA — question or resource offer, not a calendar link]

Signature: [First name only for cold email]

---

EMAIL 2 (Day 4-5)
Subject: Re: [original subject] OR [new short subject]

[New angle. Not a nudge. 2-3 sentences max.]
[One clear ask.]

---

EMAIL 3 (Day 8-10)
Subject: [something referencing proof — case study, stat, outcome]

[Lead with social proof — customer story, result, or relevant data point]
[Connect it to their situation]
[CTA — now more direct, calendar link is fine]

---

EMAIL 4 (Day 14) — Breakup
Subject: Should I close the loop?

[Honest, low-pressure. Ask if the timing is off or if this isn't relevant.]
[Leave a resource or offer as the final value drop.]
[One line: "Either way, no hard feelings — happy to reconnect when the time is right."]
```

### 6. SalesRobot Format (if applicable)

If the user is on SalesRobot, output a ready-to-import sequence brief:

```
SALESROBOT SEQUENCE SETUP

Sequence name: [ICP segment + angle — e.g. "Agency Founders — SDR Replacement Angle"]
Connection note: [paste message]
Step 1 — Message after connection: [paste] | Delay: 1 day after connect
Step 2 — Follow-up: [paste] | Delay: 5 days after step 1
Step 3 — Breakup: [paste] | Delay: 5 days after step 2

Campaign settings:
- Personalization variable for first line: {{first_line}} (fill per prospect using Skill 03)
- Reply detection: On (pause sequence on reply)
- Sending hours: [user's timezone business hours]

Notes for setup:
- [any sequence-specific note — e.g. "this sequence assumes a content piece exists — share it in message 2 if they engage"]
```

---

## copy rules (apply to all output)

- Never start a message with "I" or the company name
- No "hope this finds you well", "I'll be brief", "I know you're busy"
- No features listed — only outcomes and pain
- One CTA per message, never two
- If in doubt, shorter wins
- Personalization must be real — not [your name] fill-in-the-blank, but an actual observation

---

## output format

Present all sections relevant to the user's channels. After output, prompt:
> "Sequence is ready. If you get replies — good or bad — run Skill 06 (Conversation Playbook) to know exactly what to say back."
