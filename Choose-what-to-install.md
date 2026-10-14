# Choose what to install

The **core desktop** is always installed: Hyprland, the bar, the text login, fonts, the theme, Framework tools, backups, codecs, VPN support, kitty, GNOME Files, Chromium and VS Code.

Everything below is an **optional group**. The installer lists them once with all ticked; untick what you don't want. Your choice is saved in `~/.config/fw13/install-groups-off`, so a group added in a later version is installed by default.

| Group | What it adds | Size |
|---|---|---|
| `games` | Steam, Lutris, gamescope, MangoHud, GameMode | large |
| `ai` | Ollama for local models (Jarvis and OpenCode also work with remote servers without it) | ~5 GB with ROCm |
| `android` | adb/fastboot and scrcpy phone mirroring | small |
| `remote` | Remote Desktop Manager (Devolutions) | ~1.2 GB |
| `warp` | Cloudflare WARP, the Cloudflare page of the bar's shield | small |
| `firewall` | Citadel outbound firewall, built from source | small |
| `messaging` | Telegram Desktop, official build | small |
| `ghostty` | Ghostty terminal, built from the official release | small |
| `database` | DBeaver CE | ~120 MB |
| `claude-desktop` | Claude Desktop (Anthropic's official build as an RPM) with QEMU for Cowork | ~700 MB |
| `localsend` | LocalSend file sharing (Flathub) | small |

From the command line:

```bash
./install.sh --minimal                 # core only
./install.sh --with=games,ai           # add groups
./install.sh --without=games,remote    # leave groups out
./install.sh --print-plan --minimal    # see the result first
```

Leaving a group out later **doesn't remove** what's already installed. To remove an app, use **Settings → Apps → Uninstall…**; the installer then skips it on later runs.

Next: [[First login]].
