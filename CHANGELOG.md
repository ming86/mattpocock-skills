# Changelog

## 0.2.86 - 2026-12-29

- Cherry-pick selective upstream guardrails adapted to this repository's conventions:
  - `domain-modeling`: qualify generic nouns (such as action, event, status, or type) with their owning concept when overloaded within the same context, leaving them bare across distinct contexts.
  - `tdd`: call out boundary mock drift directly in `SKILL.md` alongside internal-collaborator mocks.
  - `wayfinder`: keep research findings distinct from user decisions, and check `Not yet clear enough to decide` before concluding a map is done.
  - `research`: cite only URLs, files, or records actually opened or inspected in the current session.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.86`.

## 0.2.85 - 2026-12-28

- Replace repetitive AI phrasing (`load-bearing`, `The governing tension is ...`, `quietly`) with direct, plain diction across `cognitive-clarity-editor`, `decide-under-uncertainty`, `reason-from-first-principles`, `research`, `visual-explanation`, and `simplify-by-ablation`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.85`.

## 0.2.84 - 2026-12-13

- Generalize wording-weight routing guidance in `writing-agent-instructions` (`Make routing text do real work`): match emphasis and warning density to actual preference, use parallel neutral fit criteria for true peer options, and state genuine defaults directly instead of steering through loaded labels.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.84`.

## 0.2.83 - 2026-12-12

- Add neutral, parallel-register guidance for peer options in `writing-agent-instructions` (`Make routing text do real work`): describe competing models, tools, or approaches with comparable capability-fit criteria, objective tradeoffs, and neutral operational requirements rather than stacking asymmetric warnings or unqualified halos that cause risk-averse agents to avoid valid options.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.83`.

## 0.2.82 - 2026-12-11

- Selectively adapt recent upstream refinements across `domain-modeling` (ADR handling when decisions change, bolding related terms in `CONTEXT.md` definitions), `handoff` (date stamp and live-state verification prompt), `implement` (read relevant parent spec/design sections alongside referenced tickets), `implementation-review` (include staged, unstaged, and untracked files for worktree reviews), `grilling` (avoid closing with checkable decision-affecting facts left as unverified assumptions), and `to-tickets` (include parent issue title alongside reference in `Context`).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.82`.

## 0.2.81 - 2026-12-11

- Refine colleague-style opening guidance in `writing-agent-instructions` and `creating-agent-skills` to emphasize context, intent, cause-and-effect, and relevant resources so capable agents can exercise judgment, calling out default failure modes or tradeoffs only where models genuinely drift rather than treating them as a mandatory opening formula.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.81`.

## 0.2.80 - 2026-12-10

- Refine `decide-under-uncertainty` to ground timelines and probabilities in outside-view base rates and strip away anchoring or gain/loss framing from existing quotes or defaults before comparing options.
- Refine `tdd` (`SKILL.md` and `mocking.md`) to require grounding external stubs, mocks, and fakes in real interface definitions, schemas, or specifications rather than memory, and to flag flaky order-dependent tests caused by shared mutable state or ambient system clocks.
- Refine `research` to watch for circular reporting (secondary posts repeating the same unverified claim) and narrative fluency when evaluating source support.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.80`.

## 0.2.79 - 2026-12-10

- Refine `cognitive-clarity-editor` (`Sound like an empathetic, grounded peer`) to preserve natural interpersonal softening when raising sensitive topics or disagreements (such as leading from your own observation or concern and leaving room for unseen context) while avoiding self-deprecation or formulaic `"great idea, but..."` pivots.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.79`.

## 0.2.78 - 2026-12-10

- Refine `cognitive-clarity-editor` to anchor lean-scope rationale on decision sequence and realistic sizing rather than upbeat delivery promises, acknowledge why older approvals made sense under their original scope before explaining new requirements, put scope exclusions up front on their own clear line, and verify exact on-screen/help UI labels instead of reusing internal planning shorthand.
- Refine `presentation-architect` to make interactive decision or question blocks self-contained for readers who skip preambles or paste questions into chat, avoid upfront laundry-list cut disclaimers, and separate clean forwardable scope sheets from private call guides.
- Refine `to-questionnaire` and `workflow-guide` to cover stakeholder scope and priority alignment, pair open-discovery neutrality with lean baseline framing for alignment prone to wish-list creep, front-load exclusions outside selectable checkboxes, use relay-safe event/artifact phrasing for intermediary readers, and separate short context stems from scannable choices.
- Refine `visual-explanation` to clarify visible differences, scope limits, and composite views versus secondary settings dialogs in captions when reusing broader or legacy product screenshots.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.78`.

## 0.2.77 - 2026-12-07

- Distinguish multi-turn everyday messaging from one-turn workplace updates in `cognitive-clarity-editor` (`Adapting to the Medium and Collaborating`): for back-and-forth chats, follow-ups, and nudges, design for easy turn-taking by anticipating how the other person will read and reply, leaving a graceful face-saving off-ramp, and tossing a low-friction ball instead of forcing one-shot completeness.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.77`.

## 0.2.76 - 2026-12-06

- Add a stage-appropriate disclosure principle to `cognitive-clarity-editor` (`Separate private working context from reader-facing prose`): for external or first-contact outreach (vendors, contractors, or unfamiliar counterparts), disclose only what is needed for the current step rather than handing over private context, security details, leverage, or price anchors upfront.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.76`.

## 0.2.75 - 2026-12-04

- Add a concise colleague-style opening to `retro/SKILL.md` framing the two common retrospective failure modes (piling on reactive prohibitions vs. vague advice) and what a pragmatic, high-leverage debrief feels like before evaluating session signals.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.75`.

## 0.2.74 - 2026-12-04

