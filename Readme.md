<div align="center">

<img src="spoon.png" alt="Unarc Fixer Logo" width="120" height="120">

# 🥄 Unarc.dll Error -11 Fixer

**A single-file Win32 GUI diagnostic & safe repair tool for `unarc.dll returned an error code: -11`**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Language](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Win32 API](https://img.shields.io/badge/Win32-API-6A5ACD?logo=windows-terminal&logoColor=white)](https://learn.microsoft.com/windows/win32/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Build](https://img.shields.io/badge/build-single--file-orange.svg)](#-building)

[**⬇ Download**](#-building) · [**📸 Screenshot**](#-screenshot) · [**🎯 What it fixes**](#-what-it-fixes) · [**☕ Donate**](https://buymeacoffee.com/flamingovi)

Made by **[VertexLand](https://github.com/VertexLand)** · Powered by **[FlamingoLauncher](https://github.com/VertexLand/FlamingoLauncher/)**

</div>

---

## 📸 Screenshot

<div align="center">
  <img src="screenshot.png" alt="Unarc.dll Error -11 Fixer — main window" width="900">
</div>

---

## 🎯 What it fixes

`unarc.dll returned an error code: -11` is a **FreeArc "error writing data"** failure.  
Unlike error `-1` (which is usually **memory / pagefile pressure**), error `-11` is almost always caused by:

| Cause | How this tool helps |
|---|---|
| ❌ **Not enough free disk space** on the target or `%TEMP%` drive | ✅ Reports exact free space, warns if below threshold |
| ❌ **Read-only folder / missing permissions** | ✅ Writes a 64 MB probe file to target **and** temp |
| ❌ **Corrupted installer / archive** | ✅ Computes **SHA-256** against the checksum you paste in |
| ❌ **Filesystem damage** on the target drive | ✅ Runs `chkdsk /scan` (online, no reboot) |
| ❌ **Dying disk / SMART failure** | ✅ Queries `Get-PhysicalDisk` health |
| ❌ **Antivirus quarantining `unarc.dll` / `isdone.dll`** | ✅ Reads Defender status (read-only — **never disables AV**) |
| ❌ **Elevation missing** | ✅ Launches the installer **as Administrator** with one click |
| ❌ **Partial temp files blocking extraction** | ✅ Removes temp files older than **2 days** only |

> ⚠️ **What this tool deliberately does NOT do:**
> - ❌ It does **not** download or replace `unarc.dll` from DLL sites
> - ❌ It does **not** disable Defender real-time protection
> - ❌ It does **not** run `SFC` or `DISM` (they cannot repair a third-party decompression DLL)
> - ❌ It does **not** change the pagefile to a fixed huge size (this is a `-1` fix, not `-11`)

For `-11`, the real fix is usually **verify the archive** + **make sure the disk has room** + **run the installer elevated**. This tool checks all three, plus disk health.

---

## ✨ Features

- 🎨 **Advanced dark UI** — gradient header, custom-drawn buttons with hover, rounded cards, tooltips, live percentage progress bar
- 🏷 **Branding** — clickable *"Made by VertexLand"* and *"Powered by FlamingoLauncher"* links in the header
- ☕ **One-click Donate** button → [`buymeacoffee.com/flamingovi`](https://buymeacoffee.com/flamingovi)
- 🔍 **8 safe diagnostic checks** in one click
- 🔐 **SHA-256 verification** of the installer (BCrypt, native, no external tools)
- 🚀 **Elevated installer launch** via `ShellExecuteEx` with `runas` verb
- 📝 **Colored RichEdit log** — INFO / OK / WARN / ERROR / STEP / DONATE
- 💾 **Export log** anywhere with *Save Log*
- 🖱 **Tooltips** on every toolbar button
- 📐 **Proper resizing** with min size enforced (`1060 × 760`)
- 🌑 **Dark title bar** on Windows 10 1809+ / Windows 11
- 📄 **Single-file C** — one `.c` file, no runtime dependencies, no installer
- 🔒 **No telemetry, no uploads, no network except the Donate button**

---

## 🧪 The 8 safe checks

| # | Check | What it inspects |
|---|---|---|
| 1 | **System snapshot** | Windows version + total/free RAM |
| 2 | **Free disk space** | Target drive + `%TEMP%` drive vs. your required GB |
| 3 | **Stale temp cleanup** | Removes files older than **2 days** from `%TEMP%` and `%WINDIR%\Temp` |
| 4 | **Write-access test** | Writes + deletes a **64 MB** probe file on both drives |
| 5 | **`chkdsk /scan`** | Online filesystem scan on the target drive |
| 6 | **Disk health** | `Get-PhysicalDisk` → MediaType, HealthStatus |
| 7 | **Pagefile info** | Read-only view of pagefile allocation & usage |
| 8 | **Defender status** | `Get-MpComputerStatus` → real-time protection state |

Plus the **Verify Installer** button (SHA-256) and **Launch Installer** button (elevated).

---

## 🚀 Quick start

### 1. Download

Grab the latest `unarc11.exe` from the [**Releases**](https://github.com/VertexLand/FlamingoLauncher/releases) page.

### 2. Run as Administrator

Right-click `unarc11.exe` → **Run as administrator**.  
*(Admin is required for `chkdsk /scan` and `Get-PhysicalDisk`.)*

### 3. Fill in the fields

| Field | Example | Notes |
|---|---|---|
| **Install Path** | `D:\Games\MyGame` | Where the installer should extract |
| **Installer Path** | `D:\Downloads\setup.exe` | The failing installer |
| **Required Free GB** | `60` | Use ~**1.5×** the unpacked size |
| **Expected SHA-256** | *(paste from source)* | Optional but recommended |

### 4. Click **▶ Run All Safe Checks**

Watch the log. Green `OK` lines are good, yellow `WARN` lines need a look, red `ERROR` lines must be fixed before retrying.

### 5. Verify, then launch

- Click **✓ Verify Installer** to confirm the archive is intact
- Click **▶ Launch Installer** to run `setup.exe` **as Administrator**

---

## 🔧 Building

### Requirements

- **MSVC 2019/2022** (x64) **or** **MinGW-w64**
- Windows 10 SDK (for MSVC)


