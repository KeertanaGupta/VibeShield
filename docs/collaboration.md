# Git Workflow — Chitresh & Keertana

We work on separate laptops with separate GitHub accounts and separate Claude Code sessions. This repository (code, `CLAUDE.md`, and `docs/`) is our only shared context — nothing discussed in one person's Claude session is visible to the other. `main` is protected: no direct pushes, every change lands through a reviewed Pull Request.

## Start a feature

```powershell
git checkout main
git pull origin main
git checkout -b feature/<name>
```

Build the feature, keeping changes scoped to your owned apps (see `CLAUDE.md` → Ownership). If you need to touch the other person's app or change an agreed API shape, ask first.

## Finish a feature

1. Update `docs/progress.md` — set your feature's row to "In review" and fill in the branch name.
2. Update `CLAUDE.md` if the project structure changed (new app, new top-level folder, new ownership).
3. Commit with a clear message:

```powershell
git add <files>
git commit -m "Add <feature>: <short description>"
```

4. Push the branch and open a PR:

```powershell
git push -u origin feature/<name>
gh pr create --title "<Feature #>: <short title>" --body "Summary of what changed. Ask the reviewer to check models/API shapes if relevant."
```

## Review a PR

```powershell
gh pr list
gh pr view <number>
gh pr diff <number>
```

Review the diff, pay special attention to:
- Changes to shared models or API shapes agreed in `docs/api.md`
- Anything outside the author's owned apps (per `CLAUDE.md` → Ownership)
- Security rules in `CLAUDE.md` (sandboxing, no raw LLM shell access, no PR without an `Approval` record, no committed secrets)

Merge with:

```powershell
gh pr merge <number> --squash
```

## Sync after a merge

Whoever didn't author the merged PR (and the author, on their next feature):

```powershell
git checkout main
git pull origin main
```

If you have an open feature branch that needs the latest `main`:

```powershell
git checkout feature/<your-branch>
git merge main
```

## Resolve conflicts

1. `git merge main` (or `git pull` if your branch tracks a remote) will stop and list conflicted files.
2. Open each conflicted file, resolve the `<<<<<<<` / `=======` / `>>>>>>>` markers.
3. Stage and continue:

```powershell
git add <resolved-files>
git commit
```

4. If a model or migration conflicts, talk to the other person before resolving — don't silently drop either side's migration.
