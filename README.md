![CubyDesk](https://www.cubydesk.com/assets/img/logo.png)

# CubyDesk for Windows

Official release downloads for **CubyDesk**, a desktop app by TinyDev. This repository holds installable builds only — no source code.

**One desktop can't hold your whole life.** CubyDesk is a desktop-profile manager for Windows (64-bit). Work, play and life each get their own desktop: a separate folder, its own wallpaper, and its own saved icon layout. Switch from the corner widget, the tray, or a global hotkey — leaving saves everything, coming back puts every icon exactly where you left it.

Product page: <https://www.cubydesk.com>

![Three desktops side by side: one cluttered with icons, two kept clean](https://www.cubydesk.com/assets/img/desktops-grid-wide.jpg)

---

## Download

Open [Releases](https://github.com/tinydev2026z/cubydesk/releases) and grab the newest build.

- **`cubydesk-<version>.zip`** — portable: extract and run, nothing else is installed
- **`cubydesk-<version>.x64.msi`** — installer: installs for all users and registers an entry in *Add or remove programs*

Both are Windows x64 only. There is no 32-bit build.

> Builds are published here starting with the current release train; until then the Releases page is empty and the product page carries the download entry.

## Install

1. Extract the zip into a folder such as `C:\CubyDesk`. Do not run the app from inside the zip.
2. Start `cubydesk.exe`.
3. Windows SmartScreen may show *"Windows protected your PC"* because the build is not code-signed. Pick **More info → Run anyway**.

## Verify the download

Each release page lists the file's SHA-256. To check a file yourself, run in Command Prompt:

```bat
certutil -hashfile C:\CubyDesk\cubydesk-1.64.zip SHA256
```

Compare the output with the hash printed on that release's page.

## Requirements

| | |
| --- | --- |
| OS | Windows 10 or Windows 11, **64-bit (x64)** |
| Disk | About 40 MB free, plus room for the backup mirror of your desktop |
| Desktop files | `%USERPROFILE%\cuby-desk` by default, or any empty folder you choose |
| App state and logs | `%LOCALAPPDATA%\CubyDesk` |
| Network | Only the free tier's daily ad check and licence registration; everything else works offline |

---

## Features

### Desktops and switching

| | |
| --- | --- |
| **Desktops as scenarios** | Every desktop gets its own folder — nothing bleeds between profiles |
| **One-click switching** | Corner widget, global hotkey `Alt` + `←` / `→`, or the system tray |
| **Per-desktop wallpaper** | Each desktop keeps its own wallpaper (JPG / PNG / BMP / WebP), applied on switch; leave it unset to follow Windows |
| **Album and list views** | A preview card per desktop with its icon count, or a compact list you can reorder |

### Layout and backup

| | |
| --- | --- |
| **Layout restored exactly** | Real files, shortcuts and system icons are recorded by coordinate, replayed on return, then read back to verify |
| **5 position snapshots** | Each desktop keeps its 5 most recent layouts, so a scrambled desktop rolls back |
| **Automatic backup** | The desktop is checked every 2 seconds while running and mirrored to a local backup folder |
| **Backup export / import** | Pack a whole desktop into one ZIP, move it to another machine, restore it later |
| **Large-file cleanup** | Finds what's eating space on the desktop, moves it where you choose, leaves a shortcut behind |

![Icons returning to their recorded positions](https://www.cubydesk.com/assets/img/restore.jpg)

### Notes and moving files

| | |
| --- | --- |
| **Notepad** | Quick notes with text and pasted images; `Alt` + `+` opens it from anywhere |
| **Send to desktop** | Move files between profiles, choosing copy or move and front or back in one pass |
| **Start with Windows** | Launches at logon, and can be turned off in settings |
| **Lives in the tray** | Minimises to the notification area and stays out of the way |

### Interface

| | |
| --- | --- |
| **10 UI languages** | 简体中文, English, Português, Français, 한국어, 日本語, ខ្មែរ, ไทย, ລາວ, Tiếng Việt — matched to your system language on first run |
| **Font size steps** | Adjustable type size for projectors and large screens |
| **Complex-script support** | Khmer, Thai and Lao render with correct cluster shaping, nothing clipped |
| **Quiet visual design** | Black-white-grey palette, compact type, 4-pixel radii — same rhythm as Windows itself |

![The management page](https://www.cubydesk.com/assets/img/manage.jpg)

## Your data stays local

File names, file contents and icon layouts all live in the storage folder you chose. Nothing is uploaded.

Note bodies, note images and backup packs are written to disk encrypted (AES-256-GCM), so opening the files by hand shows nothing readable.

Only two things reach the server: the free tier's daily ad check and licence registration. They send nothing but your machine key and the app version.

## Get started

1. **Pick a storage folder** — one root for all desktops. Defaults to `%USERPROFILE%\cuby-desk`, any drive works.
2. **Let it migrate** — CubyDesk checks large files and write access, moves your current desktop files in, and records the icon coordinates as the baseline.
3. **Switch whenever you like** — corner widget, hotkey or tray. Switching out saves, switching in restores.

## Free and VIP

| | Free | VIP |
| --- | --- | --- |
| Price | $0 · forever | One-time, per machine |
| Desktops | 3 | Unlimited |
| All features above | ✅ | ✅ |
| Ads | One 30-second ad per day unlocks that day | No ads, permanently |
| Renewals | — | No subscription, no renewal |

VIP is priced by number of machines:

| Machines | 2 | 3 | 5 | 10 | 20 | 50 |
| --- | --- | --- | --- | --- | --- | --- |
| Total | $5.98 | $7.49 | $11.99 | $21.99 | $43.99 | $99.99 |
| Per machine | $2.99 | $2.50 | $2.40 | $2.20 | $2.20 | $2.00 |

Licence keys are bound to the machine, one key per machine. After a reinstall, redeeming on the same machine gives the key back.

Buy: <https://www.cubydesk.com/buy.html> · Redeem a key: <https://www.cubydesk.com/redeem.html>

## FAQ

**Does it work on Windows 10?**
Yes — Windows 10 and Windows 11 both work, and both need the 64-bit edition. No features are missing on either one.

**Will it delete my desktop files?**
Nothing is deleted. Files move between your storage folder and the Windows desktop, and when something with the same name already exists, the existing one is kept rather than overwritten. If you uninstall CubyDesk, your files remain in the storage folder.

**Do my icons end up out of order after switching?**
CubyDesk records the coordinates of real files, shortcuts and system icons, restores them from that record, and reads them back to confirm. If verification fails the record is kept, so you can restore again.

**What are the free ads?**
Watch one 30-second ad and the day is unlocked. VIP removes ads permanently.

**Does it work offline?**
Yes. Switching, layout restore, notepad and backup are all local. Offline, the ad gate and licence check fall back to local values and resume when you reconnect.

**Why does Windows warn me before running it?**
The builds are not code-signed yet, so SmartScreen shows a warning on first run. Choose **More info → Run anyway**.

**How do I uninstall?**
Remove it from Windows *Settings → Apps*, or delete the folder if you used the portable build. Your desktop files stay in the storage folder you chose.

## Links

- Website: <https://www.cubydesk.com>
- Releases: <https://github.com/tinydev2026z/cubydesk/releases>
- Support and order checks: tinydev2026@gmail.com

## License

Proprietary · © 2026 CubyDesk · Made by an independent developer.
