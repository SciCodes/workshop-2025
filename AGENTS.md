# Maintaining the workshop site

## Build and deploy

- Preview the site with `make serve` or `docker compose up` at http://localhost:4000.
- Run `make check` after site or dependency changes. GitHub Actions runs the same production build and link checks via `make check-native`.
- Commit `Gemfile.lock` with dependency changes. The Pages workflow and Docker preview use Ruby 3.3.
- Keep GitHub Pages set to GitHub Actions. Deployments run from `main` through the `github-pages` environment.

## Commit conventions

- Use Conventional Commit messages and keep commits logically scoped. Use scopes only for areas already in `git log`.
- The diff records what changed. Commit bodies capture why and any non-obvious decisions; omit the body when it would only restate the subject or diff.
- For non-trivial changes, use concise lowercase `-` bullets for rationale, tradeoffs, or operational details not evident from the diff.
