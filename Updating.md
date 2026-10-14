# Updating

| What | How |
|---|---|
| **Everything** (packages, dotfiles, tools, pinned apps) | Run the installer one-liner again. It pulls the latest version into `~/.local/share/fw13-hypr` and only adds what's missing (in your own clone: `git pull && ./install.sh`) |
| Fedora and Hyprland packages | The update notice's **Update now**, Settings → System → **Snapshot + update…**, or `sudo dnf upgrade` |
| Dotfiles only | `chezmoi update` (your `~/.config/hypr/local.lua` is never overwritten) |
| Claude Code | Updates itself; `claude update` to force it |
| Claude Desktop, Telegram, Ghostty, DBeaver, scrcpy | Pinned versions: they update when you re-run the installer after a new fw13-hyprland release |
| BIOS and firmware | Settings → System → Firmware updates, or `fwupdmgr refresh && fwupdmgr update` |

**Update now** takes a Timeshift snapshot first, so a bad update can be rolled back (see [[Troubleshooting]]).

Release notes: [Releases](https://github.com/NeatOuk/fw13-hyprland/releases).
