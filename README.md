# ZyGuard Lens

ZyGuard Lens is a Windows anti-cheat scanner for Minecraft server staff. It examines a running Minecraft Java session for signs of injected clients, suspicious mods, and mouse macros, then saves the findings for staff review.

**[Download Zyguard-Lens.exe](https://github.com/PotFasterFiji/Zyguard-Lens/releases/latest/download/Zyguard-Lens.exe)** · [Release notes](https://github.com/PotFasterFiji/Zyguard-Lens/releases/latest)

## What it checks

| Area | What ZyGuard reviews |
| --- | --- |
| **Clients and mods** | Minecraft process memory and mod files for known cheat signatures and suspicious indicators. |
| **Injectables** | Loaded DLLs, executable memory, and related process evidence for signs of injection. |
| **Mouse macros** | Click timing and, when supplied, mouse profile exports or server replay data. |

## Quick start

**Requires:** Windows 10 or 11 (64-bit), .NET Framework 4.8, and administrator access.

1. Run **Zyguard-Lens.exe** and accept the Windows elevation prompt.
2. Select the Minecraft Java process and click **Scan**.
3. Open a finding to see why it was flagged and review its supporting evidence.

Reports are saved as JSON, text, and HTML in the **reports** folder beside the EXE.

## Reviewing results

Use findings to guide the screenshare. Check a flag against the evidence and the player's mod setup before making a moderation decision.
