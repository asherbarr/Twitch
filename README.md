<p align="center">
  <img width="200" height="233" alt="glitch_flat_purple" src="https://github.com/user-attachments/assets/9a27eb3b-5f53-4b23-b9c2-3bbd7335db23" />
</p>



# Twitch

Windows Standalone desktop wrapper for Twitch built with C# (WinForms + WebView2, .NET Framework 4.x x64) and Discord Rich Presence support.

## Install Modes
- **Standard Install (`TwitchStandalone-Setup.exe` / `TwitchStandalone-Setup.msi`):** Installs per-user under Windows with shortcuts and uninstaller support.
- **Portable Mode (`TwitchStandalone-Portable.zip`):** Runs self-contained. When `portable.flag` is placed next to the `.exe`, WebView2 stores its profile in a local `UserData` folder instead of `%LOCALAPPDATA%`.

## Silent / CLI Flags (Installer)
- `/install` — Standard installation
- `/portable` — Portable installation
- `/uninstall` — Remove installation
- `/silent` — Run without interactive prompts

## Screenshots

| Preview |
| :---: |
| <img width="2492" height="1420" alt="Screenshot 2026-12-28 162105" src="https://github.com/user-attachments/assets/b8d21380-ce09-42fc-a669-3397c974838b" /> |

## Downloads
See the **Releases** tab (`v1.0.0`) for `TwitchStandalone-Setup.exe`, `TwitchStandalone-Setup.msi`, and `TwitchStandalone-Portable.zip`.
