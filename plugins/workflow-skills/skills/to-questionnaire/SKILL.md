---
name: to-questionnaire
description: "Turn needed input from another person, stakeholder, or domain expert into a focused questionnaire. Use when progress depends on information, scope or priority alignment, expertise, context, or judgment that the current user and project sources cannot supply reliably."
argument-hint: "Who should answer, and what do you need back?"
disable-model-invocation: true
---

# To Questionnaire

Use this skill when another identifiable person or role is best placed to provide input the work needs. Route other uncertainty through project research, user clarification, engineering judgment, or an experiment as appropriate.

## Clarify who should answer and what you need back

When it is already clear that the current user cannot supply the subject matter, focus clarification on these two things when they are not already clear:

1. **Who should answer?** Identify the recipient or responsible role, their relevant expertise, and enough relationship/context to pitch the questionnaire appropriately.
2. **What must come back?** Identify the information, constraints, confirmations, choices, or judgment the work needs. Focus on what the user must be able to decide or do after receiving the response.

Use the current conversation and existing work documents or state to answer these where possible.

## Draft the questionnaire

Create questions that target the gap between what the recipient knows and what the work needs.

- Put the highest-value questions first because an asynchronous response may be incomplete.
- Ask one idea per question. Split compound questions.
- Give enough context to answer well without reproducing the entire project history.
- Explain why a question matters when that is likely to improve the answer.
- Make uncertainty safe: "I don't know," partial answers, caveats, and confidence levels can be useful input.
- Match framing to the purpose of the questionnaire: stay neutral for open discovery so the recipient is not steered toward a preferred answer, and for scope or MVP alignment prone to wish-list creep, offer a lean proposed baseline as the first choice alongside a plain, non-defensive open opt-in for additions.
- Place explicit exclusions up front on their own clear sub-line (for example, a bold `**Skips:**` line) rather than trailing them at the end of a positive sentence, and keep excluded items out of selectable checkboxes so the list does not invite menu-picking.
- Use relay-safe phrasing anchored on events or artifacts (such as `"At the review..."` or `"Baseline covers..."`) rather than direct `"Will you..."` pronouns when an intermediary may read or forward the questionnaire first.
- Separate reading from deciding: keep context in a short stem and make each choice brief enough to scan and answer in shorthand (such as `"1a, 2a"`).
- Use only deadlines, decision roles, and delivery channels already given by the user or current project context.

## Questionnaire and answers

Produce the questionnaire in the requested delivery format when one is specified. Otherwise, create or return a Markdown draft appropriate for the work.

When a saved copy is useful, reuse the work's existing location or follow how the project normally saves this kind of document. A local working-state location is appropriate for a provisional draft that should survive contexts without becoming shared project documentation.

The questionnaire requests input; it does not itself settle the resulting project direction. When answers return, keep track of who supplied them and any uncertainty. Treat the answers as sourced input until the relevant spec, issue, model, or other project state incorporates them.

## Suggested structure

Use only the sections that help the recipient answer.

```markdown
# <Questionnaire title>

**Purpose:** <why this information is needed and what decision or work depends on it>

**For:** <recipient or role>

## Context

<short orientation needed to answer accurately>

## Questions

### 1. <single focused question>

<optional: why this matters, only when useful>

> Answer:

### 2. <single focused question>

> Answer:

## Anything else?

<optional catch-all for important context the questionnaire failed to ask about>
```
