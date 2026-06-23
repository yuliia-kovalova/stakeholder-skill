# Stakeholder Problem Solver

An interactive diagnostic tool for designers that helps identify the type of stakeholder problem you're facing and delivers a concrete solution with a ready-to-use AI prompt.

Built on the lecture **"Stakeholder Management for Designers"** by Yuliia Kovalova.

---

## Who it's for

Product designers and design leads who encounter common stakeholder challenges: missed players, conflicting requirements, micromanagement, or endless approval loops.

---

## How to use it

The tool walks you through 3 steps.

### Step 1 — Diagnosis (4 questions)

Answer each question by selecting one option:

| # | Question |
|---|----------|
| 1 | When did this situation arise? |
| 2 | Who is the source of the difficulty? |
| 3 | What is specifically happening? |
| 4 | Are there written agreements in place? |

> Question 3 is the key one — it determines the case type. Questions 1, 2, and 4 provide additional context and may surface a secondary hidden problem.

### Step 2 — Case identification

Based on your answers, the tool identifies one of 5 typical cases and explains why this situation is happening.

If your answers signal a second related problem, it will appear as a warning. Resolve the primary case first, then address the secondary one.

### Step 3 — Solution

For each case: 4 concrete action steps and a ready-to-use AI prompt. Copy the prompt into Claude or ChatGPT and fill in your context wherever you see square brackets.

---

## Cases covered

| Case | Situation | Tool |
|------|-----------|------|
| 1 | "Why wasn't I consulted?" — a missed stakeholder | Stakeholder Map + Kickoff |
| 2 | Different people are demanding incompatible things | Stakeholder Map + Trade-offs |
| 3 | Someone is dictating solutions instead of describing problems | Early involvement + Co-design |
| 4 | Agreements keep shifting, scope keeps growing | Project Passport + Meeting Summary |
| 5 | Every decision requires approval from too many people | RACI matrix |

---

## Tools referenced

**Stakeholder Map** — an influence / interest matrix. Divides stakeholders into 4 zones: closely align, keep satisfied, inform, monitor.

**RACI** — role clarity framework: Responsible (does the work), Accountable (makes the call), Consulted (advisor), Informed (kept in the loop). Resolves most "why wasn't I asked?" conflicts before they happen.

**Project Passport** — a kickoff document covering scope, timeline, roles, and what is explicitly excluded from the project.

**Meeting Summary** — a short written record of agreements after every key meeting. Even one paragraph in Slack is enough.

**AI prompt** — a ready-made prompt for Claude or ChatGPT tailored to each case. Replace the text in `[brackets]` with your context to get structured, actionable help.

---

## Secondary case logic

The tool may detect a hidden second problem alongside the primary one:

- No written agreements + primary problem is not about documentation → also flags case #4
- Unclear who makes decisions + primary problem is not about roles → also flags case #5
- Problem surfaced at the final stage + primary is not about a missed stakeholder → also flags case #1

---

## Context

This tool is built on the lecture [Stakeholder Management for Designers](https://www.figma.com/slides/xFZApfIqcbtmpa4YDfc23Z) by Yuliia Kovalova, Product Design Lead at SmartBear.

**The core idea from the lecture:** a designer's impact = quality of work × ability to move it through the organisation. The second part of that equation is usually the bottleneck.
