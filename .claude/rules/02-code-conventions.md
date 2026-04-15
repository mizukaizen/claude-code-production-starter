---
name: code-conventions
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.py"
  - "**/*.rs"
---

## Code Conventions

### TypeScript / JavaScript
- Strict mode enabled (`strict: true` in tsconfig)
- No `any` types except in clearly-marked interop layers with a comment explaining why
- Enums or const objects for status/state values, not magic strings
- `async/await` for all async operations — no `.then()` chains
- Naming: `camelCase` for variables/functions, `PascalCase` for types/classes, `SCREAMING_SNAKE_CASE` for constants

### Python
- Type hints on all public functions
- Dataclasses or Pydantic models for structured data, not raw dicts
- Exceptions must be specific — no bare `except:` or `except Exception:`

### Rust
- No `unwrap()` in library code — use `Result<T, E>` with `thiserror`
- `unwrap()` permitted only in `main()` and tests
- No `unsafe` without documented justification and explicit review

### General (all languages)
- No `console.log` / `print` in production — use a structured logger
- No magic numbers — extract to named constants
- No god functions over 50 lines — decompose into focused functions
- No commented-out code — delete it, git has history
- No copy-paste duplication — extract to a shared utility on the second occurrence
