# First login

## Reboot

A **text login screen** (tuigreet) replaces GNOME's. Type your password; **Hyprland** is preselected. **F2** switches the session to GNOME or KDE whenever you want.

## What you see

- A thin bar: the Framework gear (app launcher) on the left, clock in the middle, status icons on the right.
- Your terminal on workspace 1, Chromium on workspace 2 (or on an external monitor's workspace 1).
- A **Hardware check** notification: **Open** shows the Framework checks (CPU driver, GPU, Wi-Fi, Bluetooth, battery and charge limit, firmware, fingerprint, light sensor, suspend).
- With the firewall group: **Citadel** asks about each app's first outgoing connection. Answer **Always** or **Block**; unanswered connections stay blocked.

## Keys to start with

| Key | |
|---|---|
| **SUPER+Space** | App launcher |
| **SUPER+Return** | Terminal |
| **SUPER+I** | Settings |
| **SUPER+/** | Every shortcut, searchable |
| **SUPER+A** | Jarvis, the AI assistant |
| **SUPER+L** | Lock |

## The first hour

1. **Firmware:** `fwupdmgr update` (BIOS, Secure Boot certificates), or Settings → System → Firmware updates.
2. **Battery:** click the battery icon and turn on the **80 % charge limit**.
3. **Wallpaper:** SUPER+W; the colours follow the picture you pick.
4. **Backups:** if you skipped it, run `sudo fw-timeshift-setup`; add off-laptop backups in Settings → My Framework.
5. Try the volume and brightness keys, SUPER+. (emoji) and SUPER+= (calculator).

About 15 minutes after login `fw-health` checks the system once; it only notifies you when something needs attention.

Everything else (apps, every Settings page, the bar, all keys): [docs/APPS.md](https://github.com/NeatOuk/fw13-hyprland/blob/main/docs/APPS.md).
