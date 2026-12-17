# dev_workstation

An Ansible playbook for automated workstation setup.

> Hobby project. Run at your own risk. Fork freely.

[![CI](https://github.com/qovert/dev_workstation/workflows/CI/badge.svg)](https://github.com/qovert/dev_workstation/actions)

## Supported platforms

| Platform | Status |
|---|---|
| Fedora 41+ | Primary |
| Fedora Silverblue 41+ | Primary |
| macOS (Apple Silicon / Intel) | Secondary |

## Quick start

Do not invoke `bootstrap.sh` or `ansible-playbook` with `sudo`; run as your regular user and let `--ask-become-pass` escalate only the tasks that require root.

### Fedora

```bash
sudo dnf install ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook main.yml -i localhost, -c local --ask-become-pass
```

### Fedora Silverblue

`pip` and `pipx` are not included in the base Silverblue image. Layer `pipx` onto the host first, then reboot:

```bash
sudo rpm-ostree install pipx
systemctl reboot
```

After rebooting, run the bootstrap script **from the host** (not from inside a toolbox):

```bash
bash bootstrap.sh
```

The script installs Ansible via `pipx`, installs Galaxy dependencies, and runs the playbook. It will prompt for your sudo password to handle `rpm-ostree` layering and Flatpak setup.

### macOS

```bash
pip3 install ansible
ansible-galaxy collection install -r requirements.yml
ansible-galaxy role install -r requirements.yml
ansible-playbook main.yml -i localhost, -c local --ask-become-pass
```

## Configuration

Personal values go in `config.yml` (git-ignored, not committed):

```bash
cp default.config.yml config.yml
# edit config.yml
```

The minimum required setting:

```yaml
github_username: "your-github-username"
```

Alternatively, export `GITHUB_USERNAME` in your shell and skip `config.yml` entirely.

All other values in `default.config.yml` are reasonable defaults — override only what you need in `config.yml`.

## What it does

### All platforms
- Installs a pinned, SHA-256-verified release of [chezmoi](https://www.chezmoi.io/) (Linux) or via Homebrew (macOS) and initialises it from `github.com/<github_username>/dotfiles`
- Installs a pinned, SHA-256-verified oh-my-posh binary (Linux: `~/.local/bin`) and downloads its themes

### Fedora
- Bootstraps DNF Python bindings (`python3-libdnf5`) for Ansible on Fedora 41+ when missing
- Adds repositories with verified GPG key fingerprints: Microsoft (PowerShell/dotnet), VS Code, 1Password, RPM Fusion (free + nonfree)
- Upgrades the core group for AppStream metadata
- Installs DNF packages (see `fedora_packages` in `default.config.yml`)
- Adds Flathub (system + user remotes) and installs Flatpak apps per-user
- Creates the toolboxes listed in `toolboxes` (name + optional image, Fedora or Arch; with no image it uses the Fedora
  toolbox for the host's release) if they're missing, and installs
  `toolbox_common_packages` plus each box's own `packages` with dnf or pacman. It never removes or recreates a
  container. It also compiles ghostty's terminfo into `~/.terminfo` so `TERM=xterm-ghostty` works inside them.
  The tasks don't need sudo

### Fedora sway session (`configure_sway: true`)
- Works on Fedora Sway Spin or alongside GNOME on Fedora Workstation; installs sway, `sway-systemd`, waybar, fuzzel,
  `SwayNotificationCenter` (`swaync`), swaylock/swayidle, cliphist, `swappy`, `gamemode`, JetBrains Mono + Papirus icons,
  both `wlr` and `gtk` portals, and a pinned SHA-256-verified [yazi](https://yazi-rs.github.io/) binary (`~/.local/bin`)
- On Fedora 45+, installs and enables the `oo7-daemon` Secret Service user unit. F45 replaced gnome-keyring with oo7,
  which nothing starts outside GNOME, so without it libsecret apps (e.g. 1Password's 2FA token) can't store secrets.
  GDM's packaged `pam_oo7` then unlocks the keyring with the login password
- Applies dark GTK/portal theme defaults (`prefer-dark`, `Adwaita`, `Papirus-Dark`) via `gsettings`
- Adds the lizardbyte COPR with GPG fingerprint verification and `includepkgs=Sunshine` and installs
  [Sunshine](https://github.com/LizardByte/Sunshine) for Moonlight streaming, with uinput access for remote input
- Hardens `firewalld` (`sway_configure_firewall: true`): sets the default/LAN zone to `drop` (preserving IPv6 NDP, with a
  Tailscale/local SSH lockout guard), binds `tailscale0` to a dedicated `tailscale` zone, allows SSH and Sunshine
  streaming ports only on `tailscale0`, and keeps the Sunshine Web UI (`47990/tcp`) localhost-only
- Optional (`sway_enable_wayvnc: true`): installs [wayvnc](https://github.com/any1/wayvnc), sets up password (PAM) auth,
  opens `5900/tcp` on the `tailscale` zone, and generates its 4096-bit RSA key as a VNC fallback with clipboard sync.
  Off by default; its `exec` in the sway config is commented out
- The sway, waybar and Sunshine configs, the `remote-on`/`remote-off` scripts, and the systemd user units live in the
  chezmoi dotfiles. They run `~/.config/autostart` under sway, start toolbox containers at login (Ptyxis can't open a
  tab in a stopped container), and run Sunshine's packaged unit in the sway session only, restarting it if it dies

After the first run: log into the "Sway" session, open `https://localhost:47990` to create the Sunshine login, and
pair Moonlight from the client. Set Moonlight's resolution to Native and enable "Capture system keyboard shortcuts" so
Super combos reach sway. When a client connects, `remote-on` moves the session to a virtual output sized for it and
turns the local monitors off; a sway reload during the session keeps that layout. `remote-off` (or Super+Ctrl+Shift+R)
restores the monitors.

### Fedora Silverblue
- Layers a minimal set of host packages via `rpm-ostree` (see `silverblue_host_packages` in `default.config.yml`)
- Creates a default Fedora toolbox and installs CLI dev tools inside it (see `silverblue_toolbox_packages`)
- Adds Flathub and installs Flatpak apps per-user, including Silverblue-specific extras (VS Code, 1Password)

### macOS
- Installs Homebrew, formulae, and casks via [geerlingguy.mac.homebrew](https://github.com/geerlingguy/ansible-collection-mac)
- Optionally installs App Store apps via `geerlingguy.mac.mas` (`configure_mas: true`)
- Configures system defaults (Dock auto-hide, icon size, VS Code key repeat)
- Manages Dock items via `geerlingguy.mac.dock`

## Feature flags

Set these in `config.yml` to enable/disable sections:

```yaml
configure_dotfiles: true   # chezmoi setup
configure_linux: true      # Fedora / Silverblue tasks
configure_gnome: false     # GNOME-specific packages (gnome-tweaks, ptyxis)
configure_macos: true      # macOS tasks
configure_mas: false       # App Store (requires prior sign-in)
configure_dock: true       # macOS Dock management
configure_sway: false      # sway session + Sunshine + firewalld (Fedora)
```

## Project structure

```
dev_workstation/
├── roles/
│   ├── packages/          # Repo setup + DNF / rpm-ostree package installation
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── fedora.yml
│   │   │   └── silverblue.yml
│   │   ├── handlers/
│   │   └── defaults/
│   ├── apps/              # Flatpak (Fedora / Silverblue)
│   │   └── tasks/
│   │       ├── main.yml
│   │       └── fedora.yml
│   ├── toolbox/           # Fedora / Arch toolbox containers
│   │   └── tasks/
│   │       ├── main.yml
│   │       ├── containers.yml
│   │       ├── container.yml
│   │       └── silverblue.yml
│   ├── sway/              # sway session, Sunshine, optional wayvnc (Fedora)
│   ├── dotfiles/          # chezmoi install, init, apply + oh-my-posh
│   │   └── tasks/
│   └── system/            # OS-level config (default shell, macOS defaults, Dock)
│       ├── tasks/
│       └── handlers/
├── .github/workflows/     # CI (lint + syntax + macOS check + Trivy)
├── bootstrap.sh           # Fresh-machine bootstrap script
├── main.yml               # Playbook entry point
├── default.config.yml     # Default configuration (commit this)
├── config.yml             # Personal overrides (git-ignored, create this)
├── requirements.yml       # Pinned Ansible collections and macOS role
└── ansible.cfg
```

## Tags

Run specific roles without executing the full playbook (user-only tags like `dotfiles` and `toolbox` do not need `--ask-become-pass`):

```bash
ansible-playbook main.yml -i localhost, -c local --ask-become-pass --tags packages
ansible-playbook main.yml -i localhost, -c local --ask-become-pass --tags apps
ansible-playbook main.yml -i localhost, -c local --tags toolbox
ansible-playbook main.yml -i localhost, -c local --ask-become-pass --tags sway
ansible-playbook main.yml -i localhost, -c local --tags dotfiles
ansible-playbook main.yml -i localhost, -c local --ask-become-pass --tags system
```

## Linting / CI

```bash
yamllint .
ansible-lint
ansible-playbook main.yml --syntax-check
```

## License

MIT
