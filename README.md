# Xenr Tweaks

A free gaming optimizer for Windows 10 and 11, with a built-in game launcher. By veNoz-Z.

**[Download version 1.1.0](https://github.com/veNoz-Z/XenrTweaks/releases/tag/v1.1.0)** (official link)

## What it does

- **Tweaks** for performance, privacy, services, network, GPU and power. Each shows its trade-off and whether it is really on.
- **Undo**: old values are saved before a tweak changes them.
- **Games**: finds your Steam, Epic and Riot games. Optional boost while playing, restored when you close the game.
- **Live dashboard**: CPU, RAM, GPU and video memory.
- **Tools**: Deep Clean, Debloater, DNS switcher and Windows repair tools.

## Start

1. Run `XenrTweaks.exe` and accept the administrator prompt.
2. Use the account you use daily: per-user settings apply to the account running the app.

The app is unsigned, so Windows SmartScreen or antivirus may warn you. Only continue if you downloaded it from the official link and the SHA-256 matches `SHA256.txt`:

```powershell
Get-FileHash .\XenrTweaks.exe -Algorithm SHA256
```

## Before you apply anything

- Back up important files and keep "Restore point first" ticked.
- Read each trade-off. Some tweaks lower Windows security or turn off features.
- Change a few things at a time, so you know what caused a problem.

## Undo

- Flip a switch off, or use **Backup & Undo**.
- Deep Clean deletions **cannot** be undone. Removed apps are not restored by Undo.
- Deleting the exe does not undo tweaks. Undo them first.

## Games and anti-cheat

The launcher only reads which games are installed and starts them through their own launchers. It does not change game files, inject into games or read their memory. Game names belong to their owners, and Xenr Tweaks is not affiliated with Valve, Epic Games or Riot Games. Still, there is **no guarantee** that a game or anti-cheat will not ban you. We are not responsible for bans or lost accounts.

## Privacy

No telemetry, and your data is not uploaded. Backups and a log stay in `C:\ProgramData\XenrTweaks`. Read a bug report before you send it.

## Help

Use **Report a bug** in the app, or email cyroisp.xx@proton.me.

No performance gain is guaranteed. See [LICENSE.txt](LICENSE.txt).
