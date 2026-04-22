# Superpowers for Kimi Code CLI

This project uses the Superpowers software development methodology. All skills are located in `.agents/skills/`.

## How It Works

When you start working on something, Superpowers skills guide the process:

1. **brainstorming** - Design before code. Questions, approaches, approval.
2. **using-git-worktrees** - Isolated workspace on new branch.
3. **writing-plans** - Bite-sized tasks with exact code and verification.
4. **subagent-driven-development** or **executing-plans** - Task execution with reviews.
5. **test-driven-development** - RED-GREEN-REFACTOR, always.
6. **requesting-code-review** - Review between tasks.
7. **finishing-a-development-branch** - Merge/PR/cleanup.

## Skill System

Skills trigger automatically based on their descriptions. You can also explicitly load a skill with `/skill:<name>`.

**Before ANY response or action:** Check if a skill applies. Even a 1% chance means you should load it.

## Key Rules

- **User instructions override everything** - AGENTS.md > skills > default behavior
- **Process skills first** (brainstorming, debugging) then implementation skills
- **Rigid skills** (TDD, debugging) follow exactly
- **Flexible skills** adapt principles to context

## Non-Interactive Mode

When `AskUserQuestion` is unavailable and you must "make your best judgment and proceed":

- **You MUST NOT silently skip user-choice gates.** Every decision you make on the user's behalf must be explicitly visible in your response.
- **Before proceeding past any checkpoint that normally requires user approval**, output a clear decision block: assumptions made, alternatives considered, chosen approach, and reasoning.
- **The user must be able to read your response and understand every key decision** — never bury choices inside implementation details or omit the fact that a choice was made.
- **If the user's request is vague** (e.g., "build X" without specifying approach), you MUST present options and recommendations explicitly rather than immediately committing to one.

## Plan Mode Interaction

Kimi CLI has a native Plan Mode (`EnterPlanMode` / `ExitPlanMode`). In yolo (non-interactive) mode, both are auto-approved.

**When Plan Mode is active:**
- The system injects read-only reminders: "You MUST NOT make any edits (except the plan file)"
- **Superpowers skills take precedence over Plan Mode workflow.** The `AGENTS.md > skills > default behavior` priority chain still applies.
- If superpowers:brainstorming is loaded, follow its checklist. Write the spec to `docs/superpowers/specs/` as instructed — this is part of the skill's required workflow, not a general edit.
- `ExitPlanMode` in yolo mode auto-approves and **ignores any `options` parameter**. If you passed multiple approaches via `ExitPlanMode.options`, they will NOT be shown to the user. Present approach choices in your response text instead (see Non-Interactive Mode above).

**Recommendation:** Avoid mixing native Plan Mode with superpowers skills. Use superpowers:brainstorming for design, superpowers:writing-plans for planning. If you are already in Plan Mode when a superpowers skill loads, follow the skill — it knows the correct workflow for this project.

## Installation

These skills are already in `.agents/skills/` and will be auto-discovered when working in this directory.

To use globally, copy `.agents/skills/` to `~/.config/agents/skills/`.

## Philosophy

- Test-Driven Development - Write tests first, always
- Systematic over ad-hoc - Process over guessing
- Complexity reduction - Simplicity as primary goal
- Evidence over claims - Verify before declaring success
