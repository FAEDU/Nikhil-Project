---
name: systematic-debugging
description: Use when investigating bugs or unexpected behavior - enforces root cause investigation before any fixes
---

# Systematic Debugging

**Announce at start:** "I'm using the systematic-debugging skill to investigate this issue."

## Core Rule

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST**

## Four-Phase Framework

### Phase 1: Root Cause Investigation

1. Read error messages carefully and completely
2. Reproduce the issue consistently
3. Check recent changes (git log, git diff)
4. Gather diagnostic evidence at component boundaries
5. Trace data flow backward through call stacks

**Do not propose fixes until root cause is identified.**

### Phase 2: Pattern Analysis

1. Find working examples in the codebase
2. Compare against references completely
3. Identify differences
4. Understand dependencies

### Phase 3: Hypothesis and Testing

1. Form a specific, falsifiable hypothesis
2. Test minimally — change one variable at a time
3. Verify results before proceeding
4. If hypothesis is wrong, return to Phase 1

### Phase 4: Implementation

1. Create a failing test case that reproduces the bug
2. Implement a single fix that addresses the root cause
3. Verify the fix resolves the issue
4. Verify no regressions

## Critical Safeguards

**Immediate return to Phase 1 if you:**
- Propose a fix before understanding the issue
- Attempt multiple fixes without fresh investigation
- Make assumptions about the root cause without evidence

## Three-Strikes Escalation

After **three failed fix attempts**, stop patching symptoms. The problem is likely architectural:
- Question the design itself
- Consider a fundamental redesign
- Consult with the human partner about the architecture

## Red Flags

- "Let me just try X and see if it works"
- Making multiple changes simultaneously
- Fixing symptoms without understanding cause
- Skipping reproduction of the issue
- Not checking recent changes first

## Why This Works

Systematic debugging is **faster** than random troubleshooting, despite appearing time-consuming. Time pressure and apparent simplicity are precisely when this disciplined approach matters most — preventing rework and cascading bugs.

## Verification Checklist

Before marking a bug fixed:

- [ ] Root cause identified and documented
- [ ] Failing test written that reproduces the bug
- [ ] Single fix applied that addresses the root cause
- [ ] Test now passes
- [ ] No other tests broken
- [ ] Fix is at the right level of abstraction (not a workaround)
