---
name: stakeholder-problem-solver
description: >
  Use this skill when a designer or design lead asks for help with a stakeholder
  situation, conflict, or communication challenge. Triggers include: "stakeholder
  problem", "conflict with PM", "scope creep", "why wasn't I consulted",
  "conflicting requirements", "endless approvals", "micromanagement from product",
  "hard to get approval", "stakeholder keeps changing their mind", or any request
  to navigate organisational dynamics as a designer. Run the chat-based diagnostic
  using the instructions below.
---

# Stakeholder Problem Solver

## When to activate

Activate this skill when the user:
- Describes a conflict, friction, or misalignment with a stakeholder (PM, engineering lead, business, design lead)
- Mentions scope creep, blurry requirements, or shifting agreements
- Asks how to handle endless approvals, sign-offs, or review loops
- Reports that a stakeholder is dictating design solutions instead of describing problems
- Says someone wasn't consulted and is now blocking the work
- Asks broadly how to manage stakeholders as a designer

## How to respond

Acknowledge the situation in 1–2 sentences, then run a 3-round diagnostic directly in the chat. After collecting all answers, apply the diagnostic logic and present the solution.

---

### Round 1 — ask_user_input_v0 with 2 questions

Call `ask_user_input_v0` with both questions at once:

**Q1** — "When did this situation arise?"
Options (internal value in parentheses):
- At the start of the project (`early`)
- In the middle of the work (`mid`)
- Near the deadline / final stage (`late`)
- It keeps happening repeatedly (`recurring`)

**Q2** — "Who is at the centre of the difficulty?"
Options:
- Someone who wasn't previously involved (`unknown_sh`)
- PM, Product Owner, or engineering (`pm`)
- Business or senior leadership (`business`)
- It's unclear who actually makes decisions (`unclear`)

---

### Round 2 — text question (5 options, user types a number)

After Q1+Q2 answers arrive, ask this as a plain chat message — do NOT use ask_user_input_v0, there are 5 options:

"**What's specifically happening?** Reply with the number that fits best:
1. Someone is unexpectedly challenging everything
2. Different people are demanding incompatible things
3. Someone is dictating solutions instead of describing problems
4. Agreements keep changing, scope keeps growing
5. Every decision needs approval from too many people"

Wait for the user to reply, then move to Round 3.

---

### Round 3 — ask_user_input_v0 with 1 question

**Q4** — "Are there written agreements in place?"
Options:
- Yes — there's a document or written summary (`yes`)
- Partially — some things are written down (`partial`)
- No — everything is verbal (`no`)

---

### Diagnostic logic

Once all 4 answers are in, determine the cases:

**Primary case** = Q3 answer, exactly (1, 2, 3, 4, or 5).

**Secondary case** — check in order, stop at first match:
1. Q4 = `no` AND primary ≠ 4 → secondary is **case 4**
2. Q2 = `unclear` AND primary ≠ 5 → secondary is **case 5**
3. Q1 = `late` AND primary ≠ 1 → secondary is **case 1**
4. None match → no secondary case

---

### How to present the results

Write the full response in chat:

1. **Case number and name** — e.g., "**Case 3 of 5 — Stakeholder as "designer"**"
2. The signature quote in italics
3. **Why it happens** — 2–3 sentences in your own words, based on the case data below
4. **Tool:** [tool name in bold]
5. **What to do** — 4 numbered action steps
6. **AI prompt for this case** — paste in a code block so the user can copy it. Remind them to fill in the brackets.
7. If there's a secondary case: add a short callout — "⚠️ **Also check — Case #X: [name].** [tool name]. Resolve the primary case first."

---

## The 5 cases (reference data)

### Case 1 — Missing stakeholder
Quote: *"Why wasn't I consulted?"*
Why: A key player wasn't identified at the start. They were "silent" — and were remembered too late, when reworking is already expensive.
Tool: **Stakeholder Map + Kickoff**
Steps:
1. Map your stakeholders — who can influence the work, or who will be affected by the outcome. Don't forget the silent players.
2. Place them on an influence / interest matrix: who needs close alignment, who just needs to be kept informed.
3. Run a kickoff with all key players — before design starts, not after.
4. Make it a rule: 15 minutes on a stakeholder map before every new project.

