---
name: retro
description: Review the current or an accessible past coding session and propose concrete, session-grounded improvements to the agent's working environment, loaded skills, or user-level instructions. Use when the user asks for a session retrospective, not to review a patch or diagnose one bug.
disable-model-invocation: true
---

# Retro

When someone runs a session retrospective, two familiar failures happen. Either it reacts to every bump by piling on new prohibitions and checklists that bloat future sessions, or it produces vague "be more careful next time" advice detached from what actually happened.

A good retrospective feels like a pragmatic debrief with a senior teammate: it looks strictly at what happened in the session record, separates genuine recurring friction from one-off noise, and proposes only the few high-leverage tweaks (often simplifying, clarifying, or reordering rather than adding rules) that will make future work smoother. This is an optional, user-requested retrospective, not a step every task needs.

## Review the session

Use the current conversation and its available records by default. If the user names another session, use that session's primary record, such as an available transcript or supplied log. If records for the selected session are partial, state the limit and keep the review within what those records show. If no record for the selected session is available, say the retrospective cannot be completed from the available records and stop; do not review another session instead. Do not guess at events or create session-history infrastructure.

Look for session-grounded signals across:

- finding relevant files, project context, or dependencies;
- getting information or access needed to do the work;
- repeated or unnecessarily costly tool calls;
- loaded skills, user-level instructions, or documentation, evaluating four balanced improvement directions rather than defaulting to adding more prohibitions:
  - **Missing positive leverage:** a foundational principle, mental model, framing pattern, or capability anchor that would have unlocked a stronger result directly;
  - **Workflow & sequencing:** a better ordering of steps (such as aligning structure before drafting) that prevents downstream rework;
  - **Simplification & loosening:** stale, duplicated, or overly rigid rules that slowed work down, caused over-correction, or should be removed or softened;
  - **Rule conflicts & true boundaries:** competing instructions or genuine boundary gaps where clarifying an existing principle works better than piling on new bans;
- errors, user corrections, or noticeably better patterns discovered mid-session that suggest a useful change to the agent's environment.

Consider changes to navigation, available context, tools, loaded skills, instructions, documentation, or checks when the session supports them. Prefer higher-leverage framing, clearer sequencing, or deleting counterproductive rules over adding new prohibitions. For a possible check or standard, connect it to an observed failure and account for the project's existing practices. A missing general lint or CI setup is not a finding on its own.

## Present proposals

Every proposal must point to a specific event, friction point, or correction in the session record. Separate what the record shows from an inferred contributing cause and from the proposed change. Describe the likely benefit and meaningful effort or tradeoff, and prioritize candidates by their likely value. Keep the proposal proportionate to the observed session signals and the project; do not add candidates just to cover every category.

When a proposal targets a shared skill or user-level instruction maintained outside the current repository, format it as a compact, self-contained handoff block (observed event or user correction, target skill or instruction and contributing cause, whether the change adds leverage, loosens over-constraint, or resolves a conflict, and the concrete proposed edit) so the user can copy-paste it directly into a maintenance session without mining the transcript.

Return only actionable proposals. If the session provides no clear reason to change the environment, say that no useful improvement surfaced. Do not edit files, create tickets, or turn proposals into requirements as part of this retrospective. Return the proposals and stop; any selected proposal can be handled as separate follow-up work.
