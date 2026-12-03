# Dotfiles

User environment for Linux (this machine, Proxmox SSH boxes,
[dev-containers](https://github.com/khartson/dev-containers)) and Windows,
managed with [chezmoi](https://www.chezmoi.io/) and [mise](https://mise.jdx.dev/).
On Windows the shell is PowerShell 7 (`pwsh`); the same pwsh profile also
works on Linux if pwsh is installed there.

## Profiles

Two things decide what a machine gets:

- **OS** (Linux or Windows): detected automatically.
- **Profile** (`home` or `work`): asked once by `chezmoi init`, then remembered.

| | home | work |
| --- | --- | --- |
| Shell, git, starship, tmux, pwsh config | yes | yes |
| Git email | personal | none; set it in `~/.gitconfig.local` |
| OS packages (zsh via apt; git and mise via winget) | installed | not installed |
| oh-my-zsh (Linux) | yes | no (`.zshrc` works without it) |
| mise tools | `conf.d/home.toml` | `conf.d/work.toml` (empty until approved) |
| Agent config (`~/.agents`) | yes | no |

Work is deliberately barebones: config files only, with nothing installed.
Grow it as tools get approved. If mise is installed on a work machine, the tools
in `work.toml` install on apply; if it isn't, that step is skipped.

To skip the question (containers, scripted installs), set `DOTFILES_PROFILE`
to `home` or `work`. With no terminal and no variable, the profile defaults to
`home`. To switch a machine's profile later, run `chezmoi init --prompt`, then
`chezmoi apply`. Files from the old profile are left in place, not removed.

Machines set up before profiles existed need `chezmoi init` once (it asks for the
profile), then `chezmoi apply`. Until then, chezmoi reports that the config
template has changed.

Anything machine-specific that shouldn't be in this repo, like a work email,
goes in `~/.gitconfig.local`, which `.gitconfig` includes.

## Layout

`.chezmoiroot` points chezmoi at `home/`; everything outside it (this README,
the bootstrap scripts) is repo-only.

| Source (`home/…`) | Target | OS |
| --- | --- | --- |
| `dot_zshrc` | `~/.zshrc` | Linux |
| `dot_tmux.conf` | `~/.tmux.conf` | Linux |
| `dot_gitconfig.tmpl` | `~/.gitconfig` | all |
| `dot_config/mise/config.toml` | `~/.config/mise/config.toml` (shared settings) | all |
| `dot_config/mise/conf.d/{home,work}.toml` | `~/.config/mise/conf.d/` (tool lists, current profile only) | all |
| `dot_config/starship.toml` | `~/.config/starship.toml` | all |
| `dot_config/powershell/Microsoft.PowerShell_profile.ps1` | pwsh profile | all |
| `Documents/PowerShell/Microsoft.PowerShell_profile.ps1` | stub that loads the profile above | Windows |
| `dot_agents/agents.toml` | `~/.agents/agents.toml` | all (home) |
| `.chezmoiexternal.toml.tmpl` | `~/.oh-my-zsh` + fast-syntax-highlighting | Linux (home) |
| `.chezmoi.toml.tmpl` | `~/.config/chezmoi/chezmoi.toml` (the profile question) | all |
| `.chezmoiscripts/{linux,windows}/` | setup scripts (below) | per OS |

OS and profile gating both live in `home/.chezmoiignore`.

Setup scripts run during `chezmoi apply`, in this order:

1. `run_once_before_00-backup`: on the first apply, moves pre-existing regular files at managed paths to `*.bak.<timestamp>`.
2. `run_onchange_before_10-packages`: installs zsh (apt) and mise on Linux, or git and mise (winget) on Windows. Home profile only.
3. Files and externals are written.
4. `run_onchange_after_20-mise-install`: runs `mise trust` + `mise install`. It re-runs automatically whenever the shared settings or the profile's tool list change, and is skipped if mise isn't installed.
5. `run_once_after_90-next-steps`: prints follow-up hints.

mise is the version manager: Node, Python, and Ruby instead of nvm/pyenv/rvm,
plus CLIs (kubectl, helm, argocd, talosctl, terraform, starship, chezmoi,
dotagents). Docker, Tailscale, and other services stay with the OS.

npm registry CLIs are installed with mise's embedded [aube](https://mise.jdx.dev/dev-tools/backends/npm.html)
installer (`npm.package_manager = "aube"`), not `npm install -g`. Node is
still the runtime. `@sentry/dotagents` is pinned that way. Its global config
stays at the default `~/.agents/`; only `agents.toml` is managed. Skills, the
lockfile, and per-agent links are created later with `dotagents install`, and
`dotagents init` is not part of bootstrap.

## Adding a tool

Add a line to your profile's tool list, then apply:

```bash
chezmoi edit --apply ~/.config/mise/conf.d/home.toml   # e.g. add: k9s = "latest"
```

Or let mise write the line, then copy it back into the repo:

```bash
mise use --path ~/.config/mise/conf.d/home.toml k9s@latest
chezmoi re-add
```

Don't use plain `mise use -g`: it writes to `config.toml`, which holds only
shared settings. `chezmoi diff` would show that as drift.

Commit from `chezmoi cd`. Other machines with the same profile pick it up with
`chezmoi update`. Something the OS or a package manager has to install (like zsh)
goes in the `run_onchange_before_10-packages` scripts instead.

## Bootstrap

Linux (needs `curl`, plus `git` or `sudo apt-get`):

```bash
curl -fsSL https://raw.githubusercontent.com/khartson/dotfiles/master/install.sh | bash
```

Windows (needs winget):

```powershell
irm https://raw.githubusercontent.com/khartson/dotfiles/master/install.ps1 | iex
```

Both scripts ask for the profile. Set `DOTFILES_PROFILE=work` (Linux:
`curl … | DOTFILES_PROFILE=work bash`) to skip the question.

On a work machine where mise or winget installs aren't approved yet, skip the
bootstrap script. Install chezmoi however is allowed, then run
`chezmoi init --apply khartson` and choose `work`.

The bootstrap scripts only install mise (and, on Windows, git and pwsh), then
run `chezmoi init --apply khartson` through mise. The repo is cloned to
`~/.local/share/chezmoi`. If chezmoi is already installed, running that command
directly does the same thing. On Windows, pwsh must be installed first,
because the setup scripts run under it.

On Linux, if `zsh` isn't your login shell yet, run `chsh -s $(which zsh)` and
open a new terminal so `.zshrc` (and therefore `mise`/`starship`) activates.
On a machine where you use coding agents, apply skills with `dotagents install`.

## Day to day

```bash
chezmoi edit ~/.zshrc     # edit the source, then:
chezmoi apply             # write changes to ~
chezmoi cd                # shell in the source repo to commit/push
chezmoi update            # pull + apply on other machines
mise upgrade              # update tools
```

Bump language versions by editing `home/dot_config/mise/config.toml`. The next
`chezmoi apply` runs `mise install`.

## Migrating a machine set up with the old Stow layout

```bash
cd ~/dotfiles && stow -D zsh git tmux mise starship agents   # remove symlinks
curl -fsSL https://raw.githubusercontent.com/khartson/dotfiles/master/install.sh | bash
rm -rf ~/dotfiles                                             # once happy
```

The old `~/.oh-my-zsh` git clone is replaced by the chezmoi-managed archive.
