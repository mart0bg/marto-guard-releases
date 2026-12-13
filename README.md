<p align="center"><img src="icon.png" width="128" alt="Lynx Defender"></p>

# Lynx Defender

**Sees what other scanners miss.** PC protection, a security check-up and a safe cleaner for Windows 10 and 11 that
works *together with* Microsoft Defender, never against it. Formerly **Marto Guard**.

By Martin Kuzmanov. This repository holds only the downloads.

## Install

**PowerShell (recommended, no download warnings):** open PowerShell and paste

```powershell
irm https://github.com/mart0bg/marto-guard-releases/releases/latest/download/install.ps1 | iex
```

It downloads the newest setup from this page, checks its SHA-256 checksum and that it is signed by the author, and
only then starts it. [Read the script first](https://github.com/mart0bg/marto-guard-releases/releases/latest/download/install.ps1),
as you should with any command like this.

**Or download** `Lynx-Defender-Setup.exe` from the [latest release](https://github.com/mart0bg/marto-guard-releases/releases/latest).
Windows may show "Windows protected your PC" because the app is new: click *More info → Run anyway*.

Installing over Marto Guard keeps your settings, Quarantine and Never touch list.

## What it does
- **Deep scan**: files planted in Windows folders, drivers that installed themselves and vanished, Defender being
  switched off or given exclusions, spoofed network IDs, Discord / Firefox hijacks, hidden system hooks.
- **Activity**: programs hiding from Task Manager, and programs that close the moment you look.
- **Smart scan**: everything that starts with Windows, checked with Microsoft Defender and public malware databases.
- **Security check-up** with fixes you can undo, **Live Guard**, a restorable **Quarantine**, and a **cleaner**.
- Never touches games or anti-cheats.

## Help and privacy
- Problems or questions: [open an issue](https://github.com/mart0bg/marto-guard-releases/issues).
- [Privacy policy](PRIVACY.md): no account, no ads, no tracking.
