---
name: writing-plans
description: Use after brainstorming approval to create detailed implementation plans before coding begins
---

# Writing Plans Skill

**Announce at start:** "I'm using the writing-plans skill to create a detailed implementation plan."

## Core Purpose

Create comprehensive implementation plans for multi-step development tasks, designed for engineers with minimal codebase familiarity. Plans break work into bite-sized tasks (2-5 minutes each) following TDD principles.

## Key Principles

- **Assume zero context:** Document everything needed, including file locations and exact commands
- **DRY/YAGNI/TDD:** Don't repeat yourself, avoid unnecessary features, test-driven development
- **Frequent commits:** One logical change per commit
- **Focused files:** Each file has one clear responsibility; prefer smaller, focused units over large monoliths

## Plan Structure Requirements

Every plan includes:

### Header
- Goal statement
- Architecture overview
- Tech stack summary

### File Mapping
- Which files are created/modified
- Responsibility of each file

### Tasks with Steps
Each task must:
- Be ~2-5 minutes of focused work
- Have a clear, specific goal
- Include exact file paths
- Follow TDD cycle (test first)

### Complete Code Samples
- Not pseudo-code or vague descriptions
- Exact commands with expected outputs for verification

## Execution Flow

1. Save plan to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
2. Present plan in chunks (≤1000 lines each) for review
3. Get human approval before handoff
4. Hand off to subagent-driven-development (preferred) or executing-plans for implementation

## Quality Gates

- **Scope validation:** One subsystem per plan
- **Document review:** Plan reviewed before execution handoff
- **Clear task boundaries:** Tasks enable parallel work where possible

## Plan Template

```markdown
# Plan: [Feature Name]
Date: YYYY-MM-DD

## Goal
[One sentence describing what this plan accomplishes]

## Architecture Overview
[Brief description of the approach]

## Tech Stack
[Languages, frameworks, libraries involved]

## Files
| File | Action | Responsibility |
|------|--------|---------------|
| path/to/file.ts | Create | [what it does] |

## Tasks

### Task 1: [Name]
**Goal:** [What this task accomplishes]

#### Step 1.1: Write failing test
File: `path/to/test.ts`
```typescript
// Exact test code
```
Run: `npm test path/to/test.ts`
Expected: FAIL with "..."

#### Step 1.2: Implement
File: `path/to/impl.ts`
```typescript
// Exact implementation code
```
Run: `npm test`
Expected: PASS

#### Step 1.3: Commit
```bash
git add path/to/test.ts path/to/impl.ts
git commit -m "feat: [description]"
```
```

## Red Flags

- Vague steps ("implement the feature")
- Missing file paths
- Missing verification commands
- Tasks > 5 minutes
- No tests in plan
- Pseudo-code instead of real code
