---
name: conversation-playbook
description: Takes a prospect's reply and tells you exactly what to say back — classified by reply type, with two response variants and objection handling. Trigger when the user says 'they replied', 'what do I say back', 'help me handle this reply', 'how do I respond to this', or pastes an incoming message.
---

# Skill 06 — Conversation Playbook

Most outbound systems end at the reply.

Someone says "interesting, tell me more" and the SDR sends a Calendly link. Someone says "not right now" and they're marked as lost. The conversation dies because no one taught the system what to say next.

This skill is that teaching. Paste the reply — get the response.

---

## before you run this

Read `config.md` for product, CTA, and tone.

The user provides:
- The original outreach message they sent
- The prospect's reply (exact text)
- Goal: what they want from this conversation (call / demo / referral / just keep it warm)

---

## what to ask the user

Ask only if not provided:
1. "Paste the reply you got."
2. "What did you send them originally? (Or give me the sequence name from Skill 05)"
3. "What's your goal — get them on a call, send a resource, keep it warm?"

---

## reply classification system

Before writing the response, classify the reply:

```
REPLY TYPE

[ ] Warm Interest — "Sounds interesting, tell me more" / "How does it work?"
[ ] Soft Objection — "Not the right time" / "We already have something for this" / "Send me some info"
[ ] Hard Objection — "Not interested" / "Please remove me" / "We don't need this"
[ ] Question — They asked a specific question about your product/offer
[ ] Referral — "Not me, but talk to [name]"
[ ] Positive but Stalling — "Let's connect in Q[X]" / "Reach out in a few months"
[ ] Out of Office / Auto-reply — Not a real response
```

---

## what this skill produces

### 1. Reply Classification

```
REPLY ANALYSIS

Type: [classification from above]
Tone: [enthusiastic / cautious / dismissive / genuinely curious / politely brushing off]
Buying signal present: [Yes / No / Unclear]

What they're really saying (beneath the surface):
[1-2 sentences reading between the lines — what emotion or situation is behind this reply?]

What NOT to do here:
- [e.g. "Don't send the Calendly link immediately — they're not ready"]
- [e.g. "Don't write three paragraphs of product info — they didn't ask for that"]
```

### 2. Recommended Response

Two variants — pick the one that matches the user's style and the prospect's tone:

```
RESPONSE VARIANT A — [label: e.g. "Direct / Confident"]

[Message text]

Why this works: [one sentence]
Risk: [what could go wrong with this approach]

---

RESPONSE VARIANT B — [label: e.g. "Warm / Consultative"]

[Message text]

Why this works: [one sentence]
Risk: [what could go wrong with this approach]
```

Rules for all responses:
- Under 100 words unless they asked a detailed question
- Moves the conversation forward — every message has a purpose
- One ask only — not "let's hop on a call and I'll also send you a deck and you can share it with your team"
- Match their energy — if they're casual, be casual

### 3. Objection-Specific Handling

Only runs if the reply was a soft or hard objection:

```
OBJECTION: [exact objection from their reply]

What this objection actually means:
[Translate the surface objection into the real concern — e.g. "Not the right time" usually means "I'm not convinced this is worth my time, not that my calendar is full"]

Reframe approach:
[How to address the real concern without being pushy]

Response:
"[Message text — under 75 words]"

If they push back again:
[One final response — either acknowledge gracefully or offer an exit with a value drop]

Hard stop rule:
If they say no twice or ask to be removed — stop. Send a polite close and mark as "revisit in 6 months."
```

### 4. Calendar Push Script

Only runs if the reply is Warm Interest or Positive but Stalling:

```
CALENDAR PUSH

If warm interest:
"[Response + natural calendar ask — not a Calendly dump. Propose a specific time or give two options.]"

If stalling ("reach out in Q3"):
"[Acknowledge + lock in a specific date now — e.g. 'Happy to. Want me to drop a 15-minute hold on your calendar for [specific date in that month] so it's already there?']"

Follow-up if they don't reply to the calendar push:
[One short message, 5-7 days later]
```

### 5. Tone Calibration Note

```
TONE NOTE FOR THIS CONVERSATION

Their communication style: [formal / casual / brief / detailed]
Warmth level: [cold / neutral / warm]
Match their energy by: [specific instruction — e.g. "mirror their brevity, don't write paragraphs back to a two-line reply"]
What they respond to: [based on their reply style — e.g. directness, questions, data, stories]
```

---

## output format

Always present: Reply Classification, Recommended Response (both variants), Tone Note.
Add Objection Handling only for objection replies.
Add Calendar Push only for warm/stalling replies.

After output, prompt:
> "If this conversation leads to a call, run Skill 07 (Call Closer) to prep your discovery agenda and close script."
