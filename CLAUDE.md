# Project Rules

## Branch Strategy — Gitflow

This repo follows strict Gitflow. Always apply these rules:

### Branch types
| Branch | Naming | Branches from | Merges into |
|---|---|---|---|
| Production | `main` | — | — |
| Integration | `develop` | `main` | `main` (via release) |
| Feature | `feature/<name>` | `develop` | `develop` |
| Release | `release/<version>` | `develop` | `main` + `develop` |
| Hotfix | `hotfix/<name>` | `main` | `main` + `develop` |

### Rules
- **Never commit directly to `main` or `develop`.**
- All new work starts as a `feature/` branch off `develop`.
- Completed features are merged back into `develop` via PR — never directly.
- A `release/` branch is cut from `develop` when ready to ship; it merges into both `main` and `develop`.
- Emergency fixes use `hotfix/` branches off `main`; they merge into both `main` and `develop`.

## Deployment Guard

`main` is directly connected to production deployments.

**Always ask for explicit user confirmation before any of the following:**
- Merging any branch into `main`
- Pushing directly to `main`
- Running `git push` targeting `main`
- Running `gh pr merge` on a PR targeting `main`

Do not proceed with any of these actions without a clear "yes" from the user.

## gstack (recommended)

This project uses [gstack](https://github.com/garrytan/gstack) for AI-assisted workflows.
Install it for the best experience:

```bash
git clone --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup --team
```

Skills like /qa, /ship, /review, /investigate, and /browse become available after install.
Use /browse for all web browsing. Use ~/.claude/skills/gstack/... for gstack file paths.
