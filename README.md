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
| <img width="446" height="204" alt="image" src="https://github.com/user-attachments/assets/d0b92090-c1a9-4e21-8d0a-5a797d579251" /> |

## Downloads
See the **Releases** tab (`v1.0.0`) for `TwitchStandalone-Setup.exe`, `TwitchStandalone-Setup.msi`, and `TwitchStandalone-Portable.zip`.
