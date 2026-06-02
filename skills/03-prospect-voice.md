---
name: prospect-voice
description: Analyzes a prospect's LinkedIn profile or company URL and extracts their pain language, content angles, and personalized first lines for outreach. Run before writing outreach for priority prospects. Trigger when the user says 'research this prospect', 'analyze this profile', 'help me personalize for', or pastes a LinkedIn URL.
---

# Skill 03 — Prospect Voice

The biggest mistake in outbound: writing copy in your language about their problem.

They don't feel seen. They feel sold to.

This skill flips it. It takes a prospect's LinkedIn profile or company URL and extracts the actual language they use — the words, the framing, the things they're actively worried about right now. Your outreach becomes a mirror, not a pitch.

---

## before you run this

Read `config.md` for product context and tone.

Have at least one of:
- Prospect's LinkedIn profile URL
- Prospect's LinkedIn profile pasted as text
- Prospect's company URL

The more you give, the sharper the output. LinkedIn profile + company URL + a recent post they wrote = best results.

---

## what to ask the user

Ask only if not provided:
1. "Paste the LinkedIn URL or profile text for the prospect."
2. "Any additional context — recent post they wrote, comment they made, company announcement?"
3. "What's your primary goal with this prospect — discovery call, demo, referral?"

---

## how to analyze the profile

When the user provides a LinkedIn URL or profile text, analyze for:

**From their About section:**
- How do they describe their own role and mission?
- What outcomes do they talk about delivering?
- What pain do they reference (directly or indirectly)?
- Specific language patterns — formal/casual, jargon-heavy/plain, results-focused/process-focused?

**From their Posts/Activity (if available):**
- What topics do they post about?
- What frustrations surface in their content?
- What wins do they celebrate (reveals what they care about)?
- Engagement patterns — what kind of content gets them to comment?

**From their Experience:**
- How long have they been in this role? (New = building, longer = optimizing)
- What did they do before? (Shapes their frame of reference)
- Have they been at high-growth companies? (Sets expectations)

**From their Company (if URL provided):**
- What's the company's value prop and who do they serve?
- What stage are they at? (Early = scrappy, later = scaling)
- Recent news, hires, or announcements?

---

## what this skill produces

### 1. Prospect Brief

```
PROSPECT BRIEF

Name: [name]
Role: [title] at [company]
LinkedIn: [URL]

In their own words, they care about:
- "[direct quote or paraphrase from their profile/posts]"
- "[quote or paraphrase]"

Current focus / what they're working on:
- [based on recent posts, job responsibilities, company stage]

Pain signals:
- [pain 1 — what problem they're likely sitting with]
- [pain 2]

Their communication style:
- [formal / casual / technical / practitioner / storytelling]
- [post frequency: active / occasional / inactive]

Buying trigger present?
- [Yes — what it is / No / Possible — what to watch for]
```

### 2. Their Pain in Their Language

The most important output. Not what you think their pain is — the actual phrases they'd use to describe it.

```
THEIR PAIN IN THEIR LANGUAGE

They'd describe the problem as:
"[phrase 1]"
"[phrase 2]"
"[phrase 3]"

They'd describe the outcome they want as:
"[phrase 1]"
"[phrase 2]"

Words they use: [list]
Words they avoid: [list]
```

### 3. First Line Options

Three personalized openers for outreach. Each based on something real from their profile or activity.

```
FIRST LINE OPTIONS

Option A — Observation (based on their content or activity):
"[first line]"
Why it works: [one sentence]

Option B — Provocation (challenges an assumption they hold):
"[first line]"
Why it works: [one sentence]

Option C — Shared context (mutual connection, topic, or experience):
"[first line]"
Why it works: [one sentence]
```

Rules for first lines:
- Under 20 words
- Never start with "I" or the company name
- No complimenting their work generically ("Loved your post on X")
- Must be something only someone who actually read their profile would write

### 4. Content Angles

What kind of content would resonate with this person — useful for both outreach and content strategy:

```
CONTENT ANGLES FOR THIS PROSPECT TYPE

Angle 1: [topic + why it resonates with this person]
Angle 2: [topic + why it resonates]
Angle 3: [topic + why it resonates]

Content format they respond to most:
- [e.g. tactical how-tos / data-backed takes / founder stories / tool breakdowns]
```

### 5. Personalization Note for Outreach

A one-paragraph briefing for whoever is writing the sequence:

```
PERSONALIZATION NOTE

Use for: [prospect name] at [company]

Lead with: [first line option A or B — recommended]
Reference: [the specific thing that makes the outreach feel personal]
Frame the pain as: "[their language]"
CTA: [call / case study / resource — recommended based on their profile]
Tone: [match their communication style — formal/casual/direct]
Skip: [anything that would feel off or generic for this person]
```

---

## output format

Present all five sections. Keep Prospect Brief and Pain Language concise — they're reference material. First Lines and Personalization Note are the working outputs.

After output, prompt:
> "Personalization ready. Run Skill 05 (Outreach Copy) and drop this prospect's brief in — the copy will be built around their language."
