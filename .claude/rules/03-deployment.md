---
name: deployment-rules
---

## Deployment Rules

1. **Never push directly to `main`.** Every change goes through a feature branch and a pull request. Direct pushes to main trigger immediate production deploys — there is no review window.

2. **Human reviews before production merge.** A pull request must be reviewed and approved by a human before merging. AI agents do not merge to main.

3. **Preview before production.** Every branch should have a preview deployment. The preview URL must be verified before the PR is merged.

4. **Never use CLI deploy commands that bypass git.** Deploy triggers come from git push only. CLI deploy commands (`vercel deploy`, `railway up`, etc.) bypass git history and PR review.

5. **Environment variable hygiene.**
   - Never hardcode environment-specific values in code
   - `.env.example` documents every required variable with a dummy value
   - Production secrets are set in the hosting platform's dashboard, never in the repo
   - Rotate any credential that was ever committed to git, even briefly

6. **Zero-downtime deploys.** Database migrations must be backward-compatible with the previous version of the app. Deploy app first, migrate second.

7. **Build must pass before deploy.** The full build pipeline (build, lint, test) must pass with zero errors before any deploy is triggered.
