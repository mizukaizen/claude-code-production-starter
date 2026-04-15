---
description: Structured quality check before pushing.
allowed-tools: Read, Bash, Glob, Grep
model: claude-haiku-4-5
argument-hint: [optional: path/to/file-or-directory]
---

Run full quality review. Check every item. Report every issue with file:line.

1. **Build and lint** — `npm run build && npm run lint` — list all errors
2. **Tests and coverage** — report pass/fail counts, flag if coverage <80%
3. **Route check** — find all page files, verify no stubs, imports resolve
4. **Security** — grep for hardcoded secrets, debug logs, disabled auth
5. **UI check** — hardcoded colours, missing cursor-pointer, absolute without relative parent
6. **API routes** — error handling, input validation, correct status codes

Output:
```
BUILD:     PASS / FAIL
LINT:      PASS / FAIL
TESTS:     X passing, Y failing
COVERAGE:  X%
SECURITY:  PASS / X issues
UI:        PASS / X issues
API:       X routes, Y issues

ISSUES:
[BLOCKER] file:line — description
[MAJOR]   file:line — description
[MINOR]   file:line — description

VERDICT: READY TO MERGE / NEEDS FIXES
```
