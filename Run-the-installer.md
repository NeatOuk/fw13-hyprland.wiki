# Run the installer

Open a terminal (in GNOME: **Ptyxis**) and run:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/NeatOuk/fw13-hyprland/main/install.sh)
```

Run it as **your normal user**, not root: it asks for your sudo password when it needs it. It's safe to run again at any time.

Prefer to read it first? Clone it and look around:

```bash
git clone https://github.com/NeatOuk/fw13-hyprland
cd fw13-hyprland
./install.sh --print-plan   # every group, package and step; changes nothing
./install.sh
```

## What happens, step by step

| Step | What you see | What you do |
|---|---|---|
| Preflight | Checks Fedora 44+, not Atomic, not root | Answer **Continue?**, then your sudo password once |
| Groups | The optional groups, all ticked | Enter keeps them; see [[Choose what to install]] |
| Repositories | RPM Fusion, the Hyprland COPR, VS Code, mise, and the vendors of the groups you picked | |
| Packages | One big dnf transaction: the longest part | Wait |
| Builds | Citadel and Ghostty are compiled; Telegram and Claude Desktop are repackaged as RPMs: a few minutes | Wait |
| Login | greetd + tuigreet set up; GDM/SDDM disabled, not removed | |
| Fingerprint | Turned on for sudo, login and polkit | |
| Wallpapers | 20 pictures from the ML4W collection into `~/Pictures/Wallpapers` | |
| Dotfiles | chezmoi asks for the optional keys, input hidden | Paste them, or press Enter to skip |
| Tools | mise (node, chezmoi, starship, uv, kubectl, lazygit, OpenCode, Pi), Claude Code | |
| Shell | | Pick bash, zsh or fish |
| Last questions | | **Enroll a fingerprint now?** (touch the sensor about 10 times), **Set up Timeshift snapshots now?** (yes is a good idea), a firmware update check |
| Report | `~/.local/state/fw13-hypr/install-report.txt`: packages added, total size, the largest 25 | |

If anything fails, fix what it says (often the network) and run the same command again: it picks up where it stopped.

## Useful options

| Option | Effect |
|---|---|
| `--minimal` | Core desktop only, no optional groups |
| `--with=games,ai` / `--without=warp` | Add or leave out groups |
| `--print-plan` | Show what would be installed, change nothing (needs a clone) |
| `--yes` | No questions: your saved group choice (or all groups) |
| `--user-only` | Only the per-user part: dotfiles, tools, shell |
| `KEEP_DM=1 ./install.sh` | Keep GDM/SDDM as the login screen instead of tuigreet |

Next: [[Choose what to install]], or reboot and go to [[First login]].
