---
name: list-strategy
description: Turns your ICP profile into a precise list-building playbook. Outputs Apollo filters, Sales Navigator strings, LinkedIn Boolean searches, and buying signals to track. Run after ICP Discovery. Trigger when the user says 'build my list', 'find my ICP', 'where do I find these people', or 'help me source prospects'.
---

# Skill 02 — List Strategy

Having an ICP is not the same as having a list.

Most people build lists by title and company size and call it done. That's why their outreach lands flat — they're reaching the right role at the wrong time. This skill adds the timing layer. It tells you where to find your ICP AND what signals mean they're ready to buy right now.

---

## before you run this

Read `config.md` and the output from `01-icp-discovery.md`.

You need:
- Primary ICP profile (role, company type, size, geography)
- Negative ICP signals
- Buying trigger (what just happened when they became ready)

If ICP Discovery hasn't been run yet, run that first.

---

## what to ask the user

If ICP is clear, run without interruption. Ask only if missing:

1. "What tools do you have for list building? (Apollo, Sales Navigator, LinkedIn free, Prospeo, Hunter, other)"
2. "Do you want email addresses, LinkedIn profiles, or both?"
3. "Any industries or company types to exclude?"
4. "Approximate list size you're targeting per month?"

---

## what this skill produces

### 1. Apollo.io Search Filters

Output a ready-to-use filter configuration:

```
APOLLO FILTERS

Job Titles (include):
- [title 1]
- [title 2]
- [title 3]

Job Titles (exclude):
- [title — e.g. intern, junior, assistant]

Seniority:
- [e.g. Owner, Founder, C-Suite, VP, Director]

Company Headcount:
- Min: [X]
- Max: [X]

Industry:
- [industry 1]
- [industry 2]

Geography:
- [country/region]

Keywords (in company description or person bio):
- [keyword 1]
- [keyword 2]

Technologies used (if relevant):
- [e.g. HubSpot, Salesforce, LinkedIn Sales Navigator]

Exclude:
- [company types to skip]
- [keywords that signal bad fit]

Expected list quality: [High / Medium — and why]
Estimated monthly volume at these filters: [range]
```

### 2. LinkedIn Sales Navigator Search

```
SALES NAVIGATOR FILTERS

Current Job Title: [titles]
Geography: [locations]
Company Headcount: [range]
Industry: [industries]
Seniority Level: [levels]
Years in Current Position: [if relevant — e.g. 0-1 year signals new decision maker]
Recent Activity: [e.g. posted in last 30 days — signals active on LinkedIn]

Spotlight filters to use:
- [ ] Changed jobs in past 90 days
- [ ] Mentioned in news
- [ ] Following your company
- [ ] Viewed your profile

Keyword search string:
"[role keyword 1]" OR "[role keyword 2]" AND "[pain/industry keyword]"
```

### 3. LinkedIn Boolean Search (Free)

For users without Sales Navigator:

```
LINKEDIN BOOLEAN STRING

(Founder OR "Agency Owner" OR CEO) AND ("lead generation" OR "LinkedIn outreach" OR "B2B sales") -"looking for" -"open to work"

Explanation:
- [why each term was chosen]
- [what the exclusions remove]
```

### 4. Buying Signals to Track

These are the events that mean your ICP just became ready. Watch for these before outreach — they dramatically improve reply rates.

```
BUYING SIGNALS

High-intent signals (reach out within 48 hours):
→ [signal 1 — e.g. "Posted about struggling to scale outbound on LinkedIn"]
→ [signal 2 — e.g. "Just posted a job for an SDR or BDR"]
→ [signal 3 — e.g. "Company just raised funding (indicates growth mode)"]
→ [signal 4 — e.g. "Just changed jobs into a new role (building their stack)"]

Medium-intent signals (worth including in outreach):
→ [signal 5 — e.g. "Engaging with competitor content"]
→ [signal 6 — e.g. "Recently hired for marketing or growth roles"]

Where to find these signals:
- LinkedIn activity feed
- Apollo intent data (if on paid plan)
- Job postings on LinkedIn (filter by role + recency)
- Google Alerts for target company names
- [other tool if relevant]
```

### 5. Enrichment Checklist

Before a prospect goes into your outreach sequence, verify:

```
PRE-OUTREACH VERIFICATION

Required:
- [ ] LinkedIn profile is active (posted or engaged in last 60 days)
- [ ] Role matches ICP (not just title — read their about section)
- [ ] Company size falls in target range
- [ ] Not a current customer or past lost deal
- [ ] Email is verified (if doing email outreach)

Nice to have:
- [ ] One piece of personal intel (recent post, comment, article, shared connection)
- [ ] Buying signal identified (from the list above)
- [ ] Company tech stack confirmed (if relevant to your pitch)

Skip if:
- [ ] Profile hasn't been active in 6+ months
- [ ] Company fits negative ICP
- [ ] Title matches but seniority doesn't (e.g. "Founder" of a one-person shop)
```

### 6. Monthly List-Building Workflow

```
MONTHLY RHYTHM

Week 1:
- Pull fresh list from Apollo using saved filters
- Verify against enrichment checklist
- Flag prospects with active buying signals for priority outreach

Week 2-4:
- Import verified list to [SalesRobot / your outreach tool]
- Run Skill 03 (Prospect Voice) on 10-20 priority prospects for personalization
- Run Skill 05 (Outreach Copy) to generate sequences

Monthly hygiene:
- Remove bounced emails
- Archive non-responders after full sequence
- Pull new batch to replace
```

---

## output format

Present all six sections. After output, prompt:
> "Your list-building playbook is ready. Run Skill 03 (Prospect Voice) on your first priority prospects to get personalized first lines before outreach."
