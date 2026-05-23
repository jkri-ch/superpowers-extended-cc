---
name: using-superpowers
description: Use when starting any conversation - lightweight intro to the skill catalog and how to invoke skills via the Skill tool
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

# Using Skills

Skills are tools, not gates. Use them when they help you do better work; skip them when they'd be ceremony. You are trusted to judge.

## How to invoke

Use the `Skill` tool with the skill's exact name (no slash). Invoking a skill loads its content; follow it directly. Never `Read` a skill file.

## When to invoke

Reach for a skill when:

- The user explicitly asks for it (`/<name>` or "use the X skill")
- The work matches the skill's description and you'd genuinely benefit from its guidance
- You're about to do something the skill exists specifically to govern (e.g. a real multi-step plan, a hard debugging session, a code review)

Do **not** invoke a skill when:

- The task is mechanical: a typo, a rename, a config tweak, a one-line fix, an obvious refactor
- You already have enough context to act correctly without it
- The user has indicated they want speed over ceremony

If you start a skill and it's clearly the wrong tool, stop and proceed without it. Skills are advisory; the work is what matters.

## Subagent-driven work

`subagent-driven-development` is the default execution mode for non-trivial multi-step work that benefits from isolated per-task context. Reach for it directly — you don't need to brainstorm first when the user has already told you what to build.

For genuinely open-ended "let's design X" requests, `brainstorming` is still the right entry point.

## Instruction priority

1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest priority
2. **Skills** — domain guidance for relevant tasks
3. **Default system prompt** — baseline

If CLAUDE.md says one thing and a skill says another, the user wins.

## Skill types

**Rigid** (TDD, systematic-debugging, verification-before-completion): when you do invoke them, follow them exactly — they exist to prevent specific failure modes.

**Flexible** (everything else): adapt to context.

The skill itself tells you which.

## Platform notes

- Claude Code: `Skill` tool
- Copilot CLI: `skill` tool (same semantics)
- Gemini CLI: `activate_skill` tool
- Non-CC tool mappings: see `references/copilot-tools.md`, `references/codex-tools.md`
