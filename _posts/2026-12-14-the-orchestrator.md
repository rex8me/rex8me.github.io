---
title: "The Orchestrator: How Agents Know What Applies"
description: "Part 2 of From Answers to Outcomes. An answer can be relevant and still be wrong. What connected context adds, and how an orchestrator decides what to fetch, what applies and what happens next."
author: Abinaya Govindan
categories: [AI Architecture, Agentic AI]
tags: [orchestration, context-graph, production, failure-diagnosis, ownership, multi-agent, series]
---


> This is Part 2 of [From Answers to Outcomes](/series/), a series on what I've learned building AI systems for enterprise teams. [Part 1]({% post_url 2026-09-26-before-you-build-another-model %}) ended with a question: for any given step, which part of the system should own the problem? Something has to answer that every time a request comes in. This part is about that something.
{: .prompt-info }

A few weeks after a system goes live, a message like this tends to arrive.

A technician asked about fault E17 on an espresso machine running firmware 4.2. The answer was clear, well structured and confident. It was also the fix for firmware 3.x, which on 4.2 means replacing a part that isn't broken.

What happens next is usually a “quick” brainstorming meeting. Two hours later, we have four plausible fixes, each belonging to a different part of the system. The prompt, naturally, has gained another sentence.

Someone suggests a stronger model. Someone else suggests adding a line to the prompt: *always check the firmware version.* Someone is sure the 4.2 service bulletin was never ingested. Someone asks why the system didn't ask which firmware the machine was on.

Every one of those is a reasonable fix, and none of them asks the question underneath: did the system know what it needed to know to answer?

In E17 it didn't, and not because the information was missing. The answer was relevant and still wrong, because the pieces needed to make the decision had never been brought together in the same context. This part follows that through three responsibilities: **deciding what to fetch**, **understanding what applies**, and **knowing what to do next**.

<figure class="fetch-apply-next" style="margin: 1.5rem 0;">
<div style="overflow-x:auto;max-width:100%;-webkit-overflow-scrolling:touch;">
<svg viewBox="0 0 760 230" role="img" aria-labelledby="fan-title fan-desc" style="width:100%;min-width:620px;max-width:760px;height:auto;display:block;margin:0 auto;font-family:inherit;">
  <title id="fan-title">Figure 1: what the orchestrator decides, and where the context graph fits</title>
  <desc id="fan-desc">Four boxes left to right. The orchestrator asks what it needs to know and picks sources. Sources and connected context, for example a context graph, return information and show how it relates to the situation. The orchestrator checks whether the evidence is sufficient. The next step is to retrieve more, ask, delegate, act or respond; retrieving more or asking loops back to the start. Labels above group these as deciding what to fetch, understanding what applies, and knowing what to do next.</desc>
  <text x="95" y="20" font-size="12" font-weight="700" fill="currentColor" opacity="0.75" text-anchor="middle">1  Deciding what to fetch</text>
  <text x="285" y="20" font-size="12" font-weight="700" fill="currentColor" opacity="0.75" text-anchor="middle">2  Understanding what applies</text>
  <text x="570" y="20" font-size="12" font-weight="700" fill="currentColor" opacity="0.75" text-anchor="middle">3  Knowing what to do next</text>
  <path d="M20 28 H170" stroke="#64748b" stroke-opacity="0.5" stroke-width="2"/><path d="M210 28 H360" stroke="#8b5cf6" stroke-opacity="0.6" stroke-width="2"/><path d="M400 28 H740" stroke="#64748b" stroke-opacity="0.5" stroke-width="2"/>
  <rect x="10" y="40" width="170" height="104" rx="12" fill="#64748b" fill-opacity="0.12" stroke="#64748b" stroke-width="1.6"/>
  <text x="22" y="60" font-size="10" font-weight="700" fill="#64748b">ORCHESTRATOR</text>
  <text x="22" y="84" font-size="13" font-weight="700" fill="currentColor">What do I need</text>
  <text x="22" y="102" font-size="13" font-weight="700" fill="currentColor">to know?</text>
  <text x="22" y="128" font-size="11" font-style="italic" fill="currentColor" opacity="0.8">picks sources and capabilities</text>
  <rect x="200" y="40" width="170" height="104" rx="12" fill="#8b5cf6" fill-opacity="0.12" stroke="#8b5cf6" stroke-width="1.6"/>
  <text x="212" y="55" font-size="9.5" font-weight="700" fill="#8b5cf6">SOURCES +</text><text x="212" y="67" font-size="9.5" font-weight="700" fill="#8b5cf6">CONNECTED CONTEXT</text>
  <text x="212" y="84" font-size="13" font-weight="700" fill="currentColor">Retrieve, then see</text>
  <text x="212" y="102" font-size="13" font-weight="700" fill="currentColor">how it connects</text>
  <text x="212" y="128" font-size="11" font-style="italic" fill="currentColor" opacity="0.8">e.g. held in a context graph</text>
  <rect x="390" y="40" width="170" height="104" rx="12" fill="#64748b" fill-opacity="0.12" stroke="#64748b" stroke-width="1.6"/>
  <text x="402" y="60" font-size="10" font-weight="700" fill="#64748b">ORCHESTRATOR</text>
  <text x="402" y="84" font-size="13" font-weight="700" fill="currentColor">Is the evidence</text>
  <text x="402" y="102" font-size="13" font-weight="700" fill="currentColor">sufficient?</text>
  <text x="402" y="128" font-size="11" font-style="italic" fill="currentColor" opacity="0.8">checks, then decides</text>
  <rect x="580" y="40" width="170" height="104" rx="12" fill="#10b981" fill-opacity="0.12" stroke="#10b981" stroke-width="1.6"/>
  <text x="592" y="60" font-size="10" font-weight="700" fill="#10b981">NEXT STEP</text>
  <text x="592" y="84" font-size="12" font-weight="700" fill="currentColor">Retrieve more · Ask</text>
  <text x="592" y="102" font-size="12" font-weight="700" fill="currentColor">Delegate · Act · Respond</text>
  <path d="M182 92 H194" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.6"/><path d="M199 92 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.55"/>
  <path d="M372 92 H384" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.6"/><path d="M389 92 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.55"/>
  <path d="M562 92 H574" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.6"/><path d="M579 92 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.55"/>
  <path d="M665 146 V172 Q665 182 655 182 H105 Q95 182 95 172 V152" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.6" stroke-dasharray="5 4"/><path d="M95 146 l-5 9 h10 z" fill="currentColor" fill-opacity="0.55"/>
  <text x="380" y="200" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.85">Not enough evidence? Retrieve more, or ask. The orchestrator decides; connected context informs.</text>
  <text x="380" y="222" font-size="11" font-style="italic" fill="currentColor" text-anchor="middle" opacity="0.75">Retrieval finds information. Context connects evidence to establish what applies. Orchestration decides what happens next.</text>
