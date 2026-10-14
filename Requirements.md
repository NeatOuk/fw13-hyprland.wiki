# Requirements

## Laptop

| | Status |
|---|---|
| **Framework Laptop 13, AMD Ryzen AI 300** (HX 370 / 365 / 350) | ✅ The target: tested on an HX 370 (Radeon 890M, MediaTek MT7925 Wi-Fi/BT) |
| Framework Laptop 13, AMD Ryzen 7040 | ⚠️ Should work (same EC, `framework_tool` and AMD stack), not tested |
| Framework 13 Intel, Framework 12, Framework 16 | 🤝 Not supported yet: no Intel tuning, nothing tested on the 12 or 16. **Pull requests are welcome**: see [CONTRIBUTING.md](https://github.com/NeatOuk/fw13-hyprland/blob/main/CONTRIBUTING.md) |
| Other laptops | ❌ Not supported: the Framework-only parts are hidden or skipped |

## Fedora

| | Status |
|---|---|
| **Fedora 44 or newer**: Workstation (GNOME), KDE Plasma, any spin, or Minimal | ✅ |
| Fedora Atomic (Silverblue, Kinoite…) | ❌ The installer stops: packages can't be layered this way |
| Fedora 43 or older, other distributions | ❌ Hyprland comes from a COPR that only builds for Fedora 44+ |

**Recommended:** Fedora **Workstation** with the default btrfs layout and disk encryption on. On Minimal (no GNOME or KDE) the installer warns you: Hyprland alone has no file mounting, printing or document viewers. Add GNOME first with `sudo dnf group install workstation-product-environment`.

## Before you run it

- **Power:** plug the laptop in. Several GB get downloaded (Ollama with its ROCm libraries alone is about 5 GB).
- **Network:** Wi-Fi is fine. USB tethering from a phone works as a fallback.
- **Optional keys**, all of which can be left blank and added later in Settings → My Framework:
  - Chromium sign-in keys (`GOOGLE_API_KEY`, client ID, client secret)
  - a restic backup repository and its password (keep the password in a password manager)
  - an Ollama Cloud API key

Next: [[Install Fedora]] or, if Fedora is already installed, [[Run the installer]].