- Clarify colleague-style opening framing in `writing-agent-instructions` and `creating-agent-skills`: open judgment, editorial, and open-ended skills with one or two short paragraphs establishing what good feels like, common failure modes to resist, and governing tradeoffs before listing guidance, while letting procedural skills move quickly into clear steps after a brief upfront rationale.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.74`.

## 0.2.73 - 2026-12-04

- Rewrite `creating-agent-skills/SKILL.md` (20.6 KB -> 6.9 KB) for cross-harness use across Codex, Claude Code, GitHub Copilot, and Antigravity while preserving all Codex tooling (`scripts/init_skill.py`, `scripts/generate_openai_yaml.py`, `scripts/quick_validate.py`, `references/openai_yaml.md`, and `agents/openai.yaml`): remove textbook filler and repetitive toy examples, add the three-regime decision check (zero-skill divergence vs. judgment/editorial vs. procedural/local-context), conditional `references/` pointers, real-task extraction, and with-skill vs. no-skill baseline validation.
- Fix three bugs in `creating-agent-skills/scripts/quick_validate.py`: allow the Agent Skills `compatibility` frontmatter field (max 500 chars), reject empty or whitespace-only `name` and `description` values, and read `SKILL.md` explicitly with `encoding="utf-8"`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.73`.

## 0.2.72 - 2026-12-03

- Update `writing-agent-instructions` with zero-skill creative divergence guidance (knowing when unconstrained multi-option generation outperforms a template skill), positive sibling-skill routing over blunt `Do not use` bans, and guards against literal over-compliance and scaffolding leakage (explicit internal-scaffolding framing, common-sense override, and calm natural prose register).
- Update `creating-agent-skills` to check whether a skill is needed before wrapping open-ended creative divergence, and to match writing style to skill type (concise imperatives for procedural workflows vs. calm natural prose for judgment/editorial skills).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.72`.

## 0.2.71 - 2026-12-03

- Rewrite `presentation-architect` (12.5 KB -> 7.0 KB) and `cognitive-clarity-editor` (15.2 KB -> 6.7 KB) in calm, breathing, judgment-first prose inspired by the knowledge-base editorial charter: add an explicit common-sense and human-EQ override, clearly frame lenses as behind-the-scenes internal scaffolding rather than page labels, generalize framing across all listed deliverable types (including release notes and guides), and replace negative routing phrasing with positive routing guidance.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.71`.

## 0.2.70 - 2026-12-02

- Add a `Context-to-Audience Filter` to `presentation-architect` and `cognitive-clarity-editor` so private author-to-agent calibration notes never leak into audience-facing prose (`"process TBD"`), internal code/widget/color identifiers are filtered for non-debugging audiences, and prior user cuts or diagram splits stay binding during rewrites.
- Guard against chart-driven fabrication in `presentation-architect` and `visual-explanation` (never inventing percentages or fake decimal midpoints just to feed a pie or bar chart).
- Calibrate literal rule over-compliance in `cognitive-clarity-editor` and `presentation-architect`: state `Preliminary Estimate` and uncertainty cleanly once at the intro/section/header level rather than nervously repeating `Est.` in every cell or double-hedging, and keep table cells short without cryptic abbreviations or undefined acronyms.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.70`.

## 0.2.69 - 2026-12-02

- Elevate `Author lane, decision rights & register` in `presentation-architect` into a document-wide register dial (plain engineering headings for IC 1:1 notes vs. formal `Decision Brief` / assertion headings for decks/exec briefs, neutral `"Estimate assumes..."` phrasing over imperative `"Check..."` tasks, and role-matched anticipated audience questions), and add data-shape diagram matching, visual proportion fidelity, and live rendered-preview verification.
- Strengthen `cognitive-clarity-editor` to preserve load-bearing technical anchors under compression (default shipped baseline, measurement conditions, `Preliminary Estimate` labels, partial-scope bounds) and prefer team-native everyday vocabulary over imported Agile, consultant, or legalistic jargon.
- Add visual proportion fidelity (never drawing unequal scopes like ~5% PoC vs. ~95% unbuilt product as equal-sized `flowchart LR` boxes) and live rendered-diagram inspection to `visual-explanation`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.69`.

## 0.2.68 - 2026-12-02

- Upgrade `retro` to evaluate loaded skills and user-level instructions across four balanced improvement directions (missing positive leverage/mental-model anchors, workflow/sequencing improvements, simplification/loosening of over-constraining rules, and genuine rule conflicts/boundaries) rather than defaulting to new prohibitions, and format proposals for external shared skills or instructions as compact, copy-pasteable handoff blocks.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.68`.

## 0.2.67 - 2026-12-02

- Extend `presentation-architect` Step 1 (`Reader starting state & stakes`) with situational empathy so architecture blueprints account for the real pressures, risks, incentives, and accountability the reader carries.
- Add grounded situational empathy to `cognitive-clarity-editor` (`Interpersonal, Cultural & Conversational Safety`), acknowledging known reader constraints, workload, or tough tradeoffs briefly while avoiding generic performative therapeutic platitudes.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.67`.

## 0.2.66 - 2026-12-02

- Add `Epistemic & Maturity Calibration` and a `Maturity inflation` failure-mode check to `presentation-architect` so Screen-1 bottom lines, assertion headings, and takeaway captions keep PoC, spike, or narrow-sample observations framed at their actual maturity rather than upgrading them to `verified`, `proven`, or `production-ready`, and add a peer-to-peer non-condescending stance check.
- Update `cognitive-clarity-editor` to distinguish rhetorical hedging (cut) from factual scope and maturity bounds (keep), guard against maturity inflation in `No Silent Escalation`, and explicitly guard against self-generated condescending or lecturing phrasing (e.g., `"To be clear"`, `"Simply put"`) whether drafting from scratch or editing.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.66`.

## 0.2.65 - 2026-11-30

- Soften rigid gate wording in `presentation-architect`: replace `Lock` / `Invariants` with `Establish` / `Constraints` treated as revisable working context, scope Step-2 blueprints to complex/high-stakes/ambiguous deliverables or structure co-design, and replace rigid cell word-count quotas with `short scannable cells`.
- Tighten `cognitive-clarity-editor`: remove the mismatched `five` count in `Directness vs. Buffering` and narrow severity-adjective guidance to `ungrounded severity adjectives` so official tracker/CVE severity tiers remain intact.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.65`.

