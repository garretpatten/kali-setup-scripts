# Kali setup scripts

[![License: MIT](https://img.shields.io/github/license/garretpatten/kali-setup-scripts?style=flat-square)](./LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/garretpatten/kali-setup-scripts/test-runner.yaml?branch=master&label=Kali%20CI&logo=github&style=flat-square)](https://github.com/garretpatten/kali-setup-scripts/actions/workflows/test-runner.yaml)
[![Platform: Kali Linux](https://img.shields.io/badge/platform-Kali%20Linux-367BF0?style=flat-square&logo=kalilinux&logoColor=white)](https://www.kali.org)

Provisioning for a personal Kali Linux environment: install scripts under
`src/scripts/install/`, dotfiles and system config under `src/scripts/config/`,
orchestrated by `master.sh`. Kali is Debian-based, so apt and third-party Debian
repos are used wherever possible, while Kali-specific security tooling is kept.

```bash
npm run all             # install + config
npm run install:cli     # CLI-only install
npm run install:all     # full install (CLI + desktop/native)
npm run config          # config only (ensures the dotfiles clone exists)
```

Direct bash equivalents (from `src/scripts/`):

```bash
bash master.sh          # install + config
bash run-install.sh cli # CLI-only install
bash run-install.sh all # full install (default)
bash run-config.sh      # config only
```

CI runs four jobs on a `kalilinux/kali-rolling` container:

- `test-cli`: `run-install.sh cli` → `validate-installs-cli.sh`
- `test-config`: `run-config.sh` → `validate-config-only.sh`
- `test-full`: `run-install.sh all` → `validate-installs.sh`
- `test-master`: `master.sh` → `validate.sh` (full installs + config)

Each validation script confirms the expected binaries/packages and config outcomes
for that run mode.

## Package manager preference

Each app uses one install path:

1. **apt** when the package or vendor repo is available
2. **snap** when apt does not provide it (Zoom, OWASP ZAP)
3. **Upstream `.deb` or binary** only when neither apt nor snap applies (Etcher, Proton Pass, pass-cli, 1Password)

## Install layout

| Path                          | Role                                                                      |
| ----------------------------- | ------------------------------------------------------------------------- |
| `install/preflight/`          | apt update, essentials (git, curl), timezone                              |
| `install/all.sh`              | Full install orchestrator (`--cli` for CLI-only mode)                     |
| `install/cli.sh`              | Thin wrapper that runs `install/all.sh --cli`                             |
| `install/packages/*.packages` | One apt package per line; installed by `install/all.sh`                   |
| `install/repos/manifest`      | Third-party apt repo definitions consumed by `install/repos/setup.sh`     |
| `install/snaps.txt`           | Snap packages installed by `install/apps/snaps.sh`                        |
| `install/apps/`               | `.deb` downloads and app-specific installers                              |
| `install/dev/`                | NodeSource, nvm, LSP language stacks, Docker, rustup, gems, pip/npm tools |
| `install/shell/`              | Ghostty, Meslo font, Oh My Posh                                           |
| `install/post-install/`       | apt maintain, Docker service, tldr cache, completion banner               |

### Validation scripts (`scripts/`)

| Script                     | Use with                                   |
| -------------------------- | ------------------------------------------ |
| `validate-installs-cli.sh` | After `run-install.sh cli`                 |
| `validate-installs.sh`     | After `run-install.sh all` or `master.sh`  |
| `validate-config-only.sh`  | After `run-config.sh`                      |
| `validate-config.sh`       | After `master.sh` or full install + config |
| `validate.sh`              | After `master.sh` (installs + config)      |

### Package lists (`install/packages/`)

| File                           | Contents                                                                                     |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| `base.packages`                | CLI and security tools (bat, fzf, zaproxy, jq, ripgrep, tldr/tealdeer, ufw, nmap, clamav, …) |
| `shell.packages`               | zsh, tmux, fonts, plugins                                                                    |
| `media.packages`               | vlc, ffmpeg, gstreamer                                                                       |
| `desktop.packages`             | GNOME Tweaks, shell extensions                                                               |
| `productivity.packages`        | LibreOffice, KeePassXC, Redshift, Flameshot                                                  |
| `lsp.packages`                 | Mason LSP runtimes (Go, Ruby, PHP, Lua, …)                                                   |
| `lsp-optional.packages`        | Julia (skipped when unavailable on apt)                                                      |
| `dev.packages`                 | Neovim, Python                                                                               |
| `third-party-cli.packages`     | Docker CE/Compose, Node.js (NodeSource), gh                                                  |
| `third-party-desktop.packages` | Brave, Bruno, Signal Desktop, appindicator libs                                              |

### Apps (`install/apps/`)

Brave, Chrome, Signal, Proton VPN/Pass, Bruno, Zoom, Etcher, OWASP ZAP, ufw-docker,
1Password, Hacking git clones — each script handles its own repo or `.deb` when apt lists are
not enough.

### Development (`install/dev/`)

Node.js (NodeSource), nvm, Docker CE + Compose, rustup, Solargraph gem, Semgrep,
Vue CLI, Cursor Agent CLI.

**`~/Projects`**: `dev/projects.sh` clones every non-archived `garretpatten` repository (including `dotfiles`) by delegating to `git-scripts/clone-all.sh` from [system-scripts](https://github.com/garretpatten/system-scripts) (bootstrapped on demand); export `GITHUB_TOKEN` to include private repositories.

GitHub-release binaries (not in Kali/Debian repos): lazydocker (`dev/lazydocker.sh`),
yazi (`dev/yazi.sh`), and Ghostty (`shell/ghostty.sh`, mkasberg amd64 .deb). lazygit
and fastfetch come from Kali's own repositories via `base.packages`/`shell.packages`.

### Preflight & post-install

- apt update/upgrade, essentials, timezone (Eastern)
- Docker service enabled; UFW rules in `config/security/` (LocalSend, Docker DNS, ufw-docker)

## Kali-specific additions

| Tool                     | Where it lives                               |
| ------------------------ | -------------------------------------------- |
| 1Password (desktop + op) | `install/apps/1password.sh`                  |
| ClamAV                   | `install/packages/base.packages` (`clamav`)  |
| OWASP ZAP                | `install/packages/base.packages` (`zaproxy`) |
| PayloadsAllTheThings     | `install/apps/hacking-repos.sh`              |
| SecLists                 | `install/apps/hacking-repos.sh`              |
| nmap                     | `install/packages/base.packages`             |

## Explicitly not installed

These are **not** provisioned by this repo (remove from old notes or other dotfiles if you still expect them):

| Removed / never included                    | Notes                                                         |
| ------------------------------------------- | ------------------------------------------------------------- |
| **Postman**                                 | Replaced by **Bruno**                                         |
| **Sourcegraph CLI (`sg`)**                  | Removed; use Bruno or other tooling                           |
| **Spotify**                                 | Not provisioned; install manually if needed                   |
| GNOME apps via random snaps                 | Not provisioned                                               |
| Full IDE bundles (VS Code, JetBrains, etc.) | Dotfiles may reference extensions; install editors separately |

## Configuration (`src/scripts/config/`)

Symlinks and settings from the standalone dotfiles clone at `~/Projects/dotfiles`
(read-only; cloned on demand by `ensure_dotfiles_clone`): `config/dotfiles.sh` symlinks each
`config/<app>/` tree under `~/.config/` (including `zsh/` for OS-specific shell snippets,
plus `pip/` and `uv/` cooldown configs) except the `opencode` and `ghostty` hybrids (real
directories with per-entry links and a generated Ghostty entry that includes `base.conf` +
`linux.conf`); symlinks `.zshrc`, `.zshenv`, `.vimrc`, `.npmrc`, and
`.cargo/config.toml` into the clone (per file — never the whole `.cargo` tree, because
rustup owns `~/.cargo/bin`, `env`, and the registry; an existing file is backed up as
`<file>.dotfiles-bak-<timestamp>`); copies `.bashrc` and VS Code settings if missing; and backs up a
stale `~/.tmux.conf` shim so tmux reads `~/.config/tmux/tmux.conf`.
Covers Neovim, btop, fastfetch, Kitty/Alacritty/Ghostty, Git, GNOME gsettings
(skipped in CI without a GNOME session), UFW defaults and rules (LocalSend, Docker DNS,
ufw-docker), home directory layout.

The npm, pip, uv, and cargo configs install 7-day package supply-chain cooldowns
(`min-release-age=7`, `uploaded-prior-to = P7D`, `exclude-newer = "7 days"`, and
`registry.global-min-publish-age = "7 days"`). `validate-config` and
`validate-config-only` assert those files are present and contain the cooldown
settings. Review `apt list --upgradable` before upgrades and hold critical
packages with `apt-mark hold`; the npm/pip/uv/cargo cooldowns cover the main
supply-chain exposure on this box.

See [AGENTS.md](AGENTS.md) for contributor conventions, ShellCheck, and CI details.

## Maintainers

[@garretpatten](https://github.com/garretpatten/)

_For questions, bug reports, or feature requests, please open an issue on this
repository or contact the maintainer directly._

## License

This project is licensed under the [MIT License](./LICENSE).