</svg>
</div>
<figcaption style="text-align:center;font-size:.9rem;opacity:.8;">Figure 1: The orchestrator decides what to fetch and what to do next. Sources and connected context supply the information and how it relates to the situation.</figcaption>
</figure>

Figure 1 is the shape of this whole part. The orchestrator owns the first and last boxes. The middle one, connected context, is what most systems I've seen are missing, and it's where E17 went wrong.

## Why retrieval alone isn't enough

The usual way to handle a failure like E17 is one at a time: change the prompt a little, patch something, hope it doesn't break the next one. What changed my view was lining issues up with three things side by side:

1. **What the field actually did:** what was tried first, what came next, where the job ended.
2. **What the official documentation says:** which document, which section, for which model and version.
3. **What the AI system answered,** and which sources it leaned on.

Side by side, the failures stopped looking random. Three patterns kept coming back.

**Not all the knowledge is where the system can see it.** Teams work from their own handbooks, engineers keep personal checklists, and the best current step often lives in someone's head. A system that reads only the official sources can be faithful to every one of them and still miss what everyone in the field knows.

**What the system can see doesn't always apply.** For E17, the candidates that came back included:

- a manual chapter that **mentions** E17 but never says how to fix it;
- the 3.x bulletin: a real fix, for **another version**. A newer 4.2 bulletin existed, but the relationship between the two hadn't been recorded;
- a past case that **looked similar** but had a different cause.

All of them look relevant and score well on similarity. None of them should decide the answer. The 4.2 bulletin was in the system, but it hadn't been retrieved for this request. Its applicability to firmware 4.2 was represented in the graph; the supersedes relationship was not. The graph could supply the applies-to relationship once the orchestrator queried it, but in this request it hadn't.

**Many records, one answer.** A common issue has many past cases, resolved in different ways. Turning them into one recommendation means grouping the ones that are really the same issue and checking whether they agree. Disagreement is useful. Frequency isn't proof: a step can be common because it's habitual, not because it works.