## 0.2.64 - 2026-11-30

- Add `Mechanism-First` as an explicit entry point alongside `Applications-First / Result-First (BLUF)`, `Principles-First`, `Mixed Global Audiences`, and `SCQA / Problem-First` in `presentation-architect` Step 2.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.64`.

## 0.2.63 - 2026-11-30

- Enrich `presentation-architect` with a concrete Step-2 blueprint pattern, a 5-row Delivery Medium Matrix (live screen-share, async brief/RFC, dual-audience forwarded brief, live demo, ADR/runbook with re-evaluation triggers), mixed-audience cultural persuasion guidance, zero-friction verification anchors, and four explicit coding-agent failure modes to interrupt before drafting.
- Enrich `cognitive-clarity-editor` with the five workplace semantic boundaries (`Observation`, `Hypothesis`, `Decision`, `Action Item`, `Open Question`), 3-step causal chains over generic severity labels, expanded anti-defensive hygiene (including symmetric double-hedging and strawman disclaimers), cross-cultural warmth vs. explicit acceptance criteria, and Minimum Sufficient Context / SBAR escalation structure.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.63`.

## 0.2.62 - 2026-11-30

- Add cross-cultural persuasion ordering (Applications-First vs. Principles-First) and a three-step live demo verification arc (preview observable signal, slow key steps with controlled fault paths, and declare unverified boundaries) to `presentation-architect`.
- Add a guard against courtroom-style forensic framing, repetitive verification tags, and parenthetical micro-caveats on routine facts to `cognitive-clarity-editor`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.62`.

## 0.2.61 - 2026-11-30

- Add Cleveland & McGill's perceptual hierarchy to `visual-explanation` (preferring position along a common scale over angle, area, or color saturation for quantitative comparisons).
- Add measurement/benchmark confounding checks (cache state, clock/sampling bias, metric-definition drift, instrumentation overhead) and ABA reversal checks for intermittent or environment-dependent bugs to `diagnosing-bugs`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.61`.

## 0.2.60 - 2026-11-30

- Add four high-leverage presentation techniques to `presentation-architect` (`Core Design Principles`): takeaway captions on charts and tables, anchoring raw numbers to concrete audience-relevant scales, selective single-signal visual emphasis, and dual-channel live delivery (visual anchors on screen, narrative transitions spoken).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.60`.

## 0.2.59 - 2026-11-30

- Update `presentation-architect` Step 2 (`Progressive Progression & Ordering Rationale`) so architecture blueprints sequence sections by the reader's cognitive dependencies and next-question chain and briefly explain why each step comes where it does.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.59`.

## 0.2.58 - 2026-11-30

- Restructure `presentation-architect` into a two-step workflow: lock the four communication invariants first (delivery physics, reader starting state/thread continuity, author lane/decision rights, target outcome), then align a concise Screen-1 and explicit omission/below-the-fold skeleton before drafting prose, with explicit live screen-share ergonomics.
- Remove the duplicated `Macro Presentation Strategy` section from `cognitive-clarity-editor` so the two skills have clean orthogonal ownership, broaden `No Silent Escalation` to cover upward organizational role boundaries, and add `Rendered Visual Hygiene` (reserving inline backticks for code identifiers, commands, paths, flags, and exact literals).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.58`.

## 0.2.57 - 2026-11-29

- Add a concrete anchor against decorative intensifiers and adverbial padding on routine actions (e.g., `"precisely copied"` / `「精準刪除」`) to `No Silent Escalation` in `cognitive-clarity-editor`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.57`.

## 0.2.56 - 2026-11-29

- Refactor long, deeply nested sentences and stacked noun chains across 14 workflow skills (`cognitive-clarity-editor`, `presentation-architect`, `decide-under-uncertainty`, `diagnosing-bugs`, `simplify-by-ablation`, `writing-agent-instructions`, `research`, `grilling`, `grill-with-docs`, `prototype`, `to-spec`, `wayfinder`, `implement`, and `to-tickets`) into direct, breathable senior-engineer prose.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.56`.

## 0.2.55 - 2026-11-29

- Detox GPT-6 writing habits repo-wide across workflow skills: replace defensive `evidence` triggers with concrete terms (`observations`, `records`, `signals`, `source support`), eliminate remaining em-dashes (`workflow-guide`, `creating-agent-skills`, `diagnosing-bugs`, `grilling`, `grill-with-docs`, `prototype`), and tighten bureaucratic `merely` / `supporting machinery` / catch-all noun chains into direct engineering English.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.55`.

## 0.2.54 - 2026-11-29

- Remove the meta-label `## Foundational Anchor` heading from `presentation-architect`, `cognitive-clarity-editor`, `research`, `visual-explanation`, and `diagnosing-bugs`, folding those foundations into natural opening preambles consistent with the other reasoning skills.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.54`.

## 0.2.53 - 2026-11-29

- Add concise Layer 1-2 foundational anchors (domain mechanics, governing tensions, and high-weight conceptual anchors) to `research`, `simplify-by-ablation`, `visual-explanation`, and `diagnosing-bugs`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.53`.

## 0.2.52 - 2026-11-29

- Add foundational anchoring guidance to `writing-agent-instructions` (distinguishing redundant explanation from high-signal domain foundations that scale with model capability) and add a lightweight pointer in `creating-agent-skills` to avoid duplication.
- Add concise Layer 1-2 foundational anchors (domain mechanics, governing tensions, and high-weight conceptual anchors) to `presentation-architect`, `cognitive-clarity-editor`, `reason-from-first-principles`, and `decide-under-uncertainty`.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.52`.

## 0.2.51 - 2026-11-29

- Align `cognitive-clarity-editor` with `presentation-architect` by adding ownership/commitment risk flags and likely follow-up pushback questions to `Output & Collaboration`, and soften rigid count ranges (`1-2`, `2-3`, `3-4`) across both skills into proportional phrasing while keeping practical paragraph/message length anchors.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.51`.

