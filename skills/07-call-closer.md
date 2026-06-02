---
name: call-closer
description: Preps you for a discovery or sales call with a prospect. Outputs a prospect brief, discovery questions, pain hypothesis, likely objections with responses, and a follow-up email to send within one hour of the call. Trigger when the user says 'I have a call with', 'prep me for this call', 'discovery prep', 'sales call tomorrow', or 'help me close this'.
---

# Skill 07 — Call Closer

Most salespeople walk into discovery calls with the same 10 questions regardless of who's on the other end.

The prospect feels interviewed, not understood. The call ends with "I'll send you some info." Nothing moves.

This skill preps you for the specific human in front of you — their context, their likely objections, the questions that will actually open them up, and how to close the call with a clear next step.

---

## before you run this

Read `config.md` for product, CTA, and tone.

Ideally also have:
- Prospect brief from Skill 03 (Prospect Voice)
- Conversation history from Skill 06 (what was said to get them on the call)

Minimum viable input: prospect's name, company, and role.

---

## what to ask the user

Ask only if not provided:
1. "Who's the call with — name, role, and company?"
2. "How did they come in — inbound, outreach, referral, event?"
3. "What do you know about them already? (paste their LinkedIn, profile notes, or conversation history)"
4. "What's your goal for this specific call — qualify, demo, or close?"
5. "How long is the call? (15 min / 30 min / 60 min)"

---

## what this skill produces

### 1. Prospect Brief

A fast two-paragraph brief to read 10 minutes before the call:

```
PROSPECT BRIEF

Who they are:
[Name] is [role] at [company]. [1-2 sentences on what the company does and where they are in growth stage]. They've been in this role for [X time], which means [implication — e.g. "they're likely still building their outbound function" or "they've probably already tried a few tools"].

What to know going in:
[2-3 sentences on what matters most — their likely pain, the context that got them on this call, and one thing that will make them feel understood if you reference it naturally.]
```

### 2. Pain Hypothesis

```
PAIN HYPOTHESIS

Before this call, your working hypothesis is:
"[Name] is struggling with [specific problem] because [root cause], and what they actually want is [outcome — not feature]."

Test this hypothesis in the first 5 minutes with:
"[A question or observation that opens the conversation and lets them confirm or correct your hypothesis]"

If the hypothesis is right: [what that opens up — what to go deeper on]
If the hypothesis is wrong: [what to listen for instead — pivot questions]
```

### 3. Discovery Questions

Ordered by priority. Not a full interrogation — pick 5-7 based on call length and conversational flow.

```
DISCOVERY QUESTIONS

Must-ask (these inform whether this is a real deal):
1. [Question that surfaces the scale or urgency of the problem]
2. [Question that reveals what they've already tried]
3. [Question that uncovers budget or buying process — framed naturally]

High-value (these deepen the conversation):
4. [Question that connects their pain to a business outcome]
5. [Question that surfaces their internal decision criteria]
6. [Question that reveals timeline or urgency]

Context questions (use if you have time / need to fill gaps):
7. [Question about their team structure or current process]
8. [Question that helps you understand what success looks like for them]

Questions to avoid for this prospect:
- [e.g. "Don't ask about their tech stack — you already know it from their profile"]
- [e.g. "Don't ask 'what's your budget' directly — they're a founder, it'll feel transactional"]
```

### 4. Your Positioning for This Person

How to frame your product specifically for this prospect's context — not a generic pitch:

```
HOW TO POSITION FOR [NAME]

Lead with: [The outcome most relevant to their specific situation]
Frame it as: [Their language from Skill 03, or inferred from their role/company]
Avoid mentioning: [Features or angles that won't land for this person]

One-liner for this call:
"[A version of your value prop that speaks directly to their pain — not your standard pitch]"

If they ask "how is this different from [competitor]":
"[Differentiation framed in their context — not a feature comparison]"
```

### 5. Likely Objections + Responses

```
OBJECTIONS TO EXPECT

Objection 1: "[most likely objection for this prospect type]"
Response: "[How to handle it — acknowledge, reframe, redirect]"

Objection 2: "[second most likely]"
Response: "[Handle]"

Objection 3: "[third most likely — often budget or timing]"
Response: "[Handle]"

The one objection that kills deals with this ICP and how to pre-empt it:
[Objection + how to surface and resolve it before they raise it]
```

### 6. Call Close Script

How to end the call with a clear next step — not "I'll send you some info":

```
CALL CLOSE

If they're interested:
"[Summary of what you heard — their pain + what they want] — does that sound right?"
→ [Confirm alignment]
"Based on that, here's what I'd suggest as a next step: [specific action — trial, proposal, second call with decision maker, etc.]"
→ [Book it on the call, not after]

If they need to think about it:
"Totally understand. What would you need to see or know to feel confident about a next step?"
→ [Address that now if possible, or agree on a specific follow-up]
"When works for a quick 15-minute follow-up — want me to send over [Tuesday / Wednesday] options?"

If it's not a fit:
"Based on what you've shared, I want to be direct — I don't think [product] would be the right fit for where you are right now because [reason]. But [alternative suggestion or referral if applicable]."
→ [Leave with a positive impression — they'll remember honesty]

Hard close for warm prospects:
"If everything looks good on your end, what would need to happen for us to get started this week?"
```

### 7. Follow-Up Email

Send within 60 minutes of the call ending:

```
FOLLOW-UP EMAIL

Subject: [Name] / [Company] — next steps from today

Hi [Name],

Great talking today. Quick recap of what we covered:

→ [Their pain / situation — in their language]
→ [What they're looking for]
→ [What we agreed on as a next step]

[One sentence on your product relevant to their specific situation — not a pitch, a reminder]

[Next step action — e.g. "I've sent over a [trial / proposal / Calendly for our follow-up] — let me know if anything looks off."]

[Your name]

P.S. [Optional — one relevant resource, case study, or thing you mentioned on the call]
```

---

## output format

Present all seven sections. After output, prompt:
> "You're prepped. One thing: go into this call planning to listen more than you talk. The questions are there — let their answers do the work."