Underneath all three is a contest for the step the user sees first. In this case, retrieval ranked candidates by how closely they matched the issue. That's how the 3.x bulletin won. The ranking that matters comes later, once applicability and policy have been checked: expected impact, risk and cost. A restart may take minutes and often work. A replacement costs parts, travel and downtime. The question isn't simply which step is most likely to work, but which is the most useful and proportionate next step for this situation.

Searching more sources doesn't fix this on its own. Retrieval, on its own, is designed to find information that looks relevant. It doesn't necessarily establish how candidates relate, which one replaced which, or which applies to the current situation. Microsoft's GraphRAG work makes a narrower but related point about retrieval: some questions need separate pieces of information connected through what they share.[^graphrag] And documentation and the field run on different clocks: manuals are revised occasionally, practice changes every week. The sources need to talk to each other.

## The missing connection: context graphs

The challenge isn't finding information that looks relevant. It's establishing what that information means in relation to everything else the system knows about this situation. That's the job I've come to rely on a context graph for.

The terms are still settling, so this is my working vocabulary rather than a formal definition. A **knowledge graph** holds entities and facts: what *should* be true. Google popularized the idea as "things, not strings".[^kg] In this article, I use **context graph** to mean a representation that connects documented knowledge with the context, decisions, actions and outcomes of specific situations. Foundation Capital brought the term into wider AI discussion in late 2025, framing it around *decision traces*.[^cg] In service, those are what technicians tried, in what order, and whether it worked.

