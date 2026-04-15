---
name: quality-gates
---

## Quality Gate Thresholds

Gates are **binary** — PASS or FAIL. No partial passes.

### Planning Gate (before writing any code)
- Feature completeness: ≥90% of required sections filled
- Architecture decisions: every non-obvious choice has a written justification
- All external dependencies identified and confirmed available
- Risk register: every CRITICAL risk has a mitigation

**PASS → proceed to build. FAIL → complete the plan first.**

Never start building before this gate passes. This is the single most important rule. Incomplete planning is the root cause of most token waste and rework.

### Build Gate (before marking a feature done)
- Build command passes with zero errors
- Lint passes with zero warnings
- Test coverage ≥80% on new code
- Security scan: 0 CRITICAL, 0 HIGH vulnerabilities
- All new routes/endpoints reachable and returning correct status codes

### Deploy Gate (before merging to production)
- All build gate checks pass
- Preview URL verified and working
- Database migration tested on non-production environment
- Rollback plan documented
