---
description: Four-phase debugging protocol. Use when a build fails or behaviour is unexpected.
allowed-tools: Read, Bash, Glob, Grep
argument-hint: <description of what's broken>
---

Debugging: $ARGUMENTS

Follow this protocol exactly. Do not skip phases. Do not guess.

## Phase 1: Investigate
Read the full error message. Find the exact file, line, and function. Trace the call stack. Check `git log -- <affected-file>` for the last change.

```
Error: [exact message]
Origin: [file:line]
Last change: [commit hash and message]
```

## Phase 2: Analyse
State expected vs actual. Check each possible cause: type mismatch, missing env var, unhandled null, auth gap, stale build cache, field name mismatch between layers.

```
Expected: [what should happen]
Actual:   [what is happening]
Possible causes: [ranked list]
```

## Phase 3: Hypothesise
Pick the single most likely cause. Write it down before touching code.

```
Hypothesis: The issue is [X] because [Y].
Test: If I change [Z], the error should [disappear / change].
```

## Phase 4: Fix and Verify
Make one change — minimum change to test the hypothesis. Run the failing test immediately.

If it passes: commit with a root-cause message.
If it fails: return to Phase 2 with new information. Do not make another change first.

**Rule: one change between test runs. Batching fixes makes it impossible to know what worked.**