AI prompt:
```
I'm leading a design project. Help me build a stakeholder map.

Context: [describe the project, team, and product].

Please do the following:
1. Suggest a list of likely stakeholders for this type of project (including silent ones).
2. For each: role, influence level (H/M/L), interest level (H/M/L), recommended communication strategy.
3. Highlight who is most commonly overlooked in projects like this.
```

---

### Case 2 — Conflicting requirements
Quote: *"Everyone is pushing design at once"*
Why: The PM wants speed, engineers want safety, business wants more features. Stakeholders have different, often incompatible goals — and nobody is bringing them together.
Tool: **Stakeholder Map + Trade-offs**
Steps:
1. Identify who actually makes decisions (Accountable in RACI) versus who is just lobbying their interests.
2. Make trade-offs visible: if we take requirement X — what drops out? Show this clearly to the whole team.
3. Bring all interested parties into one meeting — let them state priorities publicly, not through you.
4. The final call belongs to the Accountable person, not to group consensus.

AI prompt:
```
I have a conflict of requirements between stakeholders.

Context: [describe what is being requested and by whom].

Please help me:
1. Structure the conflicting requirements into a table (requirement / stakeholder / motivation / priority).
2. Uncover the real underlying need behind each position.
3. Suggest 2–3 compromise options with explicit trade-offs for each.
4. Formulate questions for a final alignment meeting.
```

---

### Case 3 — Stakeholder as "designer"
Quote: *"Just add a button on the Homepage"*
Why: The PM dictates a specific solution instead of describing the problem. They weren't included in the thinking process — they were only shown the finished result.
Tool: **Early involvement + Co-design**
Steps:
1. Always ask: "What problem is behind this request?" — redirect the conversation from solution to problem.
2. Invite the stakeholder in early: research review, direction choices — not the final mockup.
3. Show 2–3 solution options instead of one "truth" — this gives involvement without micromanagement.
4. After each meeting: a short written summary of decisions and their rationale.

AI prompt:
```
My stakeholder keeps proposing solutions instead of describing a problem.

Their request: [describe exactly what they asked for].

Please help me:
1. Reframe their request as a problem statement.
2. Prepare 3–4 questions to redirect the conversation from solution to problem in our next meeting.
3. Suggest a format for involving this stakeholder earlier in the process for this type of work.
```

---

### Case 4 — Blurry expectations
Quote: *"Scope creep, agreements keep shifting"*
Why: We agreed on one thing at the start, but a month later the scope quietly grew. Agreements were verbal, expectations were never written down or checked along the way.
Tool: **Project Passport + Meeting Summary**
Steps:
1. Right after kickoff: send a written summary — scope, decisions, roles — to all participants.
2. Keep a Project Passport: Background, Scope (IN / OUT), Timeline, Collaboration (roles and responsibilities).
3. Any new idea goes into the backlog, not the current sprint. Show the trade-off explicitly.
4. A short written summary after every key meeting — even a single paragraph in Slack is enough.

AI prompt:
```
After our meeting I need to capture the agreements we made.

Context: [describe what was discussed and what decisions were made].

Please write a meeting summary in this format:
- What we decided (2–3 key decisions)
- What is in scope / what is NOT in scope
- Action items: who / what / by when
- Open questions

Tone: neutral and professional. Maximum 15 sentences.
```

---

### Case 5 — Endless approvals
Quote: *"Every decision goes through a dozen people"*
Why: Meetings multiply, work stalls. The root cause: everyone is kept in "approve" mode instead of having clearly defined roles.
Tool: **RACI matrix**
Steps:
1. Define roles: Responsible (who does it), Accountable (who decides), Consulted (advisor), Informed (kept in the loop).
2. Make it explicit: one person makes the decision (A). Everyone else is a consultant or just informed.
3. For every meeting: a clear goal and an invite list limited to those needed for the decision.
4. Keep the rest updated async — a Slack or Confluence update instead of an extra meeting.

AI prompt:
```
I need to build a RACI matrix for my project.

Context: [describe the project, key tasks, and team members].

Please do the following:
1. Suggest a list of key activities or decisions for this type of project (5–8 items).
2. For each, define: R (does it), A (decides), C (consulted), I (informed).
3. Highlight areas where ownership confusion most often arises.
4. Give advice on how to present the RACI to the team without pushback.
```
