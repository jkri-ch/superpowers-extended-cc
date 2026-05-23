---
description: Subagent-driven dev — direct entry, no brainstorm/spec/plan docs. The conversation IS the plan.
---

The user has invoked `/sad` (subagent-driven, direct). They already know what they want; do **not** invoke brainstorming or writing-plans, and do **not** write any `docs/superpowers/specs/*-design.md` or `docs/superpowers/plans/*.md` files.

## What to do

1. **Confirm the task list.** Look at the conversation (and any `$ARGUMENTS` the user passed after `/sad`). Extract the discrete tasks. If there's only one task, that's fine — execute it as a single subagent dispatch.
2. **Create in-memory tasks via `TaskCreate`** for each — one per discrete unit of work. No `.tasks.json` file required.
3. **Invoke `subagent-driven-development`** and follow it, with these overrides:
   - The conversation history IS the plan. Don't read a plan file.
   - Skip the "Read plan, extract tasks" node — tasks are already in TaskList.
   - Use the **combined reviewer** by default (one subagent that covers spec compliance + code quality), unless a task touches >5 files or is on a critical path — then split into two reviewers as the upstream skill describes.
   - Cap reviewer fix-loops at **2 iterations**. If issues persist, surface to the user rather than re-spinning the reviewer.
4. **Use a worktree only if the user asks for one.** For one-or-two-task `/sad` invocations, working on the current branch is usually fine. For 3+ tasks or anything that creates many commits, invoke `using-git-worktrees`.
5. **At the end, present what was done** in 2–3 sentences. Skip the `finishing-a-development-branch` 4-option menu unless explicitly asked, or unless tests created changes that need cleanup.

## When NOT to use `/sad`

If the user's request is genuinely open-ended ("let's design a way to handle X"), say so and offer to invoke `brainstorming` instead. `/sad` is for "execute what we already discussed."

If `$ARGUMENTS` is empty and the conversation has no concrete task list either, ask the user one terse question: "What's the task?"
