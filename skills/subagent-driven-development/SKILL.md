---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching fresh subagent per task, with a combined review after each. Escalate to a two-stage review (spec compliance then code quality) only when the task is large or on a critical path.

**Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

**Core principle:** Fresh subagent per task + right-sized review = high quality, fast iteration

## Reviewer policy

- **Default: ONE combined reviewer** per task. The combined reviewer checks both spec compliance and code quality in a single pass. Use the combined prompt at `skills/subagent-driven-development/combined-reviewer-prompt.md` (or, if absent, dispatch a single reviewer with both the spec-reviewer and code-quality-reviewer rubrics).
- **Escalate to two reviewers** (spec compliance first, then code quality) only when ANY of:
  - Task touched **more than 5 files**
  - Task is on a critical path (auth, payments, data migrations, schema changes, gate logic)
  - The first reviewer's pass surfaced architectural concerns (not just nits)
  - User explicitly asks for the deeper review
- **Fix-loop cap: 2 iterations.** If the reviewer is still flagging issues after the implementer has tried to fix twice, stop the loop and surface to the user rather than re-spinning. Two-iteration cap applies per reviewer stage.

**Continuous execution:** Do not pause to check in with your human partner between tasks. Execute all tasks from the plan without stopping. The only reasons to stop are: BLOCKED status you cannot resolve, ambiguity that genuinely prevents progress, or all tasks complete. "Should I continue?" prompts and progress summaries waste their time — they asked you to execute the plan, so execute it.

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Two-stage review after each task: spec compliance first, then code quality
- Faster iteration (no human-in-loop between tasks)

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent" [shape=box];
        "Implementer asks questions?" [shape=diamond];
        "Answer, provide context" [shape=box];
        "Implementer implements, tests, commits, self-reviews" [shape=box];
        "Needs split review? (>5 files OR critical path)" [shape=diamond];
        "Dispatch combined reviewer" [shape=box];
        "Dispatch spec reviewer, then quality reviewer" [shape=box];
        "Reviewer approves? (cap: 2 fix-loops)" [shape=diamond];
        "Implementer fixes issues" [shape=box];
        "TaskUpdate: mark completed" [shape=box];
        "Surface to user (loop cap hit)" [shape=box style=filled fillcolor=lightyellow];
    }

    "Read plan or take tasks from context" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Optional: final code reviewer for whole branch" [shape=box];
    "Optional: finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan or take tasks from context" -> "Dispatch implementer subagent";
    "Dispatch implementer subagent" -> "Implementer asks questions?";
    "Implementer asks questions?" -> "Answer, provide context" [label="yes"];
    "Answer, provide context" -> "Dispatch implementer subagent";
    "Implementer asks questions?" -> "Implementer implements, tests, commits, self-reviews" [label="no"];
    "Implementer implements, tests, commits, self-reviews" -> "Needs split review? (>5 files OR critical path)";
    "Needs split review? (>5 files OR critical path)" -> "Dispatch combined reviewer" [label="no (default)"];
    "Needs split review? (>5 files OR critical path)" -> "Dispatch spec reviewer, then quality reviewer" [label="yes"];
    "Dispatch combined reviewer" -> "Reviewer approves? (cap: 2 fix-loops)";
    "Dispatch spec reviewer, then quality reviewer" -> "Reviewer approves? (cap: 2 fix-loops)";
    "Reviewer approves? (cap: 2 fix-loops)" -> "Implementer fixes issues" [label="no, under cap"];
    "Implementer fixes issues" -> "Reviewer approves? (cap: 2 fix-loops)" [label="re-review"];
    "Reviewer approves? (cap: 2 fix-loops)" -> "Surface to user (loop cap hit)" [label="no, cap hit"];
    "Reviewer approves? (cap: 2 fix-loops)" -> "TaskUpdate: mark completed" [label="yes"];
    "TaskUpdate: mark completed" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent" [label="yes"];
    "More tasks remain?" -> "Optional: final code reviewer for whole branch" [label="no"];
    "Optional: final code reviewer for whole branch" -> "Optional: finishing-a-development-branch";
}
```

## Dispatching with Metadata

When dispatching an implementer subagent:
1. Read the task's description via TaskGet — metadata is embedded as a `json:metadata` code fence at the end
2. Parse the metadata JSON and map fields (files, acceptanceCriteria, verifyCommand) to the implementer prompt sections
3. The implementer should receive ALL structured data — don't make them parse it from prose

## Model Selection

Use the least powerful model that can handle each role to conserve cost and increase speed.

**Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): use a fast, cheap model. Most implementation tasks are mechanical when the plan is well-specified.

**Integration and judgment tasks** (multi-file coordination, pattern matching, debugging): use a standard model.

**Architecture, design, and review tasks**: use the most capable available model.

**Task complexity signals:**
- Touches 1-2 files with a complete spec → cheap model
- Touches multiple files with integration concerns → standard model
- Requires design judgment or broad codebase understanding → most capable model

## Handling Implementer Status

Implementer subagents report one of four statuses. Handle each appropriately:

**DONE:** Proceed to spec compliance review.

**DONE_WITH_CONCERNS:** The implementer completed the work but flagged doubts. Read the concerns before proceeding. If the concerns are about correctness or scope, address them before review. If they're observations (e.g., "this file is getting large"), note them and proceed to review.

**NEEDS_CONTEXT:** The implementer needs information that wasn't provided. Provide the missing context and re-dispatch.

**BLOCKED:** The implementer cannot complete the task. Assess the blocker:
1. If it's a context problem, provide more context and re-dispatch with the same model
2. If the task requires more reasoning, re-dispatch with a more capable model
3. If the task is too large, break it into smaller pieces
4. If the plan itself is wrong, escalate to the human

**Never** ignore an escalation or force the same model to retry without changes. If the implementer said it's stuck, something needs to change.

## Prompt Templates

- `skills/subagent-driven-development/implementer-prompt.md` - Dispatch implementer subagent
- `skills/subagent-driven-development/combined-reviewer-prompt.md` - **DEFAULT** — single reviewer covering spec compliance + code quality
- `skills/subagent-driven-development/spec-reviewer-prompt.md` - Spec compliance only (use when escalating to split review)
- `skills/subagent-driven-development/code-quality-reviewer-prompt.md` - Code quality only (use when escalating to split review)

## Example Workflow

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/superpowers/plans/feature-plan.md]
[Extract all 5 tasks with full text and context]
[TaskCreate for each task with full description]

Task 1: Hook installation script

[Get Task 1 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ✅ Spec compliant - all requirements met, nothing extra

[Get git SHAs, dispatch code quality reviewer]
Code reviewer: Strengths: Good test coverage, clean. Issues: None. Approved.

[Mark Task 1 complete]

Task 2: Recovery modes

[Get Task 2 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: [No questions, proceeds]
Implementer:
  - Added verify/repair modes
  - 8/8 tests passing
  - Self-review: All good
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Issues:
  - Missing: Progress reporting (spec says "report every 100 items")
  - Extra: Added --json flag (not requested)

[Implementer fixes issues]
Implementer: Removed --json flag, added progress reporting

[Spec reviewer reviews again]
Spec reviewer: ✅ Spec compliant now

[Dispatch code quality reviewer]
Code reviewer: Strengths: Solid. Issues (Important): Magic number (100)

[Implementer fixes]
Implementer: Extracted PROGRESS_INTERVAL constant

[Code reviewer reviews again]
Code reviewer: ✅ Approved

[Mark Task 2 complete]

...

[After all tasks]
[Dispatch final code-reviewer]
Final reviewer: All requirements met, ready to merge

Done!
```

