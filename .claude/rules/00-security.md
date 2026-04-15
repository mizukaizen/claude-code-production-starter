---
name: security-rules
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.py"
  - "**/*.rs"
  - "**/*.json"
  - "**/.env*"
---

## Security Rules

1. **Never commit secrets.** API keys, private keys, tokens, and credentials belong in `.env` files only. `.env.example` contains dummy values as documentation. If you see a real secret in source code, flag it immediately and do not proceed.

2. **Scan dependencies on every update.** Before merging changes to any dependency manifest, run the appropriate audit tool (`npm audit`, `pip-audit`, `cargo audit`). Zero CRITICAL or HIGH vulnerabilities allowed in production.

3. **Database backups before migrations.** Never run a schema migration in production without a tested backup and a documented rollback plan.

4. **Auth defaults to strong.** No basic auth or plaintext passwords in production. Use OAuth2, OIDC, or a dedicated auth provider. Session tokens must have short TTLs. Refresh tokens must be rotatable.

5. **Encryption in transit and at rest.** All external API calls use HTTPS. Sensitive data in databases is encrypted at rest where possible.

6. **Input validation on all external data.** Never trust user input, webhook payloads, or API responses without validation. Use a schema validation library (Zod, Pydantic, Joi, etc.).

7. **No debug endpoints in production.** Remove or gate all debug routes, admin panels, and diagnostic endpoints behind auth before shipping.

8. **Principle of least privilege.** Service accounts and API keys should have only the permissions they actually need.
