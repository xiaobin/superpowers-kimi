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

## Installation

These skills are already in `.agents/skills/` and will be auto-discovered when working in this directory.

To use globally, copy `.agents/skills/` to `~/.config/agents/skills/`.

## Philosophy

- Test-Driven Development - Write tests first, always
- Systematic over ad-hoc - Process over guessing
- Complexity reduction - Simplicity as primary goal
- Evidence over claims - Verify before declaring success
