---
name: creating-agent-skills
description: Create, structure, package, validate, and iterate on cross-harness Agent Skills (SKILL.md, bundled scripts/references/assets, and Codex agents/openai.yaml metadata). Use when starting a new skill, refactoring a skill's folder structure or progressive disclosure, updating Codex UI metadata, or validating and testing a skill against real prompts. For behavioral instruction writing and tone/routing craft, pair with writing-agent-instructions.
metadata:
  short-description: Create or update an agent skill
---

# Creating Agent Skills

Build reusable, cross-harness Agent Skills that genuinely improve real work without bloating context or boxing capable models into rigid templates. This guide covers skill scoping, structure, progressive disclosure, Codex metadata tooling, and validation; keep behavioral instruction design in `writing-agent-instructions` rather than duplicating it here.

## 1. Decide Whether a Skill Earns Its Place

Before creating a folder, check whether a skill actually helps:

- **Skip building a skill for pure creative divergence.** For open-ended visual design, brainstorming, or exploratory work where frontier models perform best unconstrained, multi-option generation with human selection usually beats a template skill.
- **Test the baseline.** Ask *"Would the agent get this wrong without this skill?"* Skills earn their context cost when they supply private or local reality the model cannot guess (schemas, team conventions, tool workflows, stop conditions) or counter a stubborn default habit.
- **Pick the right species and freedom level:**
  - *Judgment, reasoning, or editorial skills* belong in calm, high-freedom prose (roughly 15–50 lines) anchored to domain mechanics, core tensions, and internal scaffolding that dissolves into natural output.
  - *Procedural or local-context skills* belong in clear steps, concrete coordinates, runnable scripts, and explicit stopping conditions (low freedom where operations are fragile or irreversible).

## 2. Structure and Progressive Disclosure

Follow the Agent Skills specification so skills stay portable across Codex, Claude Code, GitHub Copilot, and Antigravity:

```text
skill-name/
├── SKILL.md              # Required: YAML frontmatter + core instructions (<500 lines)
├── agents/
│   └── openai.yaml       # Codex UI metadata (display_name, short_description, default_prompt)
├── scripts/              # Optional: deterministic code (Python/Bash) run without loading into context
├── references/           # Optional: deep specs, schemas, or variant guides loaded on demand
└── assets/               # Optional: templates, fonts, or files copied into final outputs
```

- **Keep the directory lean.** Include only files directly needed for execution; skip auxiliary human docs like `README.md`, `CHANGELOG.md`, or setup guides inside individual skill folders.
- **Three-level loading:** Frontmatter (`name` + `description`) stays always-loaded; `SKILL.md` loads when triggered; `scripts/`, `references/`, and `assets/` load only when needed.
- **Conditional pointers for `references/`.** Keep reference files one level deep from `SKILL.md` (with a short table of contents if over ~100 lines), avoid duplicating content between `SKILL.md` and `references/`, and point to them with concrete trigger conditions (for example, *"Read `references/api-errors.md` if the API returns a non-200 status"*) rather than generic *"see references/"* links.
- **Push deterministic work into `scripts/`.** When a task involves repeated parsing, formatting, or validation, bundle a tested script instead of asking the model to rewrite the same code each session.

## 3. Extract From Real Work and Initialize

Ground a new skill in real execution whenever possible: complete a concrete task first, then extract the sequence that worked, the corrections you had to make, and the private context the agent lacked. If starting from scratch, anchor on 2–3 realistic user prompts before designing the folder.

- **Naming:** Use lowercase letters, digits, and hyphens only (under 64 characters), matching the folder name to `name`.
- **Initialize new skills with `scripts/init_skill.py`:**

```bash
scripts/init_skill.py <skill-name> --path <output-directory> [--resources scripts,references,assets] [--examples]
```

Pass human-facing Codex UI fields via `--interface key=value` (`display_name`, `short_description`, `default_prompt`), or regenerate them later on existing skills with:

```bash
scripts/generate_openai_yaml.py <path/to/skill-folder> --interface key=value
```

Read `references/openai_yaml.md` before generating or updating `agents/openai.yaml`. Preserve existing host-specific metadata and optional interface fields (`icon_small`, `icon_large`, `brand_color`) unless explicitly asked to change them. Remove any unused `--examples` placeholder files before finishing.

## 4. Author `SKILL.md` Cleanly

- **Frontmatter (`name` + `description`):** Put all triggering context in `description` (the body loads only after triggering, so skip `When to Use` sections inside the body unless genuinely helpful after invocation). Focus on user intent, keep it concise enough to survive host index truncation (well under the 1,024-character spec cap), and prefer positive sibling-skill routing (*"For X, pair with or switch to `other-skill`"*) over blunt `Do not use` bans. Preserve established host or repository frontmatter fields such as `compatibility`, `license`, `metadata`, `allowed-tools`, `disable-model-invocation`, and `argument-hint`.
- **Writing style:** Match phrasing to the skill species: open judgment, editorial, or open-ended skills by briefing the agent like a capable colleague (clear context, intent, cause-and-effect, and the resources or standards that matter, calling out default failure modes only where the model actually drifts) before listing guidance, while letting procedural skills move quickly into concise imperative steps after a short upfront rationale. Explain the *why* behind important constraints; treat heavy ALL-CAPS bans (`ALWAYS` / `NEVER` / `DO NOT`) as a warning sign that the reasoning or framing needs work.
- **Test bundled scripts:** Run any newly added or edited script on a representative case before wrapping up.

## 5. Validate and Iterate Against Real Prompts

1. **Structural validation:** Run `scripts/quick_validate.py <path/to/skill-folder>` and fix any frontmatter or naming errors. On updates, verify `agents/openai.yaml` still matches `SKILL.md`.
2. **Baseline comparison:** Test the skill on 2–3 realistic prompts (plus 1–2 near-miss prompts that should *not* trigger it) and compare with-skill output against a no-skill baseline to confirm the skill actually improves quality rather than adding stiffness or friction.
3. **Reverse review & generalize:** Ask a fresh session to inspect `SKILL.md` for ambiguity, contradictions, or rules that can be cut without losing quality. When iterating on real failures, fix the underlying principle, structure, or boundary instead of patching in one-off keywords that overfit to a single prompt.
