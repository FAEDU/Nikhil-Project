---
name: brainstorming
description: Use before any implementation to explore requirements, design solutions, and get approval before writing code. Enforces a hard gate against premature implementation.
---

# Brainstorming Skill

**Announce at start:** "I'm using the brainstorming skill to explore requirements and design before implementation."

## Core Principle

**HARD GATE:** Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it.

## Nine-Step Process

1. **Explore project context** — Review files, docs, and recent commits
2. **Offer visual companion** — Present as a standalone message if visual content will help
3. **Ask clarifying questions** — One at a time; understand purpose, constraints, and success criteria
4. **Propose 2-3 approaches** — Include trade-offs and recommendations
5. **Present design** — In sections scaled to complexity; seek approval per section
6. **Write design doc** — Save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
7. **Spec review loop** — Run spec-document-reviewer; iterate up to 5 times
8. **User reviews written spec** — Get final approval before proceeding
9. **Transition to implementation** — Invoke writing-plans skill only

## Key Practices

- **One question per message** to avoid overwhelming the user
- **Multiple choice preferred** over open-ended questions
- **Ruthless YAGNI** — Remove unnecessary features
- **Explore alternatives** — Always present 2-3 approaches
- **Decompose large projects** — Flag if multiple independent subsystems exist; break into separate specs
- **Follow existing patterns** — Match the codebase's conventions and structure
- **Isolation and clarity** — Design smaller units with one clear purpose and well-defined interfaces

## Anti-Pattern Warning

Skipping design because "it's too simple" causes unexamined assumptions and wasted work. Every project—including single utilities and config changes—requires design approval, though simple projects may have brief specs.

## Terminal State

The **only** skill invoked after brainstorming is writing-plans. No implementation skills are called until design is approved.
