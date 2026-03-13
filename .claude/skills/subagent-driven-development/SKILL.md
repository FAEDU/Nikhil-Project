---
name: subagent-driven-development
description: Use when executing implementation plans - dispatches specialized subagents for each task with two-stage review
---

# Subagent-Driven Development

**Announce at start:** "I'm using the subagent-driven-development skill to execute this plan."

## Core Concept

Fresh subagent per task + two-stage review (spec then quality) = consistent quality while preserving controller context.

Each subagent receives precisely crafted instructions for their specific task — not the full session history.

## Process Flow (Per Task)

1. **Setup** — Use using-git-worktrees skill to create isolated workspace
2. **Implementation** — Dispatch subagent with full task context; subagent self-reviews
3. **Spec Compliance Review** — Verify implementation aligns with plan requirements
4. **Code Quality Review** — Assess implementation standards (use code-reviewer agent)
5. **Resolution** — Address any gaps through re-review cycles (max 3 cycles)
6. **Commit** — Commit passing work; proceed to next task

## When to Apply

**Use this skill for:**
- Independent tasks within a session
- Multi-file implementation work
- Tasks from a writing-plans output

**Use alternatives for:**
- Single, trivial one-off tasks
- Tasks requiring continuous human interaction
- Exploration/research tasks

## Subagent Instructions Template

When dispatching a subagent, provide:
```
Context: [What the overall project is doing]
Your task: [Specific task from the plan]
Files to create/modify: [Exact paths]
Test to write first: [Exact test code]
Expected test failure: [What the failing test should say]
Implementation: [Exact code to write]
Verification: [Commands to run, expected output]
Self-review checklist: [TDD cycle completed, tests pass, no regressions]
```

## Model Selection Strategy

| Task Type | Model |
|-----------|-------|
| Isolated function, complete spec | Fast/cheap model |
| Multi-file integration work | Standard model |
| Architectural decisions, broad review | Most capable model |

## Review Ordering

**Critical:** Spec compliance BEFORE code quality.

1. **Spec compliance:** Does implementation match the plan?
2. **Code quality:** Is the implementation well-written?

## Critical Safeguards

**Never:**
- Skip reviews
- Ignore subagent questions
- Force retries without addressing underlying issues
- Proceed with failing tests

**Always:**
- Provide complete context to each subagent
- Review spec compliance before code quality
- Address review findings before moving to next task
- Commit completed tasks before starting next

## Integration

**Called after:** writing-plans (requires an approved plan)
**Requires:** using-git-worktrees (set up before starting)
**Uses:** code-reviewer agent (for quality reviews)
**Leads to:** finishing-a-development-branch (when all tasks complete)