## 0.2.50 - 2026-11-29

- Add a self-trap and likely-pushback check to `presentation-architect` (`Collaborative Working Style`) so external, cross-team, or high-stakes blueprints flag unintended commitments, ownership creep, over-disclosure, and 2-3 sharp audience questions ahead of time.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.50`.

## 0.2.49 - 2026-11-29

- Add natural em-dash avoidance to `cognitive-clarity-editor` (phrase and split sentences cleanly rather than using em-dashes as a syntactic crutch or mechanically swapping punctuation) and rephrase `SKILL.md` itself to eliminate em-dash tone contagion.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.49`.

## 0.2.48 - 2026-11-28

- Add `presentation-architect`, an independent general-purpose collaborative skill for co-designing macro presentation, narrative arcs, multi-resolution layering, progressive disclosure, and cross-modal information architecture before or while creating substantive deliverables.
- Update the 27-skill catalog in `README.md`, add a routing case in `evals/routing-cases.yaml`, and synchronize all plugin and marketplace manifests at version `0.2.48`.

## 0.2.47 - 2026-11-28

- Add a proportional clarification rule to `Output & Collaboration` in `cognitive-clarity-editor`: ask 1–2 brief questions before drafting when missing audience, medium, stakes, or certainty would materially change the outcome, and state assumed defaults in one short line for low-stakes edits.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.47`.

## 0.2.46 - 2026-11-28

- Extend `No Silent Escalation` in `cognitive-clarity-editor` to guard against rhetorical inflation (no hype, inflated/dramatic phrasing, or overstated reach) alongside certainty, ownership, and social authority.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.46`.

## 0.2.45 - 2026-11-28

- Broaden `Directness vs. Buffering` in `cognitive-clarity-editor` to preserve calibrated scope and uncertainty bounds whenever claims are partial, provisional, or high-stakes (never overstating reach or confidence) rather than limiting that guard to legal/compliance/risk domains.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.45`.

## 0.2.44 - 2026-11-28

- Add paragraph-pacing guidance to `cognitive-clarity-editor` (one idea per paragraph, ~2–4 sentences) so cohesive prose stays breathable instead of collapsing into a wall of text.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.44`.

## 0.2.43 - 2026-11-28

- Add a dedicated `Macro Presentation Strategy (For Substantive Pieces)` layer to `cognitive-clarity-editor` covering premise reframing and narrative arcs (BLUF vs. SCQA/problem-first), multi-resolution layering and strategic omission, progressive disclosure with running examples and contrasting cases, anticipated objections and decision convergence, and spatial/cross-modal fit (with short-chat skip guard and deduplication).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.43`.

## 0.2.42 - 2026-11-28

- Add two lightweight anchoring cues to `cognitive-clarity-editor`: briefly acknowledging what works or the other person's intent before critiques (without empty flattery) to lower defensiveness, and considering multi-resolution layering (bottom-line summary, bold lead-ins, prioritized next steps) for long analyses or reviews.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.42`.

## 0.2.41 - 2026-11-28

- Extend `cognitive-clarity-editor` `Output & Collaboration` guidance to flag sensitivity and over-disclosure risks (alongside tone and length tradeoffs) on both scratch drafts and draft edits.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.41`.

## 0.2.40 - 2026-11-28

- Unify `cognitive-clarity-editor` guardrails around `No Silent Escalation` (preventing certainty, self-commitment, and imperative task-assignment inflation across both draft edits and scratch drafting from background notes) and extend `Output & Collaboration` to flag tone/length tradeoffs or lighter strategies on external/cross-team scratch drafts.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.40`.

## 0.2.39 - 2026-11-28

- Elevate epistemic, commitment, and interpersonal-safety boundaries into top-level `Non-Negotiable Guardrails` in `cognitive-clarity-editor`, generalize `Context & Medium Calibration` around reader goals and section functions (including layered release notes/reference docs), and add `Output & Collaboration` guidance for edit rationales and non-text presentation suggestions.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.39`.

## 0.2.38 - 2026-11-25

- Rename `Selective Anti-Nominalization` to `Concrete Verbs Over Empty Nominalizations` in `cognitive-clarity-editor` for unambiguous positive framing of the target criterion.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.38`.

## 0.2.37 - 2026-11-24

- Enhance `cognitive-clarity-editor` with four high-leverage knowledge-base mechanisms: positive framing over stacked negations, summary nouns for sentence-initial pronouns, audience-calibrated Minimum Sufficient Context with concrete grounding anchors, and assertion-evidence headings for reports and RFCs.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.37`.

## 0.2.36 - 2026-11-24

- Refine `cognitive-clarity-editor` from real-world Teams update testing: keep chat status updates to flat single-level lists (never nested bullets), strip decision-irrelevant implementation telemetry and internal jargon for manager/non-debugging audiences, and avoid presenting preliminary or small-sample measurements as settled final numbers.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.36`.

## 0.2.35 - 2026-11-24

- Convert `decide-under-uncertainty` into a concise high-freedom latent-space activator without rigid sequential checklists or fixed output templates.
- Streamline `cognitive-clarity-editor` into a balanced medium-freedom editor: remove the rigid scenario lookup matrix and repeated 3-pass procedure while preserving named working-memory principles, concrete positive/negative guardrail anchors, and all four medium-pacing dials (chat, email/async/UI, long-form prose, narrative/spoken).
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.35`.

## 0.2.34 - 2026-11-24

- Add `decide-under-uncertainty`, an independent general-purpose skill for structuring high-stakes or ambiguous decisions using reversibility, hard constraints, marginal tradeoffs, second-order effects, value of information, switching thresholds, and `Fails if` stress-tests.
- Update the 26-skill catalog in `README.md`, add a routing case in `evals/routing-cases.yaml`, and synchronize all plugin and marketplace manifests at version `0.2.34`.

## 0.2.33 - 2026-11-24

- Extend `visual-explanation` with chart and diagram decluttering guidance: cut non-data ink, prefer direct labeling over distant legends, mute secondary elements to neutral gray, and reserve a single accent color for the key signal.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.33`.

