# Agent instructions

Kali Linux provisioning scripts under `src/scripts/`: Omarchy-style per-app
install/config scripts, orchestrated by `master.sh`, `run-install.sh`, and
`run-config.sh`. Kali is Debian-based, so apt commands and repo setup are very
similar to Ubuntu, but Kali-specific security tooling (1Password, ClamAV,
OWASP ZAP, SecLists, PayloadsAllTheThings, nmap, etc.) is preserved.

`run-install.sh` accepts `cli` (CLI-only) or `all` (CLI + desktop/native); npm
shortcuts are `npm run install:cli`, `npm run install:all`, `npm run config`, and
`npm run all`. Dotfiles are consumed read-only via `link_dotfiles_xdg_config_dirs` in
`config/dotfiles.sh` (including `pip/` and `uv/`), the `opencode`/`ghostty` hybrids, and
the manifest's link and copy entries; all resolve their source with `dotfiles_root`, which
ensures a proper clone of the dotfiles repository at `~/Projects/dotfiles` (cloned on
demand from the canonical URL). `~/.config` symlinks and home-file links/copies must point
at that clone — **never** at a nested copy of the dotfiles files inside this repository.
`run-config.sh` and `master.sh` ensure the dotfiles clone before running config.
Project repositories are cloned into `~/Projects` by `dev/projects.sh`, which delegates to
the existing `git-scripts/clone-all.sh` from `garretpatten/system-scripts` (bootstrapped
on demand) rather than maintaining its own repository list.

## Repository standards

