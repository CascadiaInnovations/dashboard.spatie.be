# CLAUDE.md

Guidelines for Claude Code sessions on this repository.

## Commit authorship

All commits made by Claude must use the WhiteHat Software identity:

```
user.name  = Claude
user.email = claude@whitehatsoftware.com
```

Commits must also be **GPG-signed** with the WHS key (key ID `1DAC08CCD2136321`).

If a session starts with the wrong identity or signing is broken, run:

```bash
git config user.email claude@whitehatsoftware.com
git config user.name Claude
git config commit.gpgsign true
git config user.signingkey 1DAC08CCD2136321
git config gpg.format openpgp
```

The GPG public key for GitHub is stored in `whitehat-software/dashboard/docs/claude-gpg-public-key.asc`.

## Branch strategy

| Branch | Purpose |
|---|---|
| `master` | Protected. **Never push here directly.** Shaun merges staging → master when ready to ship. |
| `staging` | Integration branch. All feature PRs target `staging`. |
| `claude/<ticket>-<slug>` | Feature / fix branches for session work — always branch off `staging`. |

Development branches follow the pattern `claude/whs-<description>-<id>`. Always branch off `staging`, push to origin, and open a PR targeting `staging` when work is complete. Advise Shaun when `staging` looks ready to PR into `master`.

## Push policy

- **Never push to `master`** --- not even fast-forwards. Open a PR to `staging` instead.
- **Push after every commit** --- immediately push to the current branch's remote after each commit.
- **Monitor all open PRs** --- subscribe to activity, respond to review comments, autofix CI failures, and delete the remote feature branch immediately after merge.

## Commit messages

- Use the conventional commits format: `type: short summary`
- Common types: `feat`, `fix`, `chore`, `docs`, `refactor`
- Append the session URL as the last line of the body:
  `https://claude.ai/code/session_<id>`
- Keep the subject line under 72 characters
- Do not include the model name or version in commit messages

## Project conventions

- **Recharts is the charts library** for web UI (free alternative to Web Awesome Pro charts) — do not replace it.

## CI secrets

- **Gitleaks license** — `gitleaks-action@v2` requires a license key for organization-owned repos. The key is `A7C3FB-D08F79-9AAB9C-9B9B42-D69043-V3`, stored as the `GITLEAKS_LICENSE` GitHub Actions secret (org level, so every repo's `scan` job can use it). If a `scan` job fails with "missing gitleaks license", check that the secret is configured.