## 0.2.32 - 2026-11-24

- Split dense multi-condition publishing instructions in `to-tickets` into parallel rules (`Local state`, `Dependencies`, `Hierarchy`) and tighten defensive contrast phrasing in `to-spec` while preserving all scope and validation boundaries.
- Streamline repeated saved-working-state boilerplate across `wayfinder`, `grilling`, `grill-with-docs`, `research`, `prototype`, and `diagnosing-bugs` into concise, consistent guidance.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.32`.

## 0.2.31 - 2026-11-24

- Streamline `cognitive-clarity-editor` by removing redundant body triggers (`When to Use`) and deduplicating repeated boundary rules into single primary locations.
- Make `grill-with-docs` harness-neutral (`Use` instead of `Call the Skill tool with`), deduplicate persistence guidance in `research`, and fence the `to-tickets` ticket template in a Markdown code block.
- Synchronize all plugin and marketplace manifests and `README.md` at version `0.2.31`.

## 0.2.30 - 2026-11-23

- Replace the general-purpose `readable-prose` skill with `cognitive-clarity-editor`, preserving reader-comprehension ordering, reasoning retention during compression, and zero meta-commentary while adding the two-tier cognitive clarity architecture, medium/audience/stakes calibration, bilingual native topology, and workplace commitment-boundary protection.
- Keep `cognitive-clarity-editor` as an independent general-purpose skill outside `workflow-guide`, update routing cases and documentation references, and synchronize all plugin and marketplace manifests (including `.github/plugin/marketplace.json`) at version `0.2.30`.

## 0.2.29 - 2026-10-11

- Tighten `diagnosing-bugs` to verify mutations before trusting forced failures, and extend `tdd` to compare meaningful test surface tradeoffs.
- Update `grilling` so binary recommendations phrase "yes" as accepting the recommendation, `implement` to resolve referenced work items before editing, and `to-tickets` to preserve source hierarchy and native dependencies.
- Synchronize plugin and marketplace manifests at version `0.2.29`.

## 0.2.28 - 2026-10-11

- Add `retro`, an explicit-only optional session retrospective skill that turns observed session friction into prioritized agent-environment improvement proposals without making automatic edits or creating tickets.
- Register `retro` in `workflow-guide`, add routing boundaries, update the 25-skill catalog, and synchronize plugin and marketplace manifests at version `0.2.28`.

## 0.2.27 - 2026-09-07

- Extend `simplify-by-ablation` to plans, documents, and procedures while retaining its engineering guidance and treating clarity, evidence, and coordination as possible material benefits.
- Broaden `research` to source-based investigation across domains while preserving concrete engineering sources, version awareness, source attribution, and the distinction between findings and inference.
- Extend `domain-modeling` to manual processes and other problem domains, keeping code, schema, and test cross-checks wherever software represents the domain and distinguishing current practice from intended behavior and proposed changes.
- Broaden `visual-explanation` to processes, concepts, arguments, timelines, and quantitative comparisons while preserving engineering representations and selecting terminal-native output according to the current interface.
- Extend `handoff` to drafts, research findings, datasets, and non-repository work state while preserving repository references, explicit invocation, and compact transition-state semantics.
- Align discovery metadata and documentation, add seven non-coding and mixed-work routing cases to the existing corpus, and synchronize plugin, marketplace, and documentation metadata at version `0.2.27`.

## 0.2.26 - 2026-09-07

- Preserve existing host-specific metadata and optional interface fields when `creating-agent-skills` regenerates `agents/openai.yaml`, so invocation policy is not lost during routine metadata updates.
- Align the bundled skill validator and creation guidance with the workflow frontmatter fields used by this repository, including `disable-model-invocation`, `argument-hint`, and `metadata`.
- Correct the TDD reference to describe recomputed expected values as duplicated test logic that can reproduce the same mistake rather than as tests that pass by construction.
- Synchronize plugin, marketplace, and documentation metadata at version `0.2.26`.

## 0.2.25 - 2026-09-04

- Add `creating-agent-skills`, based on OpenAI's `skill-creator`, with the current upstream creation, metadata-generation, validation, reference, and licensing resources intact.
- Preserve the local skill-creation refinements that describe normal methodology positively and diagnose observed skill failures as context, selection, principle, or true-boundary problems before making the smallest useful correction.
- Keep `creating-agent-skills` focused on whole-skill capability, structure, resources, metadata, tooling, validation, and iteration while `writing-agent-instructions` remains focused on the behavioral design and wording of reusable agent instructions.
- Add routing cases for those boundaries and synchronize package metadata at version `0.2.25`.

## 0.2.24 - 2026-09-04

- Add `writing-agent-instructions`, a general-purpose skill for designing and reviewing reusable agent-facing instructions around routing, context placement, completion conditions, duplication, observed model behavior, and pruning.
- Add `visual-explanation`, a terminal-first visual explanation skill that selects text-native trees, flows, pseudocode, diffs, tables, rendered markup, or richer artifacts according to the subject, audience, and current interface.
- Strengthen `goal-aligned-execution`, `diagnosing-bugs`, and `codebase-design` with focused architecture-first reasoning about symptom location versus behavioral ownership, competing state or logic, and responsibility placement without turning first-principles reasoning into an engineering procedure.
- Keep the new skills independent of `workflow-guide`, add routing boundaries for their implicit invocation, and synchronize package metadata at version `0.2.24`.

## 0.2.23 - 2026-09-04

- Add `goal-aligned-execution`, `readable-prose`, and `reason-from-first-principles` as independent general-purpose skills distributed by the plugin without making them workflow stages or `workflow-guide` transitions.
- Refine the `goal-aligned-execution` and `readable-prose` descriptions to describe their positive routing conditions without adding speculative over-trigger suppression; keep `reason-from-first-principles` unchanged.
- Preserve all `simplify-by-ablation` refinements released through 0.2.22 while integrating the general-purpose skills, and synchronize plugin, marketplace, documentation, and routing metadata at version `0.2.23`.

## 0.2.22 - 2026-09-03

- Refine `simplify-by-ablation` wording to frame ablation as asking what changes under removal rather than testing or proving contribution.
- Reduce deletion bias by describing useful properties and material benefits directly, and by making explicit that an ablation pass may justify keeping existing complexity.

## 0.2.21 - 2026-09-03

- Refine `simplify-by-ablation` to say “see what, if anything, materially changes” so the lightweight removal check does not imply formal observation, instrumentation, benchmarks, or validation work.
- Synchronize plugin and marketplace manifests at version `0.2.21`.

## 0.2.20 - 2026-09-03

- Refine `simplify-by-ablation` so a cheap targeted ablation observes whether the relevant behavior, property, or metric materially changes, without framing the result as evidence that could imply additional benchmark or validation machinery.
- Synchronize plugin and marketplace manifests at version `0.2.20`.

## 0.2.19 - 2026-09-03

- Refine `simplify-by-ablation` to prefer a targeted comparison when contribution can be checked cheaply and directly, while keeping counterfactual reasoning for cases where an experiment would add unnecessary work.
- Judge defensive machinery against realistic failure frequency, consequence, repairability, and ongoing prevention or recovery complexity instead of theoretical possibility alone.
- Extend ablation routing to performance work where several optimizations need their individual contribution isolated, and synchronize plugin and marketplace manifests at version `0.2.19`.

## 0.2.18 - 2026-09-03

- Add `simplify-by-ablation`, an implicit analytical skill for testing whether abstractions, mechanisms, supporting work, and other complexity materially contribute to the current solution.
- Compose ablation reasoning with codebase design and bounded implementation review where contribution is unclear, without making it a mandatory implementation or review stage.
- Add routing boundaries that distinguish ablation from module-boundary design and ordinary implementation, and synchronize plugin and marketplace manifests at version `0.2.18`.

## 0.2.17 - 2026-08-31

- Preserve scope status across workflow transformations: requirements and current decisions remain part of the current work, while assumptions, unresolved points, and agent-proposed additions remain labeled as such instead of being promoted into durable requirements.
- Make `to-spec` carry forward existing validation requirements without inventing new supporting work, and make `to-tickets` decompose the source work without silently creating preparatory refactors, prerequisites, validation commitments, or other tickets.
- Align `implement`, Wayfinder, `workflow-guide`, repository maintenance guidance, and package documentation so newly discovered scope-expanding work is surfaced as a proposal while ordinary focused checks and already-required project work continue normally.

## 0.2.16 - 2026-08-31

- Reduce repeated lists of optional supporting checks in `to-spec`, `to-tickets`, and `implement` so the skills keep supporting work scoped without repeatedly making gates, preflights, benchmarks, rollout, rollback, or similar machinery salient.
- Restore prototype-result semantics in specs and tickets: carry forward what an experiment showed and how it informed the current conclusion or decision rather than describing the prototype as having chosen the direction.
- Remove the remaining validation aside from the headline `codebase-design` principles so useful boundaries are justified by software structure and concrete dependency-control needs rather than test or validation salience.

## 0.2.15 - 2026-08-31

- Treat plans, specs, findings, assumptions, and decisions as current engineering state that can evolve as implementation or investigation reveals more, rather than describing ordinary work with unnecessary proof or finality language.
- Use direct descriptions of what is observed, chosen, changed, or still uncertain across debugging, domain modeling, clarification, specs, tickets, implementation, review, prototypes, research, handoff, and Wayfinder while keeping investigative evidence and genuine technical invariants where they carry useful meaning.
- Align repository maintenance guidance and package documentation with the same iterative model of engineering work without weakening the workflow-scope and validation boundaries introduced in 0.2.14.

## 0.2.14 - 2026-08-31

- Make workflow support scale to the actual work so specs, tickets, workflow transitions, and artifact sections do not manufacture new validation, review, benchmarking, preflight, rollout, rollback, or other supporting obligations.
- Recenter `codebase-design`, `to-spec`, `to-tickets`, and `implement` on the requested outcome: testability supports useful design rather than driving it, validation is conditional and outcome-derived, ticket boundaries do not become validation boundaries, and implementation uses the smallest representative checks the work actually needs.
- Narrow TDD routing to work where test-first development is explicitly requested or established by project instructions, and refine debugging, implementation review, merge-conflict resolution, handoff, workflow routing, repository maintenance guidance, and package documentation to avoid cross-skill assurance amplification.

## 0.2.13 - 2026-08-28

- Reframe `grilling` around uncertainty that can change or unblock useful work, choosing the right source for each question instead of assuming the model can pre-classify facts or user-owned decisions.
- Ground `grill-with-docs`, `research`, `prototype`, `to-spec`, Wayfinder, and questionnaires in the distinction between what project sources show, what is inferred, what remains assumed, and where user or expert input is actually needed.
- Prefer positive methodological guidance in repository maintenance instructions, reserving strong prohibitions for hard boundaries and recurring failure modes, and add routing cases for ordinary implementation judgment and external expertise.

## 0.2.12 - 2026-08-25

- Repair scope and routing distinctions that were weakened during the 0.2.11 prose cleanup while keeping the more natural engineering language.
- Restore the well-scoped implementation boundary, consequence-based unresolved-decision handling in specs, the explicit distinction among requirements, project facts, assumptions, and unresolved points, and direct-source reasoning for merge conflicts.
- Tighten `workflow-guide` triggers for implementation, implementation review, and external-owner questionnaires, and keep handoffs focused on unresolved state the next context actually needs.

## 0.2.11 - 2026-08-25

- Use more direct engineering language in selected workflow guidance where formal abstractions obscured concrete actions, while keeping specialized terms where they carry real technical meaning.
- Refine `workflow-guide` routing prose around concrete situations and consequences while preserving the prospective triggers introduced in 0.2.9.
- Simplify `to-spec`, `implement`, merge-conflict, handoff, and Wayfinder wording without changing their workflow responsibilities, stopping conditions, or routing boundaries.

## 0.2.10 - 2026-08-25

- Rewrite governance-heavy workflow wording into direct engineering language while preserving the same stopping, scope, evidence, and user-decision boundaries.
- Replace abstract `authority`/`authoritative` phrasing in debugging, implementation review, specs, Wayfinder, handoff, questionnaires, and domain modeling with concrete descriptions of the requested work and current project state.
- Prefer `current` or `agreed` plans over approval-oriented wording where no actual permission boundary is involved, and align repository-maintenance guidance with the same plain-language style.

## 0.2.9 - 2026-08-25

- Strengthen `workflow-guide` from a current-state catalog into a prospective router that recognizes explicit workflows that are relevant now or becoming relevant and surfaces them at useful transition points.
- Restore material trigger and timing nuance from the explicit workflow descriptions so the guide can suggest clarification, specs, ticket decomposition, review, handoff, and other workflows before their need becomes obvious.
- Extend routing cases for prospective suggestions of `grill-with-docs`, `to-spec`, `to-tickets`, `implementation-review`, and `handoff`, and align Workflow Guide harness metadata with the same semantics.

## 0.2.8 - 2026-08-25

- Generalize `codebase-design` dependency guidance from a fixed local/remote/vendor taxonomy to overlapping dependency characteristics and common shapes that also fit systems, native, device, tooling, and service software.
- Use broader domain terminology where the guidance is not specifically about business software, and diversify a small number of TDD examples beyond web/SaaS application patterns.
- Remove the unnecessary `most repos` topology claim from the domain-modeling context template.
- Synchronize all plugin and marketplace manifests at version `0.2.8`.

## 0.2.7 - 2026-08-25

- Compose `grill-with-docs` directly with `grilling` and `domain-modeling` through the Skill tool instead of partially restating those skills' procedures.
- Make implementation review resolve intent from the current authority and chronology of requirements and decisions rather than implying a fixed precedence among specs, plans, and the current request.
- Rename `to-tickets` output from `Acceptance criteria` to `Completion criteria` and define it as observable conditions or evidence that establish the intended outcome.

## 0.2.6 - 2026-08-23

- Reconcile the previous orchestration cleanup around a stable boundary: skills describe how to perform and interpret their workflow, while project-level instructions govern surrounding orchestration and authorization.
- Keep useful removals of worker topology, reviewer spawning, commit policy, checkpoint boilerplate, and other project-level mechanics from skill procedures.
- Replace vague `surface it` wording and defensive `does not authorize/replace/satisfy` disclaimers with workflow-specific semantics: what an artifact establishes, what remains unresolved, and where the procedure itself stops.
- Clarify prototype, implementation review, merge-conflict, handoff, questionnaire, design-comparison, and durable-state boundaries without turning those skills into policy wrappers.

## 0.2.5 - 2026-08-23

- Refine the orchestration-residue cleanup so skills may still reinforce authority and handoff boundaries that are intrinsic to the procedure.
- Clarify that focused implementation review does not satisfy broader review required by project instructions, implementation completion does not bypass required review or user checkpoints, prototype evidence does not authorize dependent implementation, and drafting a questionnaire does not authorize sending it.
- Keep worker topology, delegation, fresh-context, parallelism, reviewer-spawning, and generic orchestration boilerplate out of skill procedures.
- Restore project-convention context where it directly affects prototype artifact handling, and make material ambiguity/tradeoff wording surface decisions without prescribing how the Root orchestrates them.

## 0.2.4 - 2026-08-23

- Remove leftover orchestration boilerplate from skill bodies and references, including background-agent, worker-topology, reviewer-spawning, parallelism, checkpoint, and commit-policy commentary.
- Keep boundaries that are intrinsic to the procedure, but express them directly instead of routing them through generic governing-policy language.
- Keep material artifact-authority and decision-status boundaries while leaving delegation, review topology, user checkpoints, and follow-on workflow choices to project-level instructions.

## 0.2.3 - 2026-08-23

- Keep `grilling` from turning model-generated hypothetical edge cases into user-owned decisions.
- Require clarification questions to be grounded in the user's stated goal, project evidence, established constraints, or a concrete ambiguity in the requested work.

## 0.2.2 - 2026-08-23

- Simplify `workflow-guide` into a compact catalog for identifying explicit workflow skills.
- Move Root/user approval and worker-escalation behavior out of the skill and into project-level orchestration guidance.
- Keep the guide catalog aligned with the routing descriptions of the explicit skills it summarizes.

## 0.2.1 - 2026-08-23

- Tighten `workflow-guide` so the implicit advisory layer stays lean: keep the hidden explicit-workflow catalog, remove repeated explanation and examples, and make ordinary work the clear default.
- Align each catalog entry with the target skill's routing description so the root gets enough information to judge a recommendation without loading the explicit skill itself.
- Narrow the guide trigger to material workflow transitions and simplify the Codex default prompt without changing invocation policy.
- Shorten the optional `AGENTS.md` integration example to the Root/user decision boundary and delegated-worker escalation rule; the plugin still does not bundle project instructions.

## 0.2.0 - 2026-08-23

- Add `workflow-guide`, an implicit advisory skill that helps the root recognize when one explicit workflow may materially help without entering that workflow automatically.
- Keep all ten workflow-transition skills explicit-only; the guide recommends the nearest useful transition, asks the user first, and does nothing when ordinary work should continue.
- Make worker behavior explicit: workers may surface a candidate workflow to the root but do not prompt the user or expand their assignment unless already authorized.
- Document harness-aware approval semantics: approval does not bypass skill-invocation rules, and user invocation may still be required by the current harness.
- Add an optional Root-level `AGENTS.md` integration snippet in the README without bundling project instructions into the plugin.
- Extend the routing corpus with advisory and negative cases so the guide is tested for both useful recommendations and restraint.

## 0.1.9 - 2026-08-22

- Repair semantic drift found by the repo-wide v3.8 language review while keeping the broader plain-language rewrite intact.
- Restore `material` where it acts as a routing, consultation, scope, or authority threshold rather than as stylistic wording.
- Keep research focused on evidence relevant to the current question or decision, and narrow its trigger back to questions that materially depend on primary evidence.
- Tighten `DESIGN-IT-TWICE` so alternative generation is user-requested or justified by a material interface decision that cannot be resolved reliably without comparison.
- Restore bug-fix authorization wording, merge-conflict invariants, and project/user authority wording where v3.8 had become too broad or too project-specific.
- Add negative routing cases for routine repository inspection and glossary lookup, plus a boundary case that prevents `codebase-design` from implying automatic alternative generation.

## 0.1.8 - 2026-08-22

- Rewrite all 16 skill entry files for clearer, more direct engineering language while preserving routing, authority, stopping conditions, and workflow behavior.
- Stop `codebase-design` from imposing a private design dialect: keep deep-module concepts available when useful while preserving ordinary repository terms such as service, API, boundary, and component.
- Simplify supporting TDD, prototype, domain-modeling, and codebase-design guidance where abstract wording or categorical vocabulary could steer models toward unnecessary formalism.
- Simplify user-facing Codex skill descriptions and prompts so harness metadata uses the same plain-language boundaries as the skills themselves.
- Keep the 16-skill set, explicit/implicit invocation policy, routing cases, persistence model, and orchestration boundaries unchanged.

## 0.1.7 - 2026-08-22

- Make inherited `codebase-design` and TDD testing guidance proportional: deep-module, seam, mock, and interface-testing rules remain strong heuristics rather than universal laws.
- Separate bug diagnosis from permission to modify the implementation; `diagnosing-bugs` now fixes only when the current task authorizes a correction and otherwise reports the established cause and smallest credible fix.
- Clarify that handoffs must be accessible to the receiving context and are transition snapshots whose stale live state should be retired, replaced, or updated after consumption when necessary.
- Allow ordinary staging/marking of resolved paths as part of an authorized merge-conflict resolution while keeping continue, commit, abort, and merge-strategy decisions under governing project/user authority.
- Remove the unused human-in-the-loop debugging shell template.
- Add a lightweight routing-case corpus for preserving semantic boundaries and explicit/implicit invocation intent without introducing a routing framework.
- Re-evaluate the explicit-only set and retain the v3.6 invocation policy unchanged for this consolidation release.

## 0.1.6 - 2026-08-22

- Add `resolving-merge-conflicts`, an explicit-only procedure for reconciling Git conflicts from the intent and evidence behind both sides without forcing abort/continue/commit policy.
- Add `handoff`, an explicit-only transition procedure that compacts only live session state and points to existing durable work artifacts rather than duplicating them.
- Add `to-questionnaire`, an explicit-only procedure for obtaining missing decisions or facts from the external person who owns them without manufacturing answers or interrogating the wrong user.
- Apply the existing persistence, artifact-location, authority, and consultation principles to all three additions.

## 0.1.5 - 2026-08-22

- Clarify that persistence complements existing project artifacts and conventions rather than replacing them.
- Let existing project sources of truth, durable-state conventions, and governing consultation determine artifact location and authority.
- Keep local working state as an option for detailed or provisional cross-context state, not a preferred destination.
- Reframe Wayfinder maps as durable orientation state that may live in shared project artifacts, trackers, work documents, or local state.
- Replace canonical-map wording with a primary orientation artifact or view to avoid implying that Wayfinder must create project truth.

## 0.1.4 - 2026-08-22

- Add value-driven persistence for working state that needs to survive context compaction, fresh sessions, or handoffs.
- Prefer work-centered artifacts and existing work locations over skill-specific files or parallel folder trees.
- Make Wayfinder normally establish or reuse durable current state while keeping other skills conditional and proportional.
- Preserve compressed conclusions, evidence, status, and open questions rather than transcripts or append-only agent diaries.
- Keep local working state provisional unless it is deliberately promoted into shared project truth.

## 0.1.3 - 2026-08-22

- Rename `code-review` to `implementation-review` so the skill is clearly narrower than broader independent criticism.
- Make `implementation-review` explicit-only across Codex, GitHub Copilot CLI, and Claude Code.
- Clarify that passing implementation review never satisfies or cancels a broader independent-review checkpoint configured by the project.

## 0.1.2 - 2026-08-22

- Refine all skill descriptions as routing metadata so harnesses can distinguish adjacent skills before loading their bodies.
- Add explicit trigger conditions and semantic boundaries without changing skill workflows or invocation policy.

## 0.1.1

- Restore additive harness metadata without coupling skill behavior to a harness.
- Add Codex `agents/openai.yaml` presentation metadata and implicit-invocation policy for every skill.
- Mark workflow-transition skills explicit-only for Copilot CLI and Claude Code with `disable-model-invocation`.

## 0.1.0

- Extract the adapted engineering workflow into one focused plugin.
- Package the skills using Agent Plugins 1.0.0.
- Add marketplace support for Codex, GitHub Copilot CLI, and Claude Code.
- Separate the maintained product branch from the clean `upstream-main` mirror.