<figure class="knowledge-and-traces" style="margin: 1.5rem 0;">
<div style="overflow-x:auto;max-width:100%;-webkit-overflow-scrolling:touch;">
<svg viewBox="0 0 760 330" role="img" aria-labelledby="kt-title kt-desc" style="width:100%;min-width:620px;max-width:760px;height:auto;display:block;margin:0 auto;font-family:inherit;">
  <title id="kt-title">Figure 2: what should be true, and what happened</title>
  <desc id="kt-desc">A synthetic graph around one issue, E17 after descaling on the X200. On the left, from documents: the manual chapter only mentions E17; bulletin SB-42 section 3 gives the fix for firmware 4.2 and later; bulletin SB-31 is for 3.x, and the relationship saying SB-42 supersedes it is expected but not yet verified. On the right, decision traces from the field: cases on 4.2 units were resolved by reset then recalibrate, and the outcome was fixed with no repeat visit. The field traces support SB-42 and contradict SB-31.</desc>
  <rect x="8" y="8" width="280" height="276" rx="14" fill="#d97706" fill-opacity="0.05" stroke="#d97706" stroke-opacity="0.4" stroke-dasharray="6 4"/>
  <rect x="472" y="8" width="280" height="276" rx="14" fill="#65a30d" fill-opacity="0.05" stroke="#65a30d" stroke-opacity="0.45" stroke-dasharray="6 4"/>
  <text x="148" y="304" font-size="11.5" font-weight="700" fill="#b45309" text-anchor="middle">KNOWLEDGE: what should be true (documents)</text>
  <text x="612" y="304" font-size="11.5" font-weight="700" fill="#4d7c0f" text-anchor="middle">DECISION TRACES: what happened (field)</text>
  <rect x="300" y="24" width="160" height="54" rx="12" fill="#8b5cf6" fill-opacity="0.16" stroke="#8b5cf6" stroke-width="2"/>
  <text x="380" y="46" font-size="12.5" font-weight="700" fill="currentColor" text-anchor="middle">Issue: E17</text>
  <text x="380" y="64" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">after descaling · X200</text>
  <rect x="24" y="24" width="190" height="40" rx="10" fill="#d97706" fill-opacity="0.10" stroke="#d97706" stroke-width="1.3"/>
  <text x="36" y="49" font-size="11.5" fill="currentColor">Manual ch. 7</text>
  <rect x="24" y="118" width="210" height="48" rx="10" fill="#d97706" fill-opacity="0.16" stroke="#d97706" stroke-width="1.8"/>
  <text x="36" y="138" font-size="12" font-weight="700" fill="currentColor">SB-42 §3</text><text x="36" y="155" font-size="11" fill="currentColor" opacity="0.85">applies to firmware ≥ 4.2</text>
  <rect x="24" y="214" width="210" height="48" rx="10" fill="#94a3b8" fill-opacity="0.10" stroke="#94a3b8" stroke-width="1.3" stroke-dasharray="4 3"/>
  <text x="36" y="234" font-size="12" font-weight="700" fill="currentColor" opacity="0.7">SB-31 §2</text><text x="36" y="251" font-size="11" fill="currentColor" opacity="0.6">written for 3.x</text>
  <rect x="526" y="118" width="210" height="48" rx="10" fill="#65a30d" fill-opacity="0.14" stroke="#65a30d" stroke-width="1.8"/>
  <text x="538" y="138" font-size="12" font-weight="700" fill="currentColor">Field cases, 4.2 units</text><text x="538" y="155" font-size="11" fill="currentColor" opacity="0.85">reset → recalibrate</text>
  <rect x="526" y="214" width="210" height="48" rx="10" fill="#65a30d" fill-opacity="0.10" stroke="#65a30d" stroke-width="1.3"/>
  <text x="538" y="234" font-size="12" font-weight="700" fill="currentColor">Outcome</text><text x="538" y="251" font-size="11" fill="currentColor" opacity="0.85">fixed, no repeat visit</text>
  <g stroke-width="1.6" fill="none">
    <path d="M300 44 H216" stroke="#b45309" stroke-opacity="0.8"/>
    <path d="M320 78 L200 116" stroke="#b45309" stroke-opacity="0.8"/>
    <path d="M129 166 V212" stroke="#dc2626" stroke-dasharray="4 3"/>
    <path d="M440 78 L560 116" stroke="#4d7c0f" stroke-opacity="0.8"/>
    <path d="M631 166 V212" stroke="#4d7c0f" stroke-opacity="0.8"/>
    <path d="M526 142 H238" stroke="#059669" stroke-width="2"/>
    <path d="M528 158 L238 232" stroke="#ea580c" stroke-width="1.8" stroke-dasharray="6 3"/>
  </g>
  <g fill-opacity="0.85"><path d="M216 44 l8 -4 v8 z" fill="#b45309"/><path d="M200 116 l9 -1 l-4 7 z" fill="#b45309"/><path d="M560 116 l-9 -1 l4 7 z" fill="#4d7c0f"/><path d="M631 212 l-4 -8 h8 z" fill="#4d7c0f"/><path d="M238 142 l8 -4 v8 z" fill="#059669"/><path d="M238 232 l9 -1 l-5 7 z" fill="#ea580c"/></g>
  <g font-size="10.5" font-style="italic">
    <text x="258" y="38" fill="#b45309" text-anchor="middle">mentions</text>
    <text x="262" y="114" fill="#b45309">gives the fix</text>
    <text x="138" y="186" fill="#dc2626" font-size="10">expected relationship:</text><text x="138" y="200" fill="#dc2626" font-size="10">supersedes, not yet verified</text>
    <text x="474" y="116" fill="#4d7c0f">resolved by</text>
    <text x="640" y="194" fill="#4d7c0f">led to</text>
    <text x="382" y="136" fill="#059669" font-weight="700" text-anchor="middle">supports</text>
    <text x="420" y="204" fill="#ea580c" font-weight="700" text-anchor="middle">contradicts</text>
  </g>
  <text x="380" y="324" font-size="10.5" font-style="italic" fill="currentColor" text-anchor="middle" opacity="0.75">Synthetic example: every code, document and case is invented.</text>
</svg>
</div>
<figcaption style="text-align:center;font-size:.9rem;opacity:.8;">Figure 2: The knowledge says what should be true. The traces say what happened. Checking one against the other is the point.</figcaption>
</figure>

Figure 2 is the graph as it stood when E17 failed. The relationship between SB-42 and firmware 4.2 was established. The relationship saying SB-42 superseded SB-31 was expected but unresolved, so it stays visible as missing evidence rather than being silently inferred.

But having a relationship in the graph doesn't mean the orchestrator has assembled it into the decision context. The applies-to relationship existed; the orchestrator simply hadn't used the firmware as a constraint when evaluating the candidates. Having context represented somewhere isn't the same as having it available to a particular decision.

Neither side should automatically override the other. They're different kinds of evidence. When independent, trustworthy sources agree and their applicability is established, confidence increases. When they disagree, as SB-31 and the 4.2 field cases do, you've found something worth investigating. The document may be outdated, the field may have developed a better practice, or the two may be describing different situations. The graph exposes the conflict. Validation logic still has to resolve it.

