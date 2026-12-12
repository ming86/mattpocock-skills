---
name: writing-agent-instructions
description: Write, edit, or review reusable instructions that coding agents consume, including AGENTS.md, CLAUDE.md, skill instructions and descriptions, agent definitions, reusable prompts, and referenced instruction files. Use when improving how agent-facing instructions trigger, guide behavior, divide always-loaded from conditional context, avoid duplicate or stale rules, or state completion conditions clearly.
---
# Writing Agent Instructions

Write instructions to change agent behavior, not to document everything a human could know.

This skill covers the behavioral design of agent-facing instructions. Skill packaging, bundled resources, metadata schemas, and host-specific mechanics belong to the relevant skill-creation tooling.

## Put information where it is needed

Place material according to how broadly and how often the agent needs it.

Always-loaded instructions have the highest ongoing cost in context and attention, so keep them for behavior that must remain broadly available. Put branch-specific or task-specific guidance behind a skill, reference, or other conditional path when the agent only needs it in those situations.

Treat the project environment as information too. Do not restate facts the agent can cheaply read from source, config, directory layout, or tool output. Only document them when you add a non-obvious convention, rationale, boundary, or shortcut that changes the work, or when repeated lookup would be costly or unreliable.

Know when not to write an instruction at all. For open-ended creative, aesthetic, or exploratory divergence (such as visual design, video concepts, or brainstorming), frontier models often perform best unconstrained with multi-option generation and human selection; instructions earn their place when they supply private or local context the model cannot guess or counter a recurring default habit.

## Make routing text do real work

Descriptions, pointers, and other routing text determine whether the agent reaches conditional instructions.

State what the material is for and cover the distinct situations that should load it. Prefer one clear trigger for each genuinely different branch over several synonyms for the same case. Put the most discriminating language early enough to guide routing before generic wording dominates. When pointing away from neighboring skills, prefer positive routing guidance (`For X, pair with or switch to skill-B`) over blunt `Do not use` bans so complementary skills can still work together smoothly.

Keep peer options in a neutral, parallel register. When an instruction presents a menu of models, tools, or approaches, describe each option with comparable capability-fit criteria, objective tradeoffs, and neutral operational requirements (such as providing verbatim copy or requiring file/line citations). Avoid stacking asymmetric warnings, flaw labels, or implied sequential-failure gates (`strictly`, `only when X struggles`) onto one option while giving another an unqualified halo (`safest`, `lowest error`): risk-averse agents treat emotional asymmetry as an implicit ban and drift away from objective routing.

Keep invocation conditions in material that is available before invocation. Do not rely on a skill body or referenced file to explain when it should have been loaded.

## Write for executable behavior

State the behavior the agent should perform in direct terms. Use examples when they clarify the intended shape better than additional explanation.

For ordered work, make the end of a step clear enough that the agent can distinguish done from started. Use a concrete completion condition when premature completion would otherwise be plausible. Do not manufacture formal gates for work whose natural stopping point is already obvious.

Match specificity to the task. Fragile or highly constrained work may need exact instructions; variable work is better guided by principles, boundaries, and decision criteria that leave room for judgment.

## Anchor to foundations so instructions scale with model capability

Distinguish redundant explanation from foundational anchoring. Redundant explanation teaches a capable model textbook basics it already follows reliably; foundational anchoring uses a compact opening to lock the model into the domain's underlying mechanics, core tension, high-signal conceptual anchors, and target register before listing tactics or guardrails.

Flat lists of surface rules cap stronger models at checklist compliance and leave them guessing when rules collide. Brief the agent the way you would hand real work to a capable colleague: give enough background, intent, cause-and-effect, and pointers to the right resources so they understand what matters and can exercise judgment on their own. Call out a default failure mode or competing tradeoff when the model genuinely tends to drift there, rather than treating failure modes as a mandatory opening formula. Dropping cold imperative steps on line one with no framing leaves even a smart reader guessing at intent and pushes them into stiff, literal compliance.

Match the opening to the kind of skill. Open-ended, judgment, and reasoning skills benefit from a brief grounding in context, intent, domain mechanics, and what good looks like, followed by high-freedom lenses and targeted guardrails where stubborn model habits actually show up. Procedural and local-context skills can move quickly into concrete coordinates, resources, ordering, and stopping conditions after a short upfront rationale so capable models handle unexpected edge cases without breaking hard boundaries.

Guard against literal over-compliance and scaffolding leakage. For judgment, communication, and presentation skills, state clearly that the frameworks are behind-the-scenes internal scaffolding rather than labels to print onto finished output, and include a common-sense override so the model never fabricates data, spams repetitive tags, or sacrifices human judgment just to satisfy a bullet literally. Write the skill itself in the calm, natural register you want the model to echo rather than a dense, semicolon-packed compliance sheet.

## Keep each behavioral instruction in one primary place

Avoid maintaining the same behavioral rule independently in several instruction files. Duplication spends extra context, makes the repeated idea appear more important than intended, and makes later changes harder to keep consistent.

When several places need the same guidance, keep one primary source and point to it where practical. Repeat a short term or label only when the repetition helps the agent recognize the same established concept; do not repeat the full meaning just for emphasis.

## Calibrate instructions to actual model behavior

Judge an instruction by whether it materially changes behavior relative to the models and environment that will consume it.

Remove explanation that the model already follows reliably when it adds no useful distinction. Keep concise instructions that suppress an observed failure mode even when the desired behavior seems obvious to a human reader.

Prefer stating the target behavior directly when that is sufficient. Explicit prohibitions remain appropriate for hard boundaries or recurring failure modes where naming the unwanted behavior improves compliance.

## Prune as well as add

Instruction sets accumulate residue when every observed failure adds another permanent rule. Periodically look for stale assumptions, duplicated meanings, superseded guidance, and instructions that no longer affect behavior.

Do not remove a rule only because it looks redundant in isolation. Consider why it exists and whether representative behavior still depends on it. When uncertainty matters, a small targeted comparison is more useful than debating the wording abstractly.
