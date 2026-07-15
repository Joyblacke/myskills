# Issue tracker

GitHub Issues on a single repo.

## Configuration

- **Host**: github.com
- **Repository**: `Joyblacke/myskills`
- **CLI**: `gh` (GitHub CLI)

All issues for this project live in the [Joyblacke/myskills](https://github.com/Joyblacke/myskills) repository on GitHub. Engineering skills (`to-tickets`, `triage`, `to-spec`, `qa`, etc.) interact with issues through the `gh` CLI.

## Authoritative commands

Use these instead of writing to local files:

```bash
gh issue list --repo Joyblacke/myskills
gh issue view <number> --repo Joyblacke/myskills
gh issue create --repo Joyblacke/myskills --title "..." --body "..."
gh issue edit <number> --repo Joyblacke/myskills --add-label "..."
```

When in doubt, prefer `gh issue view <number>` as the read path — it is the source of truth.

## PRs as a request surface

- `include_pull_requests: false` — pull requests are NOT pulled into the triage queue by default.

## When the tracker is unavailable

If `gh auth status` reports the CLI is not authenticated or the repository returns 404:

1. Run `gh auth login` to authenticate.
2. Confirm the repo exists at <https://github.com/Joyblacke/myskills>. If it does not, create it on github.com first.
3. Re-run the failing command.
