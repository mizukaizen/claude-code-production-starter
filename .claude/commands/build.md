---
description: Build a feature — branch, plan, implement, validate, push.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: <feature-description>
---

Build pipeline for: $ARGUMENTS

## 1. Branch
```bash
git checkout main && git pull origin main
git checkout -b feat/FEATURE_NAME
```

## 2. Plan first
Before writing any code, list every file to create or modify, the build order, and any new dependencies. Confirm the plan before proceeding.

## 3. Execute — fresh context per task
Dispatch a fresh subagent context for each logical task. Read only the files relevant to that task. Implement and commit before moving to the next.

Parallel dispatch: if tasks have no shared file dependencies, run them concurrently. Note which tasks are parallel vs sequential in the plan.

## 4. Commit discipline
```bash
git add -A && git commit -m "type: what changed and why"
```
One logical change per commit. Never batch unrelated changes.

## 5. Validate
```bash
npm run build && npm run lint
```
Both must pass. Fix failures before pushing.

## 6. Push
```bash
git push origin feat/FEATURE_NAME
```

## 7. Report
What was built, files changed, build status, any trade-offs made.
