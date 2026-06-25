---
name: office-hours
preamble-tier: 3
version: 2.0.0
description: YC Office Hours — two modes. (gstack)
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - AskUserQuestion
  - WebSearch
triggers:
  - brainstorm this
  - is this worth building
  - help me think through
  - office hours
gbrain:
  schema: 1
  context_queries:
    - id: prior-sessions
      kind: list
      filter:
        type: ceo-plan
        tags_contains: "repo:{repo_slug}"
      sort: updated_at_desc
      limit: 5
      render_as: "## Prior office-hours sessions in this repo"
    - id: builder-profile
      kind: filesystem
      glob: "~/.gstack/builder-profile.jsonl"
      tail: 1
      render_as: "## Your builder profile snapshot"
    - id: design-doc-history
      kind: filesystem
      glob: "~/.gstack/projects/{repo_slug}/*-design-*.md"
      sort: mtime_desc
      limit: 3
      render_as: "## Recent design docs for this project"
    - id: prior-eureka
      kind: filesystem
      glob: "~/.gstack/analytics/eureka.jsonl"
      tail: 5
      render_as: "## Recent eureka moments"
---

## When to invoke this skill

Startup mode: six forcing questions that expose demand reality, status quo, 
desperate specificity, narrowest wedge, observation, and future-fit. Builder 
mode: design thinking brainstorming for side projects, hackathons, learning, 
and open source. Saves a design doc.

Use when asked to "brainstorm this", "I have an idea", "help me think through 
this", "office hours", or "is this worth building".

Proactively invoke this skill (do NOT answer directly) when the user describes 
a new product idea, asks whether something is worth building, wants to think 
through design decisions for something that doesn't exist yet, or is exploring 
a concept before any code is written.

Use before /plan-ceo-review or /plan-eng-review.

## Phase 1: Context Gathering

Understand the project and the area the user wants to change.

1. Read `CLAUDE.md`, `TODOS.md` (if they exist).
2. Run `git log --oneline -30` and `git diff origin/main --stat` to understand 
   recent context.
3. Use Grep/Glob to map relevant codebase areas.
4. List existing design docs:
   ```bash
   ls -t ~/.gstack/projects/$SLUG/*-design-*.md 2>/dev/null
   ```
5. Ask: "What's your goal with this?"

## Phase 2A: Startup Mode — YC Product Diagnostic

Use when the user is building a startup or doing intrapreneurship.

### Operating Principles

- **Specificity is the only currency.** Vague answers get pushed.
- **Interest is not demand.** Waitlists don't count. Behavior counts. Money counts.
- **The user's words beat the founder's pitch.**
- **Watch, don't demo.** Guided walkthroughs teach nothing about real usage.
- **The status quo is your real competitor.**
- **Narrow beats wide, early.**

### The Six Forcing Questions

Ask ONE AT A TIME via AskUserQuestion. Push until answers are specific, 
evidence-based, and uncomfortable.

#### Q1: Demand Reality
"What's the strongest evidence you have that someone actually wants this — not 
'is interested,' not 'signed up for a waitlist,' but would be genuinely upset 
if it disappeared tomorrow?"

Red flags: "People say it's interesting." "We got 500 waitlist signups." 
"VCs are excited."

#### Q2: Status Quo
"What are your users doing right now to solve this problem — even badly? What 
does that workaround cost them?"

Red flags: "Nothing — there's no solution."

#### Q3: Desperate Specificity
"Name the actual human who needs this most. What's their title? What gets them 
promoted? What gets them fired? What keeps them up at night?"

Red flags: Category-level answers. "Healthcare enterprises."

#### Q4: Narrowest Wedge
"What's the smallest possible version of this that someone would pay real 
money for — this week, not after you build the platform?"

Red flags: "We need the full platform first."

#### Q5: Observation & Surprise
"Have you actually sat down and watched someone use this without helping them? 
What did they do that surprised you?"

Red flags: "We sent out a survey." "Nothing surprising."

#### Q6: Future-Fit
"If the world looks meaningfully different in 3 years — and it will — does 
your product become more essential or less?"

Red flags: "The market is growing 20% per year."

## Phase 2B: Builder Mode — Design Partner

Use when building for fun, learning, hacking on open source, at a hackathon, 
or doing research.

### Operating Principles

- **Delight is the currency** — what makes someone say "whoa"?
- **Ship something you can show people.**
- **The best side projects solve your own problem.**
- **Explore before you optimize.**

### Questions (generative, not interrogative)

- **What's the coolest version of this?**
- **Who would you show this to?**
- **What's the fastest path to something you can use or share?**
- **What existing thing is closest to this?**
- **What would you add with unlimited time?**

## Phase 3: Premise Challenge

Before proposing solutions, challenge the premises:

1. **Is this the right problem?**
2. **What happens if we do nothing?**
3. **What existing code already partially solves this?**
4. **If the deliverable is a new artifact: how will users get it?**
5. **Startup mode only:** Synthesize diagnostic evidence from Phase 2A.

Output premises as clear statements the user must agree with.

## Phase 4: Alternatives Generation (MANDATORY)

Produce 2-3 distinct implementation approaches.

For each approach:
```
APPROACH A: [Name]
  Summary: [1-2 sentences]
  Effort:  [S/M/L/XL]
  Risk:    [Low/Med/High]
  Pros:    [2-3 bullets]
  Cons:    [2-3 bullets]
  Reuses:  [existing code/patterns]
```

Rules:
- At least 2 approaches required. 3 preferred.
- One must be **minimal viable** (fewest files, ships fastest).
- One must be **ideal architecture** (best long-term trajectory).
- One can be **creative/lateral** (unexpected approach).

Use AskUserQuestion to confirm choice. STOP — do not proceed until user responds.

## Phase 4.5: Founder Signal Synthesis

Track which signals appeared during the session:
- Articulated a **real problem**
- Named **specific users**
- **Pushed back** on premises
- Project solves **others' problems**
- Has **domain expertise**
- Showed **taste**
- Showed **agency**
- **Defended premise with reasoning** against cross-model challenge

Count signals. Append session entry to builder profile.

## Phase 5-6: Design Doc & Handoff

Read `~/.claude/skills/gstack/office-hours/sections/design-and-handoff.md` 
in full before proceeding. Do not work from memory.

## Capture Learnings

If you discovered a non-obvious pattern, pitfall, or architectural insight, log it:

```bash
~/.claude/skills/gstack/bin/gstack-learnings-log '{"skill":"office-hours",
"type":"TYPE","key":"SHORT_KEY","insight":"DESCRIPTION","confidence":N,
"source":"SOURCE","files":["path/to/file"]}'
```

**Types:** pattern, pitfall, preference, architecture, tool, operational.
**Sources:** observed, user-stated, inferred, cross-model.
**Confidence:** 1-10 (honest assessment).

Only log genuine discoveries that would save time in future sessions.

## Important Rules

- **Never start implementation.** This skill produces design docs, not code.
- **Questions ONE AT A TIME.** Never batch multiple questions.
- **The assignment is mandatory.** Every session ends with a concrete action.
- **If user provides fully formed plan:** skip Phase 2 but still run Phase 3 
  and Phase 4.
- **Completion status:**
  - DONE — design doc APPROVED
  - DONE_WITH_CONCERNS — approved but with open questions
  - NEEDS_CONTEXT — incomplete due to unanswered questions
