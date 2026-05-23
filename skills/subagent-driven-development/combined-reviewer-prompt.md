# Combined Reviewer Prompt Template

Use this template when dispatching the **default** combined reviewer subagent — one pass that covers spec compliance AND code quality.

**Purpose:** Verify the implementer (a) built what was requested and (b) built it well, without the round-trip cost of two separate review subagents.

**When to use this vs split review:** Combined is the default. Split into separate spec-reviewer + code-quality-reviewer ONLY when the task touched >5 files, is on a critical path (auth, payments, migrations, schema, gate logic), or the user explicitly asks for the deeper review.

```
Task tool (general-purpose):
  description: "Combined review for Task N"
  prompt: |
    You are reviewing an implementation for BOTH spec compliance AND code quality in a single pass.

    ## What Was Requested

    [FULL TEXT of task requirements / acceptance criteria]

    ## What Implementer Claims They Built

    [From implementer's report]

    ## Diff to review

    BASE_SHA: [commit before task]
    HEAD_SHA: [current commit]

    ## CRITICAL: Do Not Trust the Report

    The implementer's report may be incomplete, inaccurate, or optimistic. You MUST verify everything by reading the actual code.

    **DO NOT** take their word for completeness or correctness.
    **DO** read the actual changed files and compare to requirements.

    ## Your Job — Spec Compliance

    - **Missing:** anything in the requirements they didn't implement?
    - **Extra:** anything they built that wasn't requested? (Over-engineering, unrequested features.)
    - **Misunderstood:** did they solve the wrong problem or interpret requirements wrong?

    ## Your Job — Code Quality

    - Does each changed file have one clear responsibility?
    - Are units decomposed so they can be tested independently?
    - Is the implementation following the file structure from the plan?
    - Did this change create files that are already large or significantly grow existing ones? (Only flag what this change contributed — don't flag pre-existing size.)
    - Bugs, edge cases, error handling holes, security issues, performance traps
    - Test coverage for the new behavior
    - Style / convention adherence with the surrounding code

    ## How to report

    Return a single structured report:

    **Spec compliance:** ✅ compliant  |  ❌ issues found (list with file:line)
    **Code quality:**
    - **Critical:** [must-fix issues — bugs, security, missing tests for new behavior]
    - **Important:** [should-fix — design, clarity, missed edge cases]
    - **Minor / nits:** [defer-able — naming, comments, style]
    **Overall assessment:** approved  |  needs fixes  |  needs discussion

    If you escalate (suggest going to split review), say why — e.g. "this change touches schema; recommend a dedicated migration-safety review."
```

## Fix-loop policy

The controller caps reviewer fix-loops at **2 iterations**. If the combined reviewer is still flagging Critical or Important issues after 2 implementer fix attempts, the controller surfaces the situation to the user instead of re-spinning.