### Start from the questions, not the sources

My first attempt started with the sources: ingest everything and connect whatever looked related. It was a useful experiment, but it could tell me that two documents mentioned E17, not which one to follow.

What works better is starting from the questions an answer has to get right, and asking what the graph needs to hold for each: which version a fix applies to, which document supersedes which, what was tried and whether it worked. Every relationship should also record where it came from, how sure we are, and who can correct it. When the evidence isn't clear, it stays "unknown". None of this needs a graph database; relational tables, metadata or events can carry the same ideas. How to build it reliably is the subject of Part 3.

A context graph moves an agent from finding related information to evaluating connected evidence. What it can't do is decide what to do with it. That's the orchestrator's job.

## The orchestrator

Back to Figure 1: the orchestrator owns the first and last boxes, and consults connected context in between. The orchestrator decides; the graph informs.

Routers, reason-act loops, deterministic workflows, handoffs and supervisors are often presented as competing architectures. In practice they compose.[^agents] Frameworks use "orchestrator" differently, so I'll define it by responsibility: it coordinates dynamic, dependent work, holding what's unresolved, evaluating what comes back, replanning, and deciding when the task is done.

Here's the same E17 request after the fix (how the graph got there comes later), with the orchestrator's responsibilities in bold:

1. A router sends the troubleshooting request to the orchestrator.
2. **Resolve and decide what to fetch.** It identifies the issue and the unit. The graph shows that firmware decides which fixes apply, so the firmware becomes a required part of the decision context.
3. **Fetch.** A short reason-act loop[^react] reads the firmware from the asset record while candidate sources come back in parallel. Access limits apply from the start; applicability can only be checked once the firmware is known.
4. **Evaluate applicability before selecting a bulletin.** With firmware 4.2 in the decision context, SB-31 is ruled out and SB-42 applies. The graph now also records, confirmed by its owner, that SB-42 supersedes SB-31. Field history on 4.2 units supports reset and recalibration.
5. **Decide what's next.** Check the steps against policy, then rank what's left by expected impact, risk and cost.
6. **Delegate.** A deterministic workflow runs the approved reset and recalibration. The replacement goes to a person, because it's outside the agent's authority.
7. **Verify.** Record what was done and whether it worked. That outcome becomes one more trace in the graph.

It isn't a pipeline: any result can send it back to fetch more. The rule I hold to: **assemble context for the decision being made, not from whichever documents are easiest to retrieve.** Doing that means keeping task state: what's known, what's missing, which sources apply, and what each capability returned. That observable record, not the model's private reasoning, is what makes the system debuggable later.

### Do you always need one?

No.

| Situation | What I'd build |
|---|---|
| One question, answered by one retrieval | Model plus retrieval |
| A few tools to choose between | A tool-calling agent |
| Clearly different kinds of request | A router |
| A fixed sequence of steps | A deterministic workflow |
| Several dependent tasks, evidence checks and actions | An orchestrator |

Below the last row, a fixed workflow is usually the better engineering choice. Complexity isn't quality.

## Making the decision

The decision lives in step 4 of that walkthrough. Figure 3 shows four questions an agent should establish before it commits to an answer or action.

