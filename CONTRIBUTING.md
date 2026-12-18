# Contributing

Participants are expected to follow the
[Code of Conduct](./CODE_OF_CONDUCT.md).

## Issues

Security vulnerabilities are **not** tracked in public issues until
addressed; see **[SECURITY.md](./SECURITY.md)**.

Use [GitHub Issues](https://github.com/garretpatten/kali-setup-scripts/issues)
with the issue template. Include the Kali version, the install mode
(`cli` vs `all`), and the script path involved (redact private paths and
secrets).

## Pull requests

- Branch from **`master`**, focused scope per PR.
- When scripts change, keep installs idempotent (skip work if keys, dirs,
  or targets already satisfy the goal).
- **All commits must be signed.** See
  [signed-commits](https://github.com/garretpatten/github-standards/blob/master/signed-commits.md).
- One approving review, including a
  [codeowner](./.github/CODEOWNERS), is required to merge.
- AI-generated contributions (Opencode, Grok, Grok Bots) are acceptable
  provided they meet every other standard: signed commits, passing
  checks, no secrets, correct documentation.
- Dotfiles are consumed read-only from the standalone clone at
  **`~/Projects/dotfiles`**; never add a nested copy of the dotfiles files
  inside this repository (see [`AGENTS.md`](./AGENTS.md)).

### Checks (from repo root)

```bash
npm ci

shellcheck -x src/scripts/**/*.sh

npx prettier --check .
npx markdownlint --ignore node_modules '**/*.md'

yamllint .
find src/scripts scripts -name '*.sh' -print0 | xargs -0 shfmt -d
```

Kali scripts follow the `.shellcheckrc` conventions (`external-sources=true`,
`source-path=SCRIPTDIR`) documented in
[`AGENTS.md`](./AGENTS.md). Shell or workflow behavior changes are exercised by
the four-job `test-runner` workflow on a `kalilinux/kali-rolling` container;
lint and format checks in CI come from the
[`quality-checks`](https://github.com/garretpatten/github-standards/blob/master/ci-and-quality.md)
reusable workflow — keep them green locally before pushing.

Documentation-only changes still need **`prettier`** and **`markdownlint`** on
touched Markdown files.
