# dotfiles

My dotfiles.

Cross platform for Linux/Windows, managed with [chezmoi](https://www.chezmoi.io/) and [mise](https://mise.jdx.dev/).

## Installation/Initialization 


> [!warning] `tar` `gzip` `xz` `unzip` `git` `curl` are requisite if running on a minimal image 


Linux (needs `curl`, plus `git` or `sudo apt-get`):

```bash
curl -fsSL https://raw.githubusercontent.com/khartson/dotfiles/master/install.sh | bash
```

Windows (needs winget):

```powershell
irm https://raw.githubusercontent.com/khartson/dotfiles/master/install.ps1 | iex
```
 
### Environment 

#### Setting profiles 

`DOTFILES_PROFILE`

Can be set to `home` or `work`. Prompted by initial install, or set to skip.

## Common Operations 

### Day to day

```bash
chezmoi edit ~/.zshrc     # edit the source, then:
chezmoi apply             # write changes to ~
chezmoi cd                # shell in the source repo to commit/push
chezmoi update            # pull + apply on other machines
mise upgrade              # update tools
```

Bump language versions by editing `home/dot_config/mise/config.toml`. The next
`chezmoi apply` runs `mise install`.

### Adding a tool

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

### Migrating a machine set up with the old Stow layout

```bash
cd ~/dotfiles && stow -D zsh git tmux mise starship agents   # remove symlinks
curl -fsSL https://raw.githubusercontent.com/khartson/dotfiles/master/install.sh | bash
rm -rf ~/dotfiles                                             # once happy
```

## Setup scripts

Run during `chezmoi apply`:

1. `run_once_before_00-backup`: on the first apply, moves pre-existing regular files at managed paths to `*.bak.<timestamp>`.
2. `run_onchange_before_10-packages`: installs zsh (apt) and mise on Linux, or git and mise (winget) on Windows. Home profile only.
3. Files and externals are written.
4. `run_onchange_after_20-mise-install`: runs `mise trust` + `mise install`. It re-runs automatically whenever the shared settings or the profile's tool list change, and is skipped if mise isn't installed.
5. `run_once_after_90-next-steps`: prints follow-up hints.