<figure class="four-questions" style="margin: 1.5rem 0;">
<div style="overflow-x:auto;max-width:100%;-webkit-overflow-scrolling:touch;">
<svg viewBox="0 0 760 360" role="img" aria-labelledby="fq-title fq-desc" style="width:100%;min-width:620px;max-width:760px;height:auto;display:block;margin:0 auto;font-family:inherit;">
  <title id="fq-title">Figure 3: four questions an answer has to survive, checked against E17</title>
  <desc id="fq-desc">Four rows. What is this situation actually about: checked against service history and the asset record; E17 after descaling on an X200 with firmware 4.2, understood correctly. Which information applies here: checked against documents and how they relate; SB-42 applies to 4.2 and SB-31 is for 3.x, but the 3.x bulletin was used. Does the evidence support the proposed action: checked against decision traces and past outcomes, with policy checked before acting; field cases on 4.2 showing reset then recalibrate works were available but not evaluated, and the answer went straight to replace. What happened after the recommendation: checked against the case outcome; here no action was taken and the technician flagged the answer.</desc>
  <g font-size="12" font-weight="700" fill="currentColor" opacity="0.75"><text x="12" y="26">THE QUESTION</text><text x="262" y="26">EVIDENCE TO CHECK</text><text x="517" y="26">IN E17 (synthetic)</text></g>
  <rect x="10" y="40" width="236" height="58" rx="10" fill="#64748b" fill-opacity="0.10" stroke="#64748b" stroke-width="1.4"/>
  <text x="22" y="59" font-size="12" font-weight="700" fill="currentColor" opacity="0.6">1</text>
  <text x="38" y="65" font-size="12.5" font-weight="700" fill="currentColor">What is this situation</text><text x="38" y="83" font-size="12.5" font-weight="700" fill="currentColor">actually about?</text>
  <path d="M247 69 H258" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
  <rect x="260" y="40" width="240" height="58" rx="10" fill="#d97706" fill-opacity="0.09" stroke="#d97706" stroke-opacity="0.8" stroke-width="1.3"/>
  <text x="272" y="62" font-size="11.5" fill="currentColor">service history,</text><text x="272" y="78" font-size="11.5" fill="currentColor">asset record</text>
  <path d="M501 69 H509" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/><path d="M514 69 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.5"/>
  <rect x="515" y="40" width="235" height="58" rx="10" fill="#8b5cf6" fill-opacity="0.12" stroke="#8b5cf6" stroke-width="1.3"/>
  <text x="527" y="57" font-size="11.5" font-weight="700" fill="currentColor">E17 after descaling</text><text x="527" y="72" font-size="11" fill="currentColor" opacity="0.85">X200 · firmware 4.2</text>
  <text x="527" y="89" font-size="11" font-weight="700" fill="#059669">✓ understood</text>
  <rect x="10" y="112" width="236" height="58" rx="10" fill="#64748b" fill-opacity="0.10" stroke="#64748b" stroke-width="1.4"/>
  <text x="22" y="131" font-size="12" font-weight="700" fill="currentColor" opacity="0.6">2</text>
  <text x="38" y="137" font-size="12.5" font-weight="700" fill="currentColor">Which information</text><text x="38" y="155" font-size="12.5" font-weight="700" fill="currentColor">applies here?</text>
  <path d="M247 141 H258" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
  <rect x="260" y="112" width="240" height="58" rx="10" fill="#d97706" fill-opacity="0.09" stroke="#d97706" stroke-opacity="0.8" stroke-width="1.3"/>
  <text x="272" y="134" font-size="11.5" fill="currentColor">documents, and how they</text><text x="272" y="150" font-size="11.5" fill="currentColor">relate: applies to, supersedes</text>
  <path d="M501 141 H509" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/><path d="M514 141 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.5"/>
  <rect x="515" y="112" width="235" height="58" rx="10" fill="#8b5cf6" fill-opacity="0.12" stroke="#dc2626" stroke-width="2"/>
  <text x="527" y="129" font-size="11.5" font-weight="700" fill="currentColor">SB-42 applies to 4.2</text><text x="527" y="144" font-size="11" fill="currentColor" opacity="0.85">SB-31 is for 3.x</text>
  <text x="527" y="161" font-size="11" font-weight="700" fill="#dc2626">✗ 3.x bulletin used</text>
  <rect x="10" y="184" width="236" height="58" rx="10" fill="#64748b" fill-opacity="0.10" stroke="#64748b" stroke-width="1.4"/>
  <text x="22" y="203" font-size="12" font-weight="700" fill="currentColor" opacity="0.6">3</text>
  <text x="38" y="209" font-size="12.5" font-weight="700" fill="currentColor">Does the evidence support</text><text x="38" y="227" font-size="12.5" font-weight="700" fill="currentColor">the proposed action?</text>
  <path d="M247 213 H258" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
  <rect x="260" y="184" width="240" height="58" rx="10" fill="#d97706" fill-opacity="0.09" stroke="#d97706" stroke-opacity="0.8" stroke-width="1.3"/>
  <text x="272" y="206" font-size="11.5" fill="currentColor">decision traces,</text><text x="272" y="222" font-size="11.5" fill="currentColor">past outcomes</text>
  <text x="272" y="236" font-size="10" font-style="italic" fill="currentColor" opacity="0.55">policy is checked before acting</text>
  <path d="M501 213 H509" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/><path d="M514 213 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.5"/>
  <rect x="515" y="184" width="235" height="58" rx="10" fill="#8b5cf6" fill-opacity="0.12" stroke="#dc2626" stroke-width="2"/>
  <text x="527" y="201" font-size="11.5" font-weight="700" fill="currentColor">4.2 field cases:</text><text x="527" y="216" font-size="11" fill="currentColor" opacity="0.85">reset → recalibrate works</text>
  <text x="527" y="233" font-size="11" font-weight="700" fill="#dc2626">✗ not evaluated; went to replace</text>
  <rect x="10" y="256" width="236" height="58" rx="10" fill="#64748b" fill-opacity="0.10" stroke="#64748b" stroke-width="1.4"/>
  <text x="22" y="275" font-size="12" font-weight="700" fill="currentColor" opacity="0.6">4</text>
  <text x="38" y="281" font-size="12.5" font-weight="700" fill="currentColor">What happened after</text><text x="38" y="299" font-size="12.5" font-weight="700" fill="currentColor">the recommendation?</text>
  <path d="M247 285 H258" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
  <rect x="260" y="256" width="240" height="58" rx="10" fill="#d97706" fill-opacity="0.09" stroke="#d97706" stroke-opacity="0.8" stroke-width="1.3"/>
  <text x="272" y="289" font-size="11.5" fill="currentColor">case outcome</text>
  <path d="M501 285 H509" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/><path d="M514 285 l-7 -4 v8 z" fill="currentColor" fill-opacity="0.5"/>
  <rect x="515" y="256" width="235" height="58" rx="10" fill="#8b5cf6" fill-opacity="0.12" stroke="#8b5cf6" stroke-width="1.3"/>
  <text x="527" y="273" font-size="11.5" font-weight="700" fill="currentColor">No action taken</text><text x="527" y="288" font-size="11" fill="currentColor" opacity="0.85">flagged by the technician</text>
  <text x="527" y="305" font-size="11" font-weight="700" fill="#64748b">– nothing to verify yet</text>
  <text x="380" y="352" font-size="10.5" font-style="italic" fill="currentColor" text-anchor="middle" opacity="0.75">Synthetic example: every code, document and case is invented.</text>
