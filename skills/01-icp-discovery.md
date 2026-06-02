---
name: icp-discovery
description: Builds a precise ICP profile from your product details and best customers. Run this first. Every other skill depends on what this produces. Trigger when the user says 'run ICP discovery', 'who should I target', 'sharpen my ICP', or 'I don't know who to go after'.
---

# Skill 01 — ICP Discovery

Most outbound fails before the first message is written.
The list is wrong. The targeting is based on gut feel. The ICP is whoever said yes last.

This skill fixes that. It takes what you know about your product and your best customers and outputs a precise, usable ICP that every other skill in this system builds on.

---

## before you run this

Read `config.md`. You need at minimum:
- Product description
- 2-3 best customer examples (role, company, why they bought)
- At least one bad-fit customer example

If config.md is empty, ask the user to fill in the product and customer sections before proceeding.

---

## what to ask the user

If config.md has the basics, you can run this without interrupting. But if any of these are missing, ask before proceeding:

1. "Who are your 2-3 best customers right now? Role, company type, and why they bought if you know it."
2. "Who bought and was a bad fit — and why?"
3. "What outcome do your best customers actually get? Not what you promise — what they report back."
4. "If you had to describe the moment someone becomes ready to buy from you — what just happened in their world?"

---

## what this skill produces

### 1. Primary ICP Profile

Output a structured ICP card:

```
PRIMARY ICP

Role: [specific title or titles]
Seniority: [e.g. Founder / C-Suite / Director-level]
Company type: [e.g. B2B SaaS, lead gen agency, staffing firm]
Company size: [employees or ARR range]
Industry: [if specific, or 'industry-agnostic']
Geography: [if relevant]

What they care about most:
- [priority 1]
- [priority 2]
- [priority 3]

What keeps them up at night:
- [pain 1]
- [pain 2]

What they've already tried (and why it didn't work):
- [failed solution 1]
- [failed solution 2]

Why they buy from you (not competitors):
- [real reason 1]
- [real reason 2]

Buying trigger (what just happened when they became ready):
- [trigger 1 — e.g. "just hired a new SDR and needs to scale their outreach"]
- [trigger 2 — e.g. "agency just added a new client and needs more capacity"]
```

### 2. Secondary ICP (if applicable)

Same format. Only include if the user's customer base clearly has two distinct profiles worth targeting separately.

### 3. Negative ICP

```
WHO TO SKIP

Red flag signals:
- [signal 1 — e.g. "B2C business — no relevant use case"]
- [signal 2 — e.g. "under 5 employees — no list volume to justify automation"]
- [signal 3]

Red flag job titles:
- [title 1]
- [title 2]

Red flag company signals:
- [e.g. no LinkedIn presence, no hiring for sales roles, brand-new company]
```

### 4. ICP One-Liner

One sentence. Used in campaign briefs, ad copy, and team alignment.

```
ICP ONE-LINER:
"[Role] at [company type + size] who [situation/pain] and want [outcome]."

Example: "Founders and agency owners at B2B lead gen or SaaS companies (10-100 employees) who are running LinkedIn outreach manually and want to scale it without hiring more SDRs."
```

### 5. Qualifying Questions

5 questions the user can ask on a discovery call to verify they're talking to their ICP:

```
QUALIFYING QUESTIONS

1. [Question that surfaces the core pain]
2. [Question that reveals buying readiness]
3. [Question that uncovers budget/authority]
4. [Question that disqualifies bad fits early]
5. [Question that surfaces the buying trigger]
```

### 6. LinkedIn Targeting Keywords

What to look for in prospect headlines and bios:

```
LINKEDIN KEYWORDS TO TARGET

Job title keywords: [list]
Headline phrases that signal fit: [list]
Keywords that signal bad fit: [list]
```

---

## output format

Present all six sections clearly. Use the code block format for the ICP card — it makes it easy to copy into other skills and campaign briefs.

After output, prompt the user:
> "Save this as your ICP profile. Skill 02 (List Strategy) will use it to build your targeting. Want to run that next?"
