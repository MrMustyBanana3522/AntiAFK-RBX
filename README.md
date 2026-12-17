# AntiAFK-RBX (unofficial fork)

An unofficial fork of [AntiAFK-RBX](https://github.com/Agzes/AntiAFK-RBX) by Agzes, based on v4.1.0. Not affiliated with Agzes or Roblox.

## Changes in this fork

- Optional **Close When Roblox Closes** setting. Once Roblox has been detected running, AntiAFK-RBX waits about 10 seconds after all Roblox processes close, then exits cleanly. This helps avoid closing during a rejoin or restart.
- Optional **Skip Anti-AFK on Home Menu** setting. It skips anti-AFK actions when the Roblox client is detected on the home screen. If the state cannot be determined, actions continue as usual. Skipped actions appear in the Activity log. Best with one Roblox window.
- A minimize button. The window close button exits AntiAFK-RBX completely instead of minimizing it to the tray.

Both new settings were added by MustySHH. Everything else was made by [Agzes](https://github.com/Agzes).

## Download

See [Releases](https://github.com/Musty3522/AntiAFK-RBX/releases) for downloads.

> If AntiAFK-RBX reports a missing Microsoft C++ runtime DLL at startup, install the [Microsoft Visual C++ Redistributable](https://aka.ms/vc14/vc_redist.x64.exe) (x64).

## Build

Requires Windows and Visual Studio 2026 with the **Desktop development with C++** workload, the **v145** MSVC platform toolset, and a Windows SDK. Open **Developer PowerShell for Visual Studio 2026** at the repository root, then run:

```powershell
msbuild AntiAFK-RBX.sln /p:Configuration=Release /p:Platform=x64
```

## Updates and announcements

Update checks and announcement messages continue to come from the [original Agzes project](https://github.com/Agzes/AntiAFK-RBX). An update shown by the app may not include this fork's changes. Fork-specific downloads are on this repository's Releases page.

## Disclaimer

Anti-AFK tools may break Roblox's rules. Use at your own risk.

## Credits and license

Original project by Agzes. MIT License; see [LICENSE](LICENSE).

<p align="center">Claude.</p>