</svg>
</div>
<figcaption style="text-align:center;font-size:.9rem;opacity:.8;">Figure 3: Four questions an answer has to survive, checked against E17. It passed the first, failed the next two, and had no action outcome to verify.</figcaption>
</figure>

E17 passed the first, failed the next two, and had no action outcome to verify. The next layer is evaluating the evidence behind applicability and action selection. Here's what those checks would have found for the 3.x bulletin, with the graph as it stood at the time:

| Check | Asks | For the 3.x bulletin in E17 |
|---|---|---|
| Identity | Same product, component, issue? | Same fault, same model ✓ |
| Applicability | Does it apply to this situation? | Written for 3.x; the unit runs 4.2 ✗ |
| Temporal validity | Was it current at the time? | Unknown: nothing recorded the supersedes link ? |
| Authority | Authoritative for this question? | Official, but for another version ✗ |
| Corroboration | Do outcomes support it? | Fixes on 4.2 units went a different way ✗ |
| Conflict | Can any disagreement be explained? | Yes: by the version ✓ |
| Completeness | Enough evidence to conclude? | Enough to reject it on applicability alone ✓ |

Temporal validity is marked unknown, not superseded. At the time, nothing recorded that relationship, and a check shouldn't infer it. Applicability alone was enough to reject the bulletin, but only once the firmware was part of the decision context. Without explicit relationships, these checks scatter across business logic and hard-coded rules, or fall to the model, which will reasonably accept a well-written bulletin. A graph is one way to make them inspectable.

Completeness is the check people skip, and it's how a system knows when to stop. When the evidence isn't enough (an "unknown" relationship, an unexplained conflict, a version nobody knows), the right move is to fetch more, ask, or hand off. Not to answer anyway. The model still writes the answer; it no longer decides alone what's true.

### When it still goes wrong

Even with these checks, things will go wrong. The important question then is where to investigate. From the user's side, every failure looks the same: one confident, wrong answer. The principle I work by: **find which question failed, which source or capability was responsible, and where the fix belongs, before changing the model.** This is the order I investigate in:

