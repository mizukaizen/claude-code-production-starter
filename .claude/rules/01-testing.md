---
name: testing-rules
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.py"
  - "**/*.test.*"
  - "**/*.spec.*"
---

## Testing Rules

1. **TDD: tests written first.** Before implementing a feature, write the test that describes the expected behaviour. Watch it fail. Then write the minimum code to make it pass.

2. **Minimum 80% coverage.** Code coverage must be ≥80% for all production code. Do not merge below this threshold.

3. **Tests are deterministic.** No time-based assertions, random seeds, or live network calls in unit tests. Mock external services.

4. **Fast test suite.** Unit tests complete in <1 second per test. Integration tests in <10 seconds per suite.

5. **Test behaviour, not implementation.** Assertions verify what a function does, not how it does it. Tests should survive refactors that don't change behaviour.

6. **E2E tests for critical paths.** Auth, payments, and core product actions require end-to-end tests. These run in CI before every merge.

7. **No commented-out tests.** If a test is failing and can't be fixed immediately, open an issue and delete it.