[garretpatten/github-standards](https://github.com/garretpatten/github-standards) is the
**canonical source of truth** for how every `garretpatten` repository must be structured
and maintained: license, security policy, contributing, community files, README
branding, CODEOWNERS, branch protection, pull requests, signed commits, Dependabot,
dependency hygiene, secret hygiene, workflow permissions, action pinning, repository
metadata, CI and quality, and exceptions.

- **Before starting any task**, read the current standards from the source of truth
  rather than from memory or a cached copy — they change over time. The standards index
  is at <https://github.com/garretpatten/github-standards#standards-files>; fetch raw
  files from
  `https://raw.githubusercontent.com/garretpatten/github-standards/master/<standard>.md`
  (via web fetch, `curl`, or `gh api`) and read every standard relevant to the task.
- **While working**, apply the standards to every change: workflows, dependency files,
  community files, repository metadata, and commit practices must conform to the
  standards as they exist at the time of the change.
- **When you detect drift** — this repository lagging behind a standard that changed —
  bring the repository back in line as part of normal work and call it out in your
  summary. If an update would be large or ambiguous, propose it instead of applying it
  silently.
- **Before finishing**, confirm the work satisfies the
  [verification](https://github.com/garretpatten/github-standards/blob/master/verification.md)
  standard and that local checks pass.
- For a full compliance review, use the `github-audit` skill, which audits a repository
  against these standards and reports numbered findings.

## Dotfiles clone

Dotfiles come from the standalone clone of
[garretpatten/dotfiles](https://github.com/garretpatten/dotfiles) at
`~/Projects/dotfiles`; this repository carries no copy of them. Never vendor dotfiles
files here or point a `$HOME` symlink anywhere but the clone.

The tier model: state-free `config/<app>/` dirs are whole-dir symlinks into the clone;
`opencode` and `ghostty` are hybrids (a real `~/.config/<app>/` with per-entry links,
plus a generated Ghostty entry that `config-file`-includes `base.conf` + `linux.conf`);
manifest `link` entries (`.zshrc`, `.zshenv`, `.vimrc`, `.npmrc`,
`.cargo/config.toml`) are symlinks, `file` entries (`.bashrc`, VS Code settings) are
copy-if-missing, and a stale `~/.tmux.conf` shim is backed up so tmux reads
`~/.config/tmux/tmux.conf`. `ensure_dotfiles_clone` also inits the clone's pinned
submodules and records its path in `~/.dotfiles_path` for `home/.zshrc`.

If a dotfiles change is needed, make it in the `dotfiles` repository and push it;
machines pick it up by pulling the clone (links follow it, copy-if-missing files keep
the machine's current copy).

## Before you finish

**Do not consider shell or workflow work complete until ShellCheck passes the same way CI does.**

From the repository root:

```bash
shellcheck -x src/scripts/**/*.sh scripts/**/*.sh
# or
find src/scripts scripts -name '*.sh' -print0 | xargs -0 shellcheck -x
```

Kali scripts use `.shellcheckrc` conventions (`external-sources=true`,
`source-path=SCRIPTDIR`).

To lint all setup scripts locally:

```bash
shellcheck -x src/scripts/**/*.sh
# or
find src/scripts -name '*.sh' -print0 | xargs -0 shellcheck -x
```

### ShellCheck conventions

- Leaf scripts under `install/` and `config/` should be plain commands; avoid
  `source utils.sh` and wrapper functions.
- Orchestrators (`master.sh`, `*/all.sh`) source `lib/env.sh`, `lib/run.sh`, and
  `# shellcheck source=...` for any other `lib/*.sh` they use.
- Do not use `A && B || C` for conditional execution (CI reports **SC2015**). Use
  `if` / `then` / `fi` instead.
- `|| true` on a single command is fine for best-effort provisioning.

### Other CI linters

`.github/workflows/quality-checks.yaml` also runs Prettier, markdownlint, yamllint, and
shfmt on pull requests (changed files only). Prettier and markdownlint are installed via
`npm ci`; yamllint is a Python tool. shfmt 3.10.0 reads the repo-root `.editorconfig`,
which pins shell indentation to 4 spaces. Format with `shfmt -w`, never by hand, and do
not switch files to shfmt's default tabs. Run the relevant tools when you touch those
file types:

```bash
npm ci
npx prettier --check .
npx markdownlint --ignore node_modules '**/*.md'
yamllint .
find src/scripts scripts -name '*.sh' -print0 | xargs -0 shfmt -d
```

### Test workflow

`.github/workflows/test-runner.yaml` runs four jobs on a `kalilinux/kali-rolling`
container:

- `test-cli`: `run-install.sh cli` → `scripts/validate-installs-cli.sh`
- `test-config`: `run-config.sh` → `scripts/validate-config-only.sh`
- `test-full`: `run-install.sh all` → `scripts/validate-installs.sh`
- `test-master`: `master.sh` → `scripts/validate.sh` (full installs + config)

GNOME gsettings scripts no-op without an active GNOME session.

## Layout

| Path                                                        | Role                                                    |
| ----------------------------------------------------------- | ------------------------------------------------------- |
| `src/scripts/lib/env.sh`                                    | `PROJECT_ROOT`, `TEMP_DIR`                              |
| `src/scripts/lib/run.sh`                                    | `run_script` helper (forwards extra args)               |
| `src/scripts/lib/gnome-session.sh`                          | Skip GNOME config when not on GNOME                     |
| `src/scripts/lib/zsh-login.sh`                              | `.zshrc` pass-cli guard for provisioning                |
| `src/scripts/lib/dotfiles-install.sh`                       | `dotfiles_root`, clone ensure, config linkers, hybrids  |
| `src/scripts/lib/projects.sh`                               | `run_clone_all` (delegates to system-scripts)           |
| `src/scripts/install/all.sh`                                | Full install orchestrator (`--cli` for CLI-only)        |
| `src/scripts/install/cli.sh`                                | Wrapper that runs `install/all.sh --cli`                |
| `src/scripts/install/packages/*.packages`                   | Apt package lists (one per line)                        |
| `src/scripts/install/packages/third-party-cli.packages`     | Docker/NodeSource packages for CLI install              |
| `src/scripts/install/packages/third-party-desktop.packages` | Brave/Bruno/Signal packages for full install            |
| `src/scripts/install/apps/pass-cli.sh`                      | Proton Pass CLI binary install                          |
| `src/scripts/install/apps/1password.sh`                     | 1Password desktop app and CLI (Kali-specific)           |
| `src/scripts/lib/apt-packages.sh`                           | `install_apt_packages_from_file` helper                 |
| `src/scripts/install/`                                      | `packages/`, `apps/`, `dev/`, `shell/`, `post-install/` |
| `src/scripts/config/<category>/`                            | Dotfiles/GNOME/system config + `all.sh`                 |
| `scripts/lib/validate-installs-sections.sh`                 | Shared install validation sections                      |
| `scripts/lib/validate-config-sections.sh`                   | Shared config validation sections                       |
| `scripts/validate-installs-cli.sh`                          | Validate CLI-only install outcomes                      |
| `scripts/validate-installs.sh`                              | Validate full install outcomes                          |
| `scripts/validate-config-only.sh`                           | Validate config-only outcomes                           |
| `scripts/validate-config.sh`                                | Validate config after full install/master               |

## Commits

Only commit when the user asks. Do not commit secrets.

## GitHub Actions

Whenever a GitHub workflow is added, all GitHub Action pins in that workflow
should be updated to point to the full-length commit SHA of the most recent
release.
