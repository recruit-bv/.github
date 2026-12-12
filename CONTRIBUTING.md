# Contributing to Recruit

This applies to every repository in the `recruit-bv` organization.

## Workflow

1. **Issue first.** Every change starts from an issue (Bug, Feature or Task template).
2. **Branch from `main`**, named `<type>/<issue-number>-<short-description>`:
   - `feat/42-salary-simulator-fr`
   - `fix/57-login-redirect`
   - `chore/61-update-dependencies`
3. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: add French translations`
   - `fix(auth): handle expired session`
   - `chore: bump dependencies`
   - Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `perf`, `style`, `build`, `revert`
   - Breaking change: add `!` (e.g. `feat!: drop old API`)
4. **Open a pull request** to `main` and fill in the PR template. Link the issue with `Closes #42`.
5. **Review.** @SKYY128 is code owner of everything and approves every PR.
6. **Squash merge.** The PR title becomes the commit on `main`, so it must be a Conventional Commit too.

## Rules

- No direct pushes to `main`. Everything goes through a pull request.
- Always Conventional Commits, for commits and PR titles.
- Do not commit a `CLAUDE.md` or any other AI agent configuration file.
- No AI co-author trailers in commits (no `Co-Authored-By: Claude` or similar).
- Never commit secrets, API keys, passwords or `.env` files. Use `.env.example` for documentation.
- Keep PRs small and focused: one issue, one PR.
