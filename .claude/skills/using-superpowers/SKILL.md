---
name: using-superpowers
description: Framework for invoking the superpowers skills system - read this to understand when and how to use skills
---

# Using Superpowers

## Core Rule

**Invoke relevant or requested skills BEFORE any response or action.**

Even minimal likelihood that a skill applies requires checking it first — this is mandatory, not optional.

## Priority Hierarchy

1. **User instructions** — Always highest priority
2. **Skills** — Override default system behavior
3. **Standard prompts** — Default behavior

## Skill Invocation Process

1. **Announce** which skill you're using and why
2. **Check** for checklists within the skill
3. **Follow** the skill exactly (especially rigid processes like TDD)
4. **Then respond**, including any clarifications

## When Skills Apply

| Situation | Skill |
|-----------|-------|
| Starting any new feature | brainstorming → writing-plans → subagent-driven-development |
| Before writing any code | test-driven-development |
| Something isn't working | systematic-debugging |
| Starting implementation | using-git-worktrees |
| After completing a plan step | code-reviewer agent |

## Multi-Skill Scenarios

When multiple skills apply, prioritize **process skills** (brainstorming, debugging) before **implementation skills**.

This ensures proper methodology guides execution.

## Red Flags to Avoid

These thoughts signal you're skipping necessary skill checks:
- "This is just a simple question"
- "I need more context first"
- "This is too small for a skill"
- "I'll skip brainstorming, it's obvious what to do"

**Questions are tasks.** Skill verification comes before clarification.

## The Full Workflow

```
New feature request
  → brainstorming skill (design + approval)
  → writing-plans skill (detailed plan)
  → using-git-worktrees skill (isolated workspace)
  → subagent-driven-development skill (execute plan)
    → test-driven-development skill (per task)
    → code-reviewer agent (per completed step)
  → finishing-a-development-branch
```

## Philosophy

Skills represent non-negotiable discipline, not optional overhead. The goal is systematic, evidence-based development that produces reliable, maintainable code.

When in doubt: invoke the skill.
