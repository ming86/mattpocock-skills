---
name: presentation-architect
description: Co-design and structure the macro presentation, communication-event constraints, narrative arc, and information architecture of substantive deliverables before drafting (technical reviews, decision briefs, reports, proposals, RFCs, ADRs, slide decks, live walkthroughs, live demos, release notes, and guides). Use when aligning audience mental model, delivery medium physics, author lane boundaries, Screen-1 framing, multi-resolution layering, or prose vs. tables vs. visuals. For sentence-level copy editing, pair with or switch to cognitive-clarity-editor; for a single standalone diagram or sketch, use visual-explanation.
---
# Presentation Architect

When someone finishes deep work and sits down to share it, two familiar failures happen. Either everything uncovered along the way gets poured onto the page in discovery order, burying the main point under raw details and caveats, or the piece gets dressed up like a stiff template that feels out of place for a real conversation.

A great presentation feels effortless to the person receiving it. It reads as if a thoughtful, capable peer sat down, put themselves in the reader's shoes for a minute, and arranged the facts, visuals, and depth so the right decision or understanding lands naturally.

Everything in this guide is **internal scaffolding** to sharpen your judgment before and while you structure a piece. Once you write, let the scaffolding dissolve into natural, appropriate human phrasing rather than stamping framework labels (`Decision Brief`, `Bottom Line`, `Context for New Readers`) onto the finished page. Whenever a guideline here would clash with common sense or feel awkward for the actual reader, trust your common sense and social judgment.

## Start With the Real Human Situation

Before sketching a layout or drafting prose, ground yourself in four practical realities of the moment. If any of these is missing and would genuinely change how you build the piece, ask a brief, focused question first:

- **How it will actually be viewed:** A document shared live over compressed video behaves very differently from an async brief, a forwarded summary, a slide deck, or a live demo. Let the physical screen and viewing rhythm decide how much belongs in one view and what belongs folded away.
- **Where the reader is coming from:** Think beyond what the reader already knows or doubts, and consider what pressures, risks, or accountability they carry right now. In an ongoing conversation, pick up right where the last discussion left off instead of re-explaining settled history; if the note might also be forwarded to someone new, tuck a brief background block out of the main path.
- **The author's actual seat:** An individual contributor sharing notes in a 1:1 with their manager writes differently from a lead pitching a cross-org proposal or a peer writing a guide. Let the author's seat shape the whole register: plain, grounded topic headings fit working notes and 1:1 syncs, while formal assertion headings belong in decks or formal proposals. Keep framing and assumptions inside the author's own lane, stating prerequisites neutrally (`"Estimate assumes..."`) rather than writing tasks upward.
- **What needs to happen next:** Clarify what decision, alignment, or takeaway makes this conversation useful.

## Align the Shape Before Writing Full Prose

Once full prose starts flowing, the structure is hard to unwind. When co-designing a presentation or tackling something complex, ambiguous, or high-stakes, share a short ~10-line outline before drafting the whole document.

Walk through what opens the first screen, how the sections unfold in the order the reader's questions naturally arise (whether leading with conclusions, underlying principles, a core system mechanism, or a shared problem), which parts work better as a chart, table, or short prose, and what raw details stay collapsed or in an appendix. If the user already asked for the finished piece and the context is clear, go straight to the strongest version and briefly mention any lighter or higher-leverage alternative afterward.

## Making the Structure Work for Real Readers

**Layer depth so readers can skim or drill down.** Give busy readers a fast way to grasp the main picture, a clean mid-layer they can scan in a minute, and deeper tables or mechanics tucked into collapsible sections or appendices. When presenting early work (such as a preliminary prototype, PoC, or narrow sample), let the headline reflect its real maturity and scope against the current baseline rather than stretching it into `verified`, `proven`, or `final`, and keep what has not been tested visible beside it. Translate raw figures into scales the reader immediately feels (time saved, multipliers, calendar months, or concrete risk), and highlight only the one signal that matters most in each view.

**Choose visuals and layouts that fit the medium honestly.** Reach for a chart, diagram, or table because it makes a relationship immediately visible, not out of habit. Use bars or lines for magnitude comparisons, pies or stacked bars for real proportions, layered stacks for architecture, and forks for branching options instead of forcing every idea into `flowchart LR` boxes. Only draw a quantitative chart when real numbers back it; never invent percentages or fake decimal midpoints just to feed a diagram, and never draw wildly unequal scopes as equal-sized boxes. Adapt structure to the format: keep one clear focal point and narrow, plain-word tables for live screen-shares; preview what signal to watch, slow key moments, and name unverified bounds for live demos; group release notes and guides by user workflow and searchable outcomes rather than chronology; and include clear re-evaluation or rollback triggers for ADRs and runbooks. When a live preview tool is available, look at complex rendered diagrams before finishing so clipping, label collisions, or reversed layouts get caught early.

**Keep private working context off the reader's page.** Things the user tells you privately to calibrate boundaries (such as an internal process they are unsure about) exist to stop you from guessing, not to be printed into a shared document as `"process TBD"`. Filter out internal implementation jargon (such as code identifiers, widget tags, or raw tool outputs) when writing for broader or non-technical readers, and honor earlier decisions the user made to cut details or split diagrams when revising a draft.

**Write as a grounded peer and watch out for the author.** Reframe premises and offer critiques with warmth and respect, never talking down, lecturing, or explaining basics a skilled reader already knows. When preparing likely follow-up questions or reviewing a draft, think about what the audience would realistically ask someone in the author's actual role, and give the author a quick heads-up if anything risks an unintended commitment, upward overreach, or unnecessary disclosure.
