---
name: stakeholder-problem-solver
description: >
  Use this skill when a designer or design lead asks for help with a stakeholder
  situation, conflict, or communication challenge. Triggers include: "stakeholder
  problem", "conflict with PM", "scope creep", "why wasn't I consulted",
  "conflicting requirements", "endless approvals", "micromanagement from product",
  "hard to get approval", "stakeholder keeps changing their mind", or any request
  to navigate organisational dynamics as a designer. Present the interactive
  diagnostic tool using the instructions below.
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

1. Acknowledge the situation in 1–2 sentences.
2. Introduce the tool with a line like: *"Here's a quick diagnostic — answer 4 questions and you'll get the specific framework and an AI prompt for your situation."*
3. Render the interactive HTML widget below using your `show_widget` capability.
4. After the widget, you can offer to go deeper on any of the 5 cases if the user wants to discuss further.

## The 5 cases this tool covers

For your own reference when discussing results with the user:

| Case | Pattern | Tool |
|------|---------|------|
| 1 | Missing stakeholder — "why wasn't I consulted?" | Stakeholder Map + Kickoff |
| 2 | Conflicting requirements from multiple parties | Stakeholder Map + Trade-offs |
| 3 | Stakeholder dictates solutions, not problems | Early involvement + Co-design |
| 4 | Scope creep, verbal agreements that shift | Project Passport + Meeting Summary |
| 5 | Endless approvals, unclear decision ownership | RACI matrix |

## Widget HTML

Render the following HTML exactly as-is using the `show_widget` tool.
Loading messages to use: "Setting up the diagnostic...", "Loading cases from the lecture...", "Almost ready..."