## Advantages

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per task (no confusion)
- Parallel-safe (subagents don't interfere)
- Subagent can ask questions (before AND during work)

**vs. Executing Plans:**
- Same session (no handoff)
- Continuous progress (no waiting)
- Review checkpoints automatic

**Efficiency gains:**
- No file reading overhead (controller provides full text)
- Controller curates exactly what context is needed
- Subagent gets complete information upfront
- Questions surfaced before work begins (not after)

**Quality gates:**
- Self-review catches issues before handoff
- Two-stage review: spec compliance, then code quality
- Review loops ensure fixes actually work
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

**Cost:**
- More subagent invocations (implementer + 2 reviewers per task)
- Controller does more prep work (extracting all tasks upfront)
- Review loops add iterations
- But catches issues early (cheaper than debugging later)

## Red Flags

**Never:**
- Start implementation on main/master branch without explicit user consent
- Skip the reviewer entirely (combined OR split — at least one review per task)
- Proceed with unfixed CRITICAL issues (nits are fine to defer)
- Dispatch multiple implementation subagents in parallel (conflicts)
- Make subagent read plan file (provide full text instead)
- Skip scene-setting context (subagent needs to understand where task fits)
- Ignore subagent questions (answer before letting them proceed)
- Let implementer self-review replace actual review
- When using SPLIT review: start code quality review before spec compliance is ✅ (wrong order)
- Move to next task while review has unaddressed critical issues
- Exceed the 2-iteration fix-loop cap silently — surface to user instead

**If subagent asks questions:**
- Answer clearly and completely
- Provide additional context if needed
- Don't rush them into implementation

**If reviewer finds issues:**
- Implementer (same subagent) fixes them
- Reviewer reviews again
- Repeat until approved
- Don't skip the re-review

**If subagent fails task:**
- Dispatch fix subagent with specific instructions
- Don't try to fix manually (context pollution)

## Task Persistence Sync

After marking each task completed via `TaskUpdate`, update the `.tasks.json` file to stay in sync:

1. Read `<plan-path>.tasks.json`
2. Set the task's `"status"` to `"completed"`
3. Set `"lastUpdated"` to current ISO timestamp
4. Write the file back

This ensures cross-session resume works correctly. Without this, a new session loading `.tasks.json` would see completed tasks as `"pending"`.

## Integration

**Required workflow skills:**
- **superpowers-extended-cc:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting
- **superpowers-extended-cc:writing-plans** - Creates the plan this skill executes
- **superpowers-extended-cc:requesting-code-review** - Code review template for reviewer subagents
- **superpowers-extended-cc:finishing-a-development-branch** - Complete development after all tasks

**Subagents should use:**
- **superpowers-extended-cc:test-driven-development** - Subagents follow TDD for each task

**Alternative workflow:**
- **superpowers-extended-cc:executing-plans** - Use for parallel session instead of same-session execution
