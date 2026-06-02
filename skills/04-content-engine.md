---
name: content-engine
description: Takes one piece of content — a blog post, podcast clip, idea, or case study — and turns it into a full outbound content stack: LinkedIn post, email hook, outreach angles, follow-up variants, and carousel outline. Trigger when the user says 'repurpose this', 'create content from this', 'turn this into a post', 'what can I make from this', or pastes a URL, transcript, or idea.
---

# Skill 04 — Content Engine

Most content gets made once and used once.

One blog post, one LinkedIn post, done. Meanwhile the insight inside it could have been an outreach angle, a follow-up hook, an email subject line, and three carousel slides.

This skill extracts everything. You give it one piece of content — or even a rough idea — and it outputs the full stack for outbound use.

---

## before you run this

Read `config.md` for tone, ICP, and channel preferences.

The input can be any of:
- A URL (blog post, podcast episode, case study, landing page)
- Pasted text (transcript, notes, rough draft)
- A rough idea or talking point ("I want to talk about why most LinkedIn DMs fail")
- A data point or stat ("our users who personalize the first line get 3x more replies")

The more specific the input, the sharper the output.

---

## what to ask the user

Ask only if not provided:
1. "What's the content — paste it, share the URL, or describe the idea."
2. "Who is the intended reader — your ICP, past prospects, or broader audience?"
3. "Is this for your personal LinkedIn, your company page, or direct outreach?"

---

## how to process the input

Before generating output, extract:

**Core insight:** What is the single most useful thing this content says?
**Contrarian angle:** What does this content imply that most people don't say out loud?
**Proof point:** Is there a stat, case, or specific outcome in here that anchors credibility?
**Pain it addresses:** Which ICP pain does this content speak to?
**CTA opportunity:** What would a reader naturally want to do after engaging with this?

---

## what this skill produces

### 1. LinkedIn Post

A full post in the user's brand voice (read `config.md` for tone).

```
LINKEDIN POST

[Hook — one line that earns the next line. No question hooks. No vanity numbers.]

[Body — 3-5 short paragraphs or arrow list. The actual value. Skimmable.]

[Close — one line + CTA or question. Not both.]
```

Format rules:
- Short paragraphs (1-2 sentences)
- Arrow lists (→) for structured breakdowns
- No hashtags
- No em dashes
- Lowercase in casual moments
- 150-250 words unless the content demands more

### 2. Email Hook

Subject line + opening line for a cold email built around this content's insight:

```
EMAIL HOOK

Subject lines (3 options):
A: [direct — states the insight or outcome]
B: [curiosity — implies the insight without stating it]
C: [pain-first — leads with the problem this content solves]

Opening line (2 options):
A: [leads with the insight]
B: [leads with their pain, pivots to the insight]
```

### 3. Outreach Angles

Three ways to use this content's insight as an outreach trigger — not a content share, but a reason to reach out:

```
OUTREACH ANGLES

Angle 1 — The Provocative Take:
[Use the contrarian implication of this content as an opener]
"[First line example built on this angle]"
How to use: [brief note on when and who this works for]

Angle 2 — The Data Hook:
[Lead with the specific stat or proof point from this content]
"[First line example]"
How to use: [brief note]

Angle 3 — The Shared Struggle:
[Use the pain this content addresses as common ground]
"[First line example]"
How to use: [brief note]
```

### 4. Follow-Up Variants

Two follow-up messages for prospects who didn't reply to initial outreach, built around this content:

```
FOLLOW-UP VARIANTS

Follow-up 1 (LinkedIn DM — send if no reply after 3-5 days):
"[Message — under 50 words. New angle, not a nudge. Reference the content or insight without sounding like a content promotion.]"

Follow-up 2 (Email — send if no reply after 7 days):
Subject: [short — 3-5 words, different from original]
"[Message — one paragraph. Reframe the pain. Soft CTA.]"
```

### 5. Carousel / Infographic Outline

For turning this content into a visual LinkedIn post:

```
CAROUSEL OUTLINE

Slide 1 — Hook:
[Bold claim or provocative statement. The reason to swipe.]

Slide 2 — The Problem:
[What most people do wrong / what the status quo looks like]

Slide 3 — The Insight:
[Core lesson from the content]

Slide 4 — [Supporting point or step]:
[Breakdown, stat, or example]

Slide 5 — [Supporting point or step]:
[Continuation]

Slide 6 — The Takeaway:
[One sentence. What they should do or think differently about now.]

Slide 7 — CTA:
[What to do next — comment, DM, link]

Visual notes:
- Tone: [minimal / bold / data-heavy]
- Key visual for slide 3: [suggestion]
```

---

## output format

Present all five sections. If the input was a rough idea (not finished content), note what would make the LinkedIn post stronger — a specific data point, a personal story, a named example.

After output, prompt:
> "Content stack ready. The outreach angles from section 3 can go directly into Skill 05 (Outreach Copy). Want to do that now?"
