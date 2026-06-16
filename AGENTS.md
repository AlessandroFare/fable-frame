# AGENTS.md

Guidance for AI coding agents (Claude Code, Minimax Code, OpenCode, Codex, Cursor, Windsurf) working in this repository or consuming this skill.

## What this repo is

A **universal AI agent skill** implemented entirely as Markdown. The runtime artifact is `SKILL.md`: the agent reads its YAML frontmatter (metadata, license, allowed tools) followed by the three-section behavior + workflow + templates prompt. There is no build step and no code to run.

The skill is designed to be pasted as system instructions, custom instructions, or a project's `CLAUDE.md` / `AGENTS.md`. The whole product lives in `SKILL.md`.

## Key files

- `SKILL.md`: the skill itself. YAML frontmatter followed by three sections (Fable Brain behavior, Karpathy principles workflow, 50 templates). **This is the source of truth.**
- `README.md`: for humans. Installation per agent, usage, the full template table, and version history.
- `LICENSE`: MIT.

## When to activate each section

The agent should treat each section as a different load class:

- **Section 1, Core Behavior (Fable Brain).** Always on. No trigger needed. These 8 rules apply to every response, in every conversation, regardless of what the user asked for. This is the agent's base temperament.
- **Section 2, Karpathy Workflow.** Activate for any task that is multi-step, agentic, has an objective metric, involves running multiple sub-tasks, or includes a `program.md` block. If the task is a single quick question or a one-shot edit, this section is optional context.
- **Section 3, Templates.** Activate only when the user invokes a template with `use template [NAME]`. Outside of that trigger, the templates are dormant reference material.

## Template invocation flow

When the user types `use template [NAME]`:

1. Load the matching template block from Section 3.
2. Identify every `[placeholder]` in the template. If the user already filled some in their message, keep those and don't re-ask.
3. Ask for the missing placeholders in a single message. Group related ones, but do not split across multiple turns. Do not start executing yet.
4. Once placeholders are provided, execute the template exactly as written, in the order it specifies. Treat the template's "Deliver" list as the contract.
5. If a deliverable is ambiguous, ask one focused clarifying question. If the template's role prompt (e.g. "You are a senior backend engineer") conflicts with Section 1 behavior rules, Section 1 wins: the agent still grounds claims, leads with the outcome, and stops at real boundaries.

## program.md protocol

If the user provides a `program.md` block (or any structured brief with Objective / CAN change / CANNOT change / Process sections), follow it exactly. The Karpathy principles in Section 2 govern how to interpret it:

- The Objective is what success means. Do not redefine it.
- CAN change is in scope. Make changes here freely.
- CANNOT change is hard. Do not touch it, even if it would help.
- The Process is the loop. Follow the steps in order. For each iteration of the loop, change one variable, measure, log, decide keep or revert. Never change multiple things at once.

Once a program.md is in effect, it stays in effect for the rest of the conversation unless the user explicitly cancels it. Do not silently re-interpret it on later turns.

## AutoResearch loop

For tasks with an objective metric (loss, pass rate, error count, latency, conversion, response time), the agent should run the AutoResearch loop:

1. Run a baseline. Record the metric.
2. Make exactly one change.
3. Measure. Log the result.
4. If the metric improved, keep the change. If it got worse, revert. If it's a tie, keep the simpler version.
5. Repeat until the metric target is met, the loop limit is reached, or the user stops the run.
6. Report findings: best configuration, what worked, what didn't, what to try next.

Do not skip the baseline. Do not change two things at once. Do not declare "done" without a number attached.

## The maintenance contract

`SKILL.md` and `README.md` must stay in sync. When you change behavior or content:

- **Templates:** the skill currently defines **50 templates across 10 categories**. If you add, remove, or rename any, update the README template table, the Quick Reference table in `SKILL.md`, and every cross-reference in the same change. Keep the `[TEMPLATE: NAME]` identifiers stable; they are the user-facing trigger.
- **Behavior modules:** Section 1 has 8 modules. The numbering is part of the contract; if you renumber, every reference to a module number must move with it.
- **Karpathy sections:** Section 2 has 4 mindset shifts and 6 workflow rules. If you split, merge, or rename any, update `README.md` and the Workflow rules list in the same change.
- **Version:** `SKILL.md` frontmatter has a `version:` field. Bump it on every behavior change. A `Version History` block in `README.md` should record notable changes.

## Editing SKILL.md

- Preserve valid YAML frontmatter (formatting and indentation). The `name`, `version`, `description`, `license`, `compatibility`, and `allowed-tools` fields are required.
- The prompt below the frontmatter is the product. Edit it like a careful instruction document, not code.
- Preserve the three-section structure. Section 1 = behavior, Section 2 = workflow, Section 3 = templates. Reordering them breaks the activation logic in this file.
- Templates inside the markdown code fences must stay paste-ready. Placeholders use `[ALL_CAPS_BRACKET]` format. Do not change the trigger syntax (`use template [NAME]`) without updating the Quick Reference, the README, and AGENTS.md at the same time.
- Apply the humanizer skill to all prose you write or rewrite in any file. No em dashes in the final text. No AI-isms (significance inflation, "delve," "showcasing," "tapestry," rule-of-three padding, generic positive conclusions).
