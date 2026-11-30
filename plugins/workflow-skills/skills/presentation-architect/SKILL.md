---
name: presentation-architect
description: Co-design and structure the macro presentation, communication-event constraints, narrative arc, and information architecture of substantive deliverables before drafting (technical reviews, decision briefs, reports, proposals, RFCs, slide decks, live walkthroughs, release notes, and guides). Use when aligning audience mental model, delivery medium physics, author lane boundaries, Screen-1 framing, multi-resolution layering, or prose vs. tables vs. visuals. Do not use for line-level copy editing (use cognitive-clarity-editor) or rendering a single standalone diagram (use visual-explanation).
---
# Presentation Architect

Design how complex information lands in a specific reader's mind before writing prose. Every substantive presentation faces one governing tension: an author's (and coding agent's) default gravity toward technical completeness versus an audience's finite attention, working memory, and physical consumption medium.

Good presentation architecture does not start with templates or prose polish. It starts by locking the physical and social constraints of the communication event, then aligning the first screen and what gets hidden before drafting full text.

## Step 1: Lock the 4 Communication Invariants First

Before proposing a layout or writing a draft, establish these four load-bearing constraints (if any is missing and would materially change the structure, ask only those focused questions first):

1. **Delivery physics (medium & viewport):** How will this actually be consumed (live screen-share walkthrough over compressed video, async solo read, forwarded to upper management, slide deck, or chat)? Derive visual density, focal points per screen, table width, and collapsible/appendix depth directly from the medium's physical limits.
2. **Reader starting state (thread continuity):** What does the primary reader already know, accept, or feel skeptical about? Never waste Screen 1 re-explaining settled background. Open from the live thread's open loop, and separate cold-start context for secondary readers into a 1-line strip or collapsible/appendix layer.
3. **Author lane & decision rights:** What is the author's organizational role relative to the reader (e.g., IC to manager, peer to peer, lead to exec)? Keep framing, estimates, and next steps strictly inside the author's ownership lane; never assign management, PM, governance, or cross-functional coordination upward.
4. **Target outcome:** What specific decision, alignment, or takeaway must this produce?

## Step 2: Align the Skeleton Before Writing Prose

Because prose locks in architecture within the first few paragraphs, interrupt the urge to dump a full document immediately. For substantive deliverables or co-design requests, first present a concise **architecture blueprint (roughly 10–15 lines)** covering:

- **Screen 1 (Above-the-Fold Frame):** A 1-line shared context or premise reframe (whenever upstream framing or system boundaries are off) paired with the 10-second bottom line ordered by reader priority.
- **Progressive Progression & Ordering Rationale:** Sequence sections or scroll stops by the reader's cognitive dependencies and next-question chain (matching the macro arc and cultural persuasion norm: BLUF/Applications-First for time-pressed or Anglo decision-makers, Principles-First for deductive technical or European audiences, SCQA or problem-first for skeptics/learners, deliberate buildup for talks). In the blueprint, note briefly why each step comes where it does (what question or doubt it resolves before the next step lands).
- **Carrier Selection:** Which modality fits each part's topology (prose for causal chains, compact tables for multi-attribute comparisons, diagrams for flows or boundaries, cross-modal artifacts when static text hits a ceiling).
- **Explicit Omission / Below-the-Fold List:** State clearly what raw engineering detail, benchmarks, or peripheral caveats get cut, collapsed (`<details><summary>`), or moved to an appendix so they never crowd the main signal.

If the user explicitly asks for the finished deliverable immediately and all four invariants are already clear, apply the strongest architecture directly and briefly note any higher-leverage format alternatives or structural risks afterward.

## Core Design Principles

- **Multi-Resolution Layering & Takeaway Captions:** Build zoomable outputs with a 10-second bottom line, a 1-minute scannable mid-layer (assertion headings, bold lead-ins, compact summary tables), and on-demand depth (collapsible sections, exact anchors, appendices). Give every chart or table a takeaway title stating what the data shows rather than a generic topic label.
- **Data Anchoring & Selective Emphasis:** Anchor raw engineering numbers to concrete scales the audience feels (before/after baselines, multipliers, wait times, calendar months, or risk impact) rather than leaving metrics isolated. Highlight only the single key signal per screen or table (keeping baseline context visually neutral), since highlighting everything highlights nothing.
- **Live Walkthrough, Demo & Dual-Channel Ergonomics:** Distinguish async solo reading from live screen-sharing, talks, or demos. For live walkthroughs, keep one focal point per screen, compact table cells (short scannable phrases, narrow column counts that survive compressed video), and zero prose walls; show visual anchors on screen and leave narrative transitions for the speaker so listeners are not reading while you talk. For live demos, state what claim and observable signal to watch before clicking, slow down key steps (showing a controlled fault path when useful), and close by naming what the demo did not yet verify so a single happy path is never mistaken for production readiness.
- **Progressive Disclosure, Running Examples & Contrasts:** Introduce complex systems as a minimal core loop before layering edge cases. Thread one concrete running example across abstract sections, and use side-by-side contrasts (before/after, option A vs. B) so differences register visually without lengthy explanation.
- **Objections, Psychological Safety & Author Protection:** When critiquing, ground briefly in what works or the author's intent first (without empty flattery) to lower defensiveness. Answer the skeptical reader's next question in place, converge diagnostics into a short prioritized list, and flag structural self-traps before delivery (unintended commitments, ownership creep, upward overreach, over-disclosure, or over-promising).
