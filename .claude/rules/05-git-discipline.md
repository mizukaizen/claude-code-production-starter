---
name: git-discipline
---

## Git Discipline

### Commit After Every Logical Change

```bash
git add -A && git commit -m "type: description of what changed and why"
```

Never accumulate multiple unrelated changes in one commit. Never end a session with uncommitted work.

### Commit Message Format

| Prefix | When to use |
|--------|-------------|
| `feat:` | New feature or behaviour |
| `fix:` | Bug fix |
| `ui:` | Visual or CSS change |
| `refactor:` | Restructuring without behaviour change |
| `test:` | Adding or fixing tests |
| `chore:` | Dependencies, config, tooling |
| `docs:` | Documentation only |

The message body should explain *why*, not *what*. The diff shows what changed.

### Branch Strategy

- Never commit directly to `main`
- Create a feature branch before touching anything: `git checkout -b type/short-description`
- Push the branch to origin before ending any session

### Never Reset Without Committing First

```bash
git status   # confirm nothing uncommitted
git stash    # if there ARE uncommitted changes
```

`git reset --hard` without first committing is permanent data loss.

### Session Closure Checklist

1. `git status` — nothing uncommitted
2. `git push origin <branch>` — all commits on remote
3. `git log --oneline -5` — verify commits are there
