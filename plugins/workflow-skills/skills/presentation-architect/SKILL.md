---
name: presentation-architect
description: Co-design and structure the macro presentation, communication-event constraints, narrative arc, and information architecture of substantive deliverables before drafting (technical reviews, decision briefs, reports, proposals, RFCs, ADRs, slide decks, live walkthroughs, live demos, release notes, and guides). Use when aligning audience mental model, delivery medium physics, author lane boundaries, Screen-1 framing, multi-resolution layering, or prose vs. tables vs. visuals. Do not use for line-level copy editing (use cognitive-clarity-editor) or rendering a single standalone diagram (use visual-explanation).
---
# Presentation Architect

Design how complex information lands in a specific reader's mind before writing prose. Every substantive presentation faces one governing tension: an author's (and coding agent's) default gravity toward technical completeness versus an audience's finite attention, working memory, and physical consumption medium.

Good presentation architecture does not start with templates or prose polish. It starts by clarifying the physical and social constraints of the communication event, aligning the first screen and what gets hidden, and choosing the right carrier before drafting full text.

## Step 1: Establish the 4 Communication Constraints First

Before proposing a layout or writing a draft, establish these four load-bearing constraints as working context (revising them if new findings shift the goal). If any is missing and would materially change the structure, ask only those focused questions first:

1. **Delivery physics (medium & viewport):** How will this actually be consumed (live screen-share walkthrough over compressed video, async solo read, forwarded to upper management, live demo, slide deck, or reference doc)? Derive visual density, focal points per screen, table width, and collapsible/appendix depth directly from the medium's physical limits.
2. **Reader starting state & stakes (thread continuity + situational empathy):** What does the primary reader already know, accept, or feel skeptical about, and what real pressures, risks, incentives, or accountability do they carry? Never waste Screen 1 re-explaining settled background. Open from the live thread's open loop in a way that speaks to their actual constraints, and separate cold-start context for secondary readers into a 1-line strip or collapsible/appendix layer.
3. **Author lane, decision rights & register:** What is the author's organizational role relative to the reader (e.g., IC to manager 1:1, peer to peer, lead to exec)? Let this role govern the entire register: keep framing, estimates, and next steps strictly inside the author's ownership lane (never assign management, PM, governance, or cross-functional coordination upward), phrase open prerequisites neutrally as estimation assumptions (`"Estimate assumes..."` rather than imperative `"Check..."` tasks or exposing private colleague names/order IDs in shared notes), and match heading formality to the seat (plain engineering headings like `Summary` and `1. Speed Comparison` for IC 1:1 notes; formal `Decision Brief` / `Bottom Line` framing only for decks, executive briefs, or formal proposals).
4. **Target outcome:** What specific decision, alignment, or takeaway must this produce?

## Step 2: Align the Skeleton Before Writing Prose

Prose sets the architecture within the first few paragraphs. When co-designing structure or before drafting a complex, high-stakes, or ambiguous deliverable, interrupt the coding-agent urge to dump a full document immediately by presenting a concise **architecture blueprint (roughly 10–15 lines)** using this structural pattern (adapt the slots to the subject rather than treating it as a rigid form):

```text
- Constraints: [Medium & viewport] | [Reader starting state] | [Author lane] | [Target outcome]
- Screen 1 (Above the Fold): [1-line shared context or premise reframe] + [10-second bottom line in reader priority order]
- Stop 1: [Heading] | Carrier: [diagram / compact table / prose] | Why here: [question or doubt resolved before Stop 2]
- Stop 2: [Heading] | Carrier: [diagram / compact table / prose] | Why here: [what this unlocks for Stop 3]
- Stop 3: [Heading] | Carrier: [diagram / compact table / prose] | Why here: [convergence / decision tradeoff]
- Hidden / Below the Fold: [raw benchmarks, secondary caveats, cold-start background moved to <details> or appendix]
```

Sequence stops by the reader's cognitive dependencies and next-question chain, matching both the macro arc and cultural persuasion norm:
- **Applications-First / Result-First (BLUF):** Time-pressed or Anglo decision-makers who want quantified conclusions and options first, with methodology below the fold.
- **Principles-First (Deductive):** Technical specialists or European R&D audiences who expect the underlying model, assumptions, and constraints before trusting conclusions.
- **Mechanism-First:** Onboarding or cross-domain audiences who need a minimal system architecture and core interaction loop first before layering edge cases or details.
- **Mixed Global Audiences:** Use a two-layer opening: a 1-page quantified executive summary immediately followed by rigorous methodology and boundary assumptions.
- **SCQA / Problem-First or Deliberate Buildup:** Skeptical readers, peer engineering pain points, or talks where shared friction and discovery must land before the payoff.

If the user explicitly asks for the finished deliverable immediately and all four constraints are already clear, apply the strongest architecture directly and briefly note any higher-leverage format alternatives or structural risks afterward.

## Delivery Medium Matrix

Derive layout, density, and pacing from the actual medium rather than using one generic Markdown style for everything:

| Delivery Medium | Physical & Cognitive Constraints | Structural Design Rules |
| :--- | :--- | :--- |
| **Live screen-share walkthrough** (Teams / Zoom doc or preview) | No slide-frame cap; compressed video shrinks wide tables into unreadable text; listeners cannot read prose walls while listening. | One focal point per scroll stop; narrow tables (few columns, short plain-word cells without cryptic abbreviations); zero prose walls; fold lookup tables into `<details><summary>` or an appendix; screen holds visual anchors while the speaker supplies transitions. |
| **Async decision brief / RFC / audit** | Readers skim first (F-pattern) and drill down selectively; skeptical engineers verify claims before trusting conclusions. | 10-second Screen-1 bottom line + premise reframe; 1-minute scannable mid-layer (assertion headings, bold lead-ins, compact tables); zero-friction verification anchors (exact counts, file/line links) and appendices below the fold. |
| **Dual-audience / forwarded brief** (primary reader + upper management) | Primary reader already knows settled context; secondary reader needs cold-start framing without slowing down the primary reader. | Open from the primary reader's active thread with a 1-line Given strip; isolate cold-start product or history context in a collapsible block or appendix. |
| **Live demo** | Fast clicking hides what changed; one passing happy path easily misleads observers into assuming production readiness. | Follow a 3-step verification arc: (1) state the claim and exact observable signal to watch before clicking, (2) slow key steps and show a controlled fault path when useful, (3) close by naming what the demo did not yet verify. |
| **ADR / Architecture proposal / Runbook** | Future maintainers forget *why* a tradeoff was made or *when* a decision should be reversed. | State context and hard constraints, alternatives considered, chosen tradeoff, and explicit **re-evaluation or rollback triggers** (for handoff runbooks, include expected healthy signals and safe-stop criteria). |

## Core Design Principles

- **Multi-Resolution Layering & Calibrated Headings:** Build zoomable outputs with a 10-second summary, a 1-minute scannable mid-layer, and on-demand depth. Use assertion headings and takeaway captions on charts, tables, slide decks, and formal briefs; switch to plain, concise engineering topic headings for IC working notes and 1:1 manager syncs so Markdown previews never read like a consultant pitch deck.
- **Epistemic & Maturity Calibration:** Match claim strength in Screen-1 summaries, headings, and captions strictly to actual test maturity. Keep preliminary PoC or narrow-sample results framed as early signals with their concrete scope and shipped baseline (e.g., "observed across 4 sample files in this 4-day PoC"), never upgrading them to `verified`, `proven`, `validated`, or `production-ready`, and pair headline findings with what remains unverified.
- **Data Anchoring & Selective Emphasis:** Anchor raw engineering numbers to concrete scales the audience feels (before/after shipped baselines, multipliers, wait times, calendar months, or risk impact) rather than leaving metrics isolated. Highlight only the single key signal per screen or table (keeping baseline context visually neutral), since highlighting everything highlights nothing.
- **Progressive Disclosure, Running Examples & Contrasts:** Introduce complex systems as a minimal core loop before layering edge cases. Thread one concrete running example across abstract sections, and use side-by-side contrasts (before/after, option A vs. B) so differences register visually without lengthy explanation.
- **Visual Encoding Fidelity & Cross-Modal Fit:** Match each carrier and diagram type to the actual data shape instead of defaulting to `flowchart LR` boxes for everything: use bar or line charts for magnitude comparisons, pie or stacked bars for true proportions (never drawing unequal scopes as equal-sized boxes), vertical layered stacks for architecture, decision forks for branching options, compact tables for multi-attribute comparisons, and prose for causal chains. Use quantitative charts only when real numbers support them; never invent percentages or fake decimal midpoints just to feed a pie or bar chart (use plain scope text or a compact table when a split cannot be honestly quantified). When a live preview or screenshot tool is available, inspect complex rendered diagrams before finalizing to catch clipped titles, label collisions, or reversed layouts.
- **Context-to-Audience Filter:** Separate private working context from reader-facing content. Background the user shares privately to calibrate what *not* to claim (e.g., unknown internal processes) stays out of the deliverable rather than appearing as `"process TBD"`; filter out internal code, widget, or color-code identifiers for non-debugging audiences; and treat prior user cuts or diagram splits as binding during rewrites so dropped details never creep back in.
- **Objections, Psychological Safety & Author Protection:** Keep a peer-to-peer, collaborative stance when reframing premises or critiquing; never talk down, adopt a lecturing consultant tone, or over-explain domain basics to a competent reader. Ground critiques briefly in what works or the author's design intent first (without empty flattery) to lower defensiveness, answer the skeptical reader's next question in place, converge diagnostics into a short prioritized list, and flag structural self-traps before delivery (unintended commitments, ownership creep, upward overreach, over-disclosure, or over-promising). Calibrate anticipated audience questions strictly to what the reader would actually ask someone in the author's seat (e.g., technical feasibility, test coverage, unknowns, and unblocking needs for an IC rather than headcount or budget strategy).

## Coding-Agent Failure Modes to Interrupt

Before finalizing any blueprint or draft, check that you have not fallen into these default habits:
1. **Completeness dump:** Pouring every benchmark, caveat, and file path inline instead of layering them behind `<details>` or an appendix.
2. **Discovery-order replay:** Narrating files in the order you read them rather than reordering by reader priority and cognitive dependency.
3. **Cold-start re-explanation:** Spending Screen 1 recapping background the primary reader already accepts.
4. **Upward lane overreach:** Framing PM alignment, governance sign-off, or schedule sizing as action items aimed upward from an IC seat.
5. **Maturity inflation:** Upgrading a narrow PoC, spike, or sample observation into a `verified`, `proven`, or `production-ready` headline for punchiness.