| Step | Ask | Failure area | Look at |
|---|---|---|---|
| 1. Trace | Which entity, questions and sources? What did each step return? | Diagnostic | The execution trace |
| 2. Availability | Did the information exist, and reach downstream? | Availability | Sources, ingestion |
| 3. Retrieval | Was the right source retrieved and ranked high enough? | Retrieval | Search, ranking |
| 4. Relationships | Were version, applicability and supersedes right? | Relationship | Context graph, source owner |
| 5. Orchestration | Were constraints enforced and checks run? | Orchestration | Orchestration logic |
| 6. Execution | Did the action really succeed? | Execution | The tool and its contract |
| 7. Verification | Was the outcome recorded? | Verification | Outcome recording |
| 8. Model | Given applicable evidence, was it read correctly? | Reasoning | Model, prompt, task design |

The failure types aren't interchangeable. Not retrieved is retrieval. Retrieved, but nothing records that it supersedes the old one, is a relationship failure. Retrieved, applicable and still misread is reasoning. Three fixes, three owners. Complex documents, with long tables or scanned pages, can also lose content quietly at ingestion and surface much later looking like a retrieval problem.

Back to the meeting. The 4.2 bulletin had been ingested all along, so the first theory was wrong. E17 exposed a relationship gap (nothing recorded that SB-42 superseded SB-31) and an orchestration failure (the firmware constraint wasn't applied, and the available field history wasn't evaluated). The model followed the evidence it retrieved; the system never evaluated that evidence against the full context of the situation. A stronger model might have noticed the mismatch, but I wouldn't build a system that depends on it.

The fix was four changes in four places. The firmware became a constraint in orchestration. The documentation team confirmed that SB-42 supersedes SB-31, so the relationship moved from unknown to established. *E17, firmware 4.2* became a test case that must return the 4.2 bulletin first. And that test now runs on every change from every team that could affect it. No stronger model, and no new line in the prompt.

One habit came out of this: **a growing prompt is a signal.** When it fills up with "always check the firmware", that knowledge belongs in the graph, the sources or the procedures, where its owner can maintain it. I'd only change the model when the information is available, reaching it, correctly connected, and the failure still repeats. And I'd keep knowledge that changes out of the weights, or every model upgrade becomes a knowledge migration.

## What this means architecturally

Those four fixes touched three teams, which is normal: every source behind an answer belongs to someone. What's helped me is separating **end-to-end ownership** (the agent team: outcome, orchestration, observability) from **domain ownership** (the teams behind each source: accuracy, freshness, policies, tools). The documentation team owns the bulletin; the search team owns whether it comes back. The agent team owns finding out which one failed, and the graph helps, because every relationship records where it came from and who maintains it. What the agent team shouldn't become is the place every failure lands. Part 5 covers how teams keep this working, and Part 6 how the system learns from their decisions.

If I were starting, I'd list the questions an answer needs to get right, identify every source behind them, and compare what the field does with what the documentation says. I'd start with a router or fixed workflow unless the work genuinely needs orchestration. And when something fails, I'd follow the evidence before changing the model.

Three things I'd want you to take from this part:

1. **Retrieval is not understanding.** Finding relevant information doesn't establish that it applies.
2. **Context is connected evidence.** Documentation and decision traces need to be related, validated and kept in context.
3. **Orchestration is about decisions.** The orchestrator decides what information is needed, whether the evidence is sufficient, and what should happen next.

## Next

This part was about why connected context matters and how an orchestrator uses it. In Part 3, I'll go deeper into how to make that context trustworthy: resolving entities, building relationships, tracking versions, and telling a document that mentions a problem from one that fixes it.

*How do you decide when a system needs an orchestrator, and when a router or a fixed workflow is enough? I'd like to hear what's worked for you. You can find me on [LinkedIn](https://www.linkedin.com/in/abinaya-govindan-59088311a/).*

*Examples in this article are made up on purpose. Nothing here comes from customer or proprietary work.*

**References**

[^graphrag]: Microsoft Research (2024). *GraphRAG: Unlocking LLM discovery on narrative private data.* [microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data](https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/)
[^kg]: Google (2012). *Introducing the Knowledge Graph: things, not strings.* [blog.google/products/search/introducing-knowledge-graph-things-not](https://blog.google/products/search/introducing-knowledge-graph-things-not/)
[^cg]: Gupta, J. and Garg, A. (2025). *AI's trillion-dollar opportunity: Context graphs.* Foundation Capital. [foundationcapital.com/ideas/context-graphs-ais-trillion-dollar-opportunity](https://foundationcapital.com/ideas/context-graphs-ais-trillion-dollar-opportunity)
[^agents]: Anthropic (2024). *Building Effective AI Agents.* [anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
[^react]: Yao, S. et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR 2023. [arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629)