```html
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#F6F4EF;--card:#FFFFFF;--text:#1A1A1A;--text-sec:#5A5A5A;--text-ter:#999;--border:rgba(0,0,0,0.10);--border-em:rgba(0,0,0,0.22);--bg-sec:#F0EDE8;--bg-warn:#FFFBF0;--border-warn:#F0E0B0;--text-warn:#7A5800;--bg-ok:#F0FDF4;--text-ok:#166534;--radius-md:8px;--radius-lg:12px;--c1:#7F77DD;--c1b:#EEEDFE;--c2:#D85A30;--c2b:#FAECE7;--c3:#1D9E75;--c3b:#E1F5EE;--c4:#378ADD;--c4b:#E6F1FB;--c5:#BA7517;--c5b:#FAEEDA}
@media(prefers-color-scheme:dark){:root{--bg:#1A1A1A;--card:#242424;--text:#F0EDE8;--text-sec:#A8A8A8;--text-ter:#666;--border:rgba(255,255,255,0.10);--border-em:rgba(255,255,255,0.25);--bg-sec:#2E2E2E;--bg-warn:#2A2000;--border-warn:#5A4000;--text-warn:#FACC15;--bg-ok:#052E16;--text-ok:#86EFAC;--c1:#AFA9EC;--c1b:#26215C;--c2:#F0997B;--c2b:#4A1B0C;--c3:#5DCAA5;--c3b:#04342C;--c4:#85B7EB;--c4b:#042C53;--c5:#EF9F27;--c5b:#412402}}
</style>
<h2 class="sr-only">Stakeholder Problem Solver — identify your stakeholder situation and get a concrete solution</h2>
<div id="app" style="max-width:540px;margin:0 auto;padding:1rem 0"></div>
<script>
const CASES={
  1:{id:1,icon:"ti-user-question",av:"--c1",ab:"--c1b",title:"Missing stakeholder",quote:'"Why wasn\'t I consulted?"',why:"A key player wasn't identified at the start. They were \"silent\" — and were remembered too late, when reworking is already expensive.",tool:"Stakeholder Map + Kickoff",steps:["Map your stakeholders — who can influence the work, or who will be affected by the outcome. Don't forget the silent players.","Place them on an influence / interest matrix: who needs close alignment, who just needs to be kept informed.","Run a kickoff with all key players — before design starts, not after.","Make it a rule: 15 minutes on a stakeholder map before every new project."],ai:`I'm leading a design project. Help me build a stakeholder map.\n\nContext: [describe the project, team, and product].\n\nPlease do the following:\n1. Suggest a list of likely stakeholders for this type of project (including silent ones).\n2. For each: role, influence level (H/M/L), interest level (H/M/L), recommended communication strategy.\n3. Highlight who is most commonly overlooked in projects like this.`},
  2:{id:2,icon:"ti-flame",av:"--c2",ab:"--c2b",title:"Conflicting requirements",quote:'"Everyone is pushing design at once"',why:"The PM wants speed, engineers want safety, business wants more features. Stakeholders have different, often incompatible goals — and nobody is bringing them together.",tool:"Stakeholder Map + Trade-offs",steps:["Identify who actually makes decisions (Accountable in RACI) versus who is just lobbying their interests.","Make trade-offs visible: if we take requirement X — what drops out? Show this clearly to the whole team.","Bring all interested parties into one meeting — let them state priorities publicly, not through you.","The final call belongs to the Accountable person, not to group consensus."],ai:`I have a conflict of requirements between stakeholders.\n\nContext: [describe what is being requested and by whom].\n\nPlease help me:\n1. Structure the conflicting requirements into a table (requirement / stakeholder / motivation / priority).\n2. Uncover the real underlying need behind each position.\n3. Suggest 2–3 compromise options with explicit trade-offs for each.\n4. Formulate questions for a final alignment meeting.`},
  3:{id:3,icon:"ti-pencil",av:"--c3",ab:"--c3b",title:'Stakeholder as "designer"',quote:'"Just add a button on the Homepage"',why:"The PM dictates a specific solution instead of describing the problem. They weren't included in the thinking process — they were only shown the finished result.",tool:"Early involvement + Co-design",steps:["Always ask: \"What problem is behind this request?\" — redirect the conversation from solution to problem.","Invite the stakeholder in early: research review, direction choices — not the final mockup.","Show 2–3 solution options instead of one \"truth\" — this gives involvement without micromanagement.","After each meeting: a short written summary of decisions and their rationale."],ai:`My stakeholder keeps proposing solutions instead of describing a problem.\n\nTheir request: [describe exactly what they asked for].\n\nPlease help me:\n1. Reframe their request as a problem statement.\n2. Prepare 3–4 questions to redirect the conversation from solution to problem in our next meeting.\n3. Suggest a format for involving this stakeholder earlier in the process for this type of work.`},
  4:{id:4,icon:"ti-clipboard-list",av:"--c4",ab:"--c4b",title:"Blurry expectations",quote:'"Scope creep, agreements keep shifting"',why:"We agreed on one thing at the start, but a month later the scope quietly grew. Agreements were verbal, expectations were never written down or checked along the way.",tool:"Project Passport + Meeting Summary",steps:["Right after kickoff: send a written summary — scope, decisions, roles — to all participants.","Keep a Project Passport: Background, Scope (IN / OUT), Timeline, Collaboration (roles and responsibilities).","Any new idea goes into the backlog, not the current sprint. Show the trade-off explicitly.","A short written summary after every key meeting — even a single paragraph in Slack is enough."],ai:`After our meeting I need to capture the agreements we made.\n\nContext: [describe what was discussed and what decisions were made].\n\nPlease write a meeting summary in this format:\n- What we decided (2–3 key decisions)\n- What is in scope / what is NOT in scope\n- Action items: who / what / by when\n- Open questions\n\nTone: neutral and professional. Maximum 15 sentences.`},
  5:{id:5,icon:"ti-refresh",av:"--c5",ab:"--c5b",title:"Endless approvals",quote:'"Every decision goes through a dozen people"',why:"Meetings multiply, work stalls. The root cause: everyone is kept in \"approve\" mode instead of having clearly defined roles.",tool:"RACI matrix",steps:["Define roles: Responsible (who does it), Accountable (who decides), Consulted (advisor), Informed (kept in the loop).","Make it explicit: one person makes the decision (A). Everyone else is a consultant or just informed.","For every meeting: a clear goal and an invite list limited to those needed for the decision.","Keep the rest updated async — a Slack or Confluence update instead of an extra meeting."],ai:`I need to build a RACI matrix for my project.\n\nContext: [describe the project, key tasks, and team members].\n\nPlease do the following:\n1. Suggest a list of key activities or decisions for this type of project (5–8 items).\n2. For each, define: R (does it), A (decides), C (consulted), I (informed).\n3. Highlight areas where ownership confusion most often arises.\n4. Give advice on how to present the RACI to the team without pushback.`}
};
const QS=[
  {id:"timing",q:"When did this situation arise?",opts:[{v:"early",l:"At the start of the project"},{v:"mid",l:"In the middle of the work"},{v:"late",l:"Near the deadline / at the final stage"},{v:"recurring",l:"It keeps happening repeatedly"}]},
  {id:"source",q:"Who is the source of the difficulty?",opts:[{v:"unknown_sh",l:"Someone who wasn't previously involved"},{v:"pm",l:"PM or Product Owner"},{v:"engineering",l:"Engineers or Tech Lead"},{v:"business",l:"Business or senior management"},{v:"unclear",l:"It's unclear who actually makes decisions"}]},
  {id:"problem",q:"What is specifically happening?",opts:[{v:"1",l:"Someone is unexpectedly challenging everything"},{v:"2",l:"Different people are demanding incompatible things"},{v:"3",l:"Someone is dictating solutions instead of problems"},{v:"4",l:"Agreements keep changing, scope keeps growing"},{v:"5",l:"Every decision needs approval from too many people"}]},
  {id:"docs",q:"Are there written agreements in place?",opts:[{v:"yes",l:"Yes — there's a document or summary"},{v:"partial",l:"Partially — something was written down"},{v:"no",l:"No — everything is verbal"}]}
];
const S={phase:"quiz",q:0,ans:{},diag:null,ai:false,copied:false};
function dx(a){const p=parseInt(a.problem);let s=null;if(a.docs==="no"&&p!==4)s=4;else if(a.source==="unclear"&&p!==5)s=5;else if(a.timing==="late"&&p!==1)s=1;return{p,s};}
function cv(n){return`var(${n})`;}
function renderQuiz(){
  const q=QS[S.q];const sel=S.ans[q.id];const last=S.q===QS.length-1;
  const bars=QS.map((_,i)=>`<div style="height:3px;flex:1;border-radius:2px;background:${i<=S.q?"var(--text)":"var(--border)"}"></div>`).join("");
  const opts=q.opts.map(o=>`<button data-a="sel" data-v="${o.v}" style="display:block;width:100%;text-align:left;padding:11px 14px;border-radius:var(--radius-md);border:${sel===o.v?"1.5px solid var(--border-em)":"0.5px solid var(--border)"};background:${sel===o.v?"var(--bg-sec)":"var(--card)"};cursor:pointer;font-size:14px;font-weight:${sel===o.v?"500":"400"};color:var(--text);margin-bottom:8px">${o.l}</button>`).join("");
  const back=S.q>0?`<button data-a="back" style="flex:1;padding:11px;border-radius:var(--radius-md);border:0.5px solid var(--border-em);background:var(--card);cursor:pointer;font-size:13px;color:var(--text-sec)">← Back</button>`:"";
  const next=`<button data-a="next" ${sel?"":"disabled"} style="flex:2;padding:11px;border-radius:var(--radius-md);border:none;background:var(--text);cursor:${sel?"pointer":"not-allowed"};font-size:14px;font-weight:500;color:var(--bg);opacity:${sel?1:.3}">${last?"Identify case →":"Next →"}</button>`;
  return`<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px"><span style="font-size:12px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.07em">Stakeholder Solver</span></div><div style="display:flex;gap:5px;margin-bottom:18px">${bars}</div><div style="background:var(--card);border-radius:var(--radius-lg);border:0.5px solid var(--border);padding:1rem 1.25rem"><div style="font-size:12px;color:var(--text-ter);margin-bottom:8px">${S.q+1} / ${QS.length}</div><div style="font-size:17px;font-weight:500;color:var(--text);margin-bottom:18px;line-height:1.4">${q.q}</div>${opts}<div style="display:flex;gap:10px;margin-top:8px">${back}${next}</div></div>`;
}
function renderDiagnosis(){
  const c=CASES[S.diag.p];const sc=S.diag.s?CASES[S.diag.s]:null;const ac=cv(c.av);const ab=cv(c.ab);
  const warn=sc?`<div style="background:var(--bg-warn);border:0.5px solid var(--border-warn);border-radius:var(--radius-md);padding:11px 14px;margin-bottom:12px;display:flex;gap:10px;align-items:flex-start"><i class="ti ti-alert-triangle" style="font-size:16px;color:var(--text-warn);flex-shrink:0;margin-top:1px" aria-hidden="true"></i><div style="font-size:13px;color:var(--text-warn);line-height:1.5"><strong>Also check:</strong> there are signs of case #${sc.id}: "${sc.title}". Address this after the primary issue.</div></div>`:"";
  return`<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px"><span style="font-size:12px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.07em">Stakeholder Solver</span><button data-a="restart" style="font-size:13px;color:var(--text-ter);background:none;border:none;cursor:pointer;padding:0">← Start over</button></div><div style="background:var(--card);border-radius:var(--radius-lg);border:0.5px solid var(--border);padding:1rem 1.25rem;margin-bottom:12px"><div style="display:flex;align-items:center;gap:14px;padding-bottom:14px;border-bottom:0.5px solid var(--border);margin-bottom:14px"><div style="width:44px;height:44px;min-width:44px;border-radius:50%;background:${ab};display:flex;align-items:center;justify-content:center"><i class="ti ${c.icon}" style="font-size:20px;color:${ac}" aria-hidden="true"></i></div><div><div style="font-size:11px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.06em;margin-bottom:3px">Case ${c.id} of 5</div><div style="font-size:17px;font-weight:500;color:var(--text)">${c.title}</div></div></div><div style="font-style:italic;font-size:15px;color:${ac};margin-bottom:14px;font-family:Georgia,serif">${c.quote}</div><div style="font-size:11px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.06em;margin-bottom:6px">Why it happens</div><p style="font-size:14px;color:var(--text-sec);line-height:1.6">${c.why}</p></div>${warn}<button data-a="solve" style="width:100%;padding:12px;border-radius:var(--radius-md);border:none;background:${ac};cursor:pointer;font-size:14px;font-weight:500;color:#fff">How to fix it → ${c.tool}</button>`;
}
function renderSolution(){
  const c=CASES[S.diag.p];const sc=S.diag.s?CASES[S.diag.s]:null;const ac=cv(c.av);const ab=cv(c.ab);
  const steps=c.steps.map((s,i)=>`<div style="display:flex;gap:12px;align-items:flex-start;margin-bottom:14px"><div style="width:26px;height:26px;min-width:26px;border-radius:50%;background:${ab};display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:500;color:${ac};margin-top:1px">${i+1}</div><p style="font-size:14px;color:var(--text);line-height:1.6;margin:0">${s}</p></div>`).join("");
  const aiBody=S.ai?`<div style="margin-top:14px;padding-top:14px;border-top:0.5px solid var(--border)"><pre style="font-family:ui-monospace,monospace;font-size:12px;line-height:1.7;color:var(--text-sec);background:var(--bg-sec);border-radius:var(--radius-md);padding:12px;margin-bottom:10px;white-space:pre-wrap;word-break:break-word;border:0.5px solid var(--border)">${c.ai}</pre><button data-a="copy" style="width:100%;padding:9px;border-radius:var(--radius-md);border:0.5px solid var(--border-em);background:${S.copied?"var(--bg-ok)":"var(--card)"};cursor:pointer;font-size:13px;font-weight:500;color:${S.copied?"var(--text-ok)":"var(--text)"}"><i class="ti ti-${S.copied?"check":"copy"}" style="font-size:14px;vertical-align:-2px;margin-right:4px" aria-hidden="true"></i>${S.copied?"Copied!":"Copy prompt"}</button></div>`:"";
  const warn=sc?`<div style="background:var(--bg-warn);border:0.5px solid var(--border-warn);border-radius:var(--radius-md);padding:11px 14px;margin-bottom:12px;display:flex;gap:10px"><i class="ti ti-alert-triangle" style="font-size:16px;color:var(--text-warn);flex-shrink:0;margin-top:2px" aria-hidden="true"></i><div style="font-size:13px;color:var(--text-warn);line-height:1.5"><strong>Also check — case #${sc.id}:</strong> "${sc.title}". Tool: <strong>${sc.tool}</strong>.</div></div>`:"";
  return`<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px"><span style="font-size:12px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.07em">Stakeholder Solver</span><button data-a="restart" style="font-size:13px;color:var(--text-ter);background:none;border:none;cursor:pointer;padding:0">← Start over</button></div><div style="background:var(--card);border-radius:var(--radius-lg);border:0.5px solid var(--border);padding:1rem 1.25rem;margin-bottom:12px"><div style="display:flex;align-items:center;gap:10px;padding-bottom:12px;border-bottom:0.5px solid var(--border);margin-bottom:16px"><div style="width:36px;height:36px;min-width:36px;border-radius:var(--radius-md);background:${ab};display:flex;align-items:center;justify-content:center"><i class="ti ${c.icon}" style="font-size:18px;color:${ac}" aria-hidden="true"></i></div><div><div style="font-size:11px;color:var(--text-ter);text-transform:uppercase;letter-spacing:.06em">Tool</div><div style="font-size:15px;font-weight:500;color:${ac}">${c.tool}</div></div></div><div style="font-size:11px;font-weight:500;color:var(--text-ter);text-transform:uppercase;letter-spacing:.06em;margin-bottom:14px">What to do</div>${steps}</div><div style="background:var(--card);border-radius:var(--radius-lg);border:0.5px solid var(--border);padding:1rem 1.25rem;margin-bottom:12px"><button data-a="ai" style="width:100%;display:flex;align-items:center;justify-content:space-between;background:none;border:none;cursor:pointer;padding:0;text-align:left"><div style="display:flex;align-items:center;gap:10px"><div style="width:36px;height:36px;min-width:36px;border-radius:var(--radius-md);background:var(--bg-sec);display:flex;align-items:center;justify-content:center"><i class="ti ti-sparkles" style="font-size:18px;color:var(--text-sec)" aria-hidden="true"></i></div><div><div style="font-size:14px;font-weight:500;color:var(--text)">AI prompt for this case</div><div style="font-size:12px;color:var(--text-ter)">Ready to use in Claude or ChatGPT</div></div></div><i class="ti ti-chevron-${S.ai?"up":"down"}" style="font-size:16px;color:var(--text-ter)" aria-hidden="true"></i></button>${aiBody}</div>${warn}<button data-a="restart" style="width:100%;padding:11px;border-radius:var(--radius-md);border:0.5px solid var(--border-em);background:var(--card);cursor:pointer;font-size:13px;color:var(--text-sec)">← Start over</button>`;
}
function render(){const app=document.getElementById("app");if(S.phase==="quiz")app.innerHTML=renderQuiz();else if(S.phase==="diag")app.innerHTML=renderDiagnosis();else if(S.phase==="sol")app.innerHTML=renderSolution();}
document.getElementById("app").addEventListener("click",function(e){
  const t=e.target.closest("[data-a]");if(!t)return;
  const a=t.dataset.a;const v=t.dataset.v;
  if(a==="sel"){S.ans[QS[S.q].id]=v;render();}
  else if(a==="next"){if(!S.ans[QS[S.q].id])return;if(S.q<QS.length-1)S.q++;else{S.diag=dx(S.ans);S.phase="diag";}render();}
  else if(a==="back"){if(S.q>0)S.q--;render();}
  else if(a==="solve"){S.phase="sol";render();}
  else if(a==="ai"){S.ai=!S.ai;render();}
  else if(a==="copy"){navigator.clipboard.writeText(CASES[S.diag.p].ai).then(()=>{S.copied=true;render();setTimeout(()=>{S.copied=false;render();},2000);});}
  else if(a==="restart"){Object.assign(S,{phase:"quiz",q:0,ans:{},diag:null,ai:false,copied:false});render();}
});
render();
</script>
```
