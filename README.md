# repo-baseline

My starting point for new projects: controls before code.

## In the files (copied into every new repo)
- `.github/workflows/baseline-check.yml`: on every PR, checks the governance files below exist
- `.github/CODEOWNERS`, PR template, issue template
- `.github/dependabot.yml`: keeps GitHub Actions up to date
- `SECURITY.md`, `.gitignore`

## Switch on after creating a repo (settings don't copy)
- [ ] Ruleset on main: require a PR, require the `required-files` check, block force pushes and deletion
- [ ] Push protection, Dependabot alerts and security updates
- [ ] Private vulnerability reporting
- [ ] Choose a licence (no licence means all rights reserved)
- [ ] Actions permissions: allow owner + GitHub-made actions only; require full-length SHA pinning
- [ ] CodeQL default setup