# Alano Link — Official Releases & Downloads

> **Real-time frame bridge between Adobe After Effects and DaVinci Resolve.**

---

## ⚡ Overview

**Alano Link** is a post-production workflow bridge. It brings live compositions from Adobe After Effects into the DaVinci Resolve timeline, without rendering intermediate files. Playback speed depends on the composition, the project settings and your hardware.

---

## 💻 Requirements

| | Windows | macOS |
| :--- | :--- | :--- |
| **System** | Windows 10 / 11 (x64) | macOS 12 or later, Apple Silicon (ARM64) |
| **DaVinci Resolve** | 16 or later, free or Studio | 16 or later, free or Studio |
| **After Effects** | 2022 or later | 2022 or later |

You also need an Alano Tools account. The Launcher is where you sign in and activate your access.

---

## 🚀 Recommended Installation: Alano Tools Launcher

The **Alano Tools Launcher** installs and updates Alano Link for you:

- **Windows 10/11 (x64)**: [AlanoTools-Setup.exe](https://dl.alanotools.com/launcher/latest/windows-x64/AlanoTools-Setup.exe)
- **macOS Apple Silicon (ARM64)**: [AlanoTools.dmg](https://dl.alanotools.com/launcher/latest/macos-arm64/AlanoTools.dmg)

1. Download and open the installer. Your system will show a warning the first time; see [System warnings](#%EF%B8%8F-system-warnings) below.
2. Sign in with your Alano Tools account.
3. Close After Effects and DaVinci Resolve, then install Alano Link from the Launcher.

---

## 📦 Direct Plugin Downloads (Latest Stable Release)

For manual installation:

| Platform | Architecture | Version | Package |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 | 1.1.2 | [`alano-link-v1.1.2-windows-x64.zip`](https://dl.alanotools.com/alano-link/v1.1.2/windows-x64/alano-link-v1.1.2-windows-x64.zip) |
| **macOS** | Apple Silicon (ARM64) | 1.1.1 | [`alano-link-v1.1.1-macos-arm64.zip`](https://dl.alanotools.com/alano-link/v1.1.1/macos-arm64/alano-link-v1.1.1-macos-arm64.zip) |

Before you start, [check the file](#%EF%B8%8F-verification--integrity), extract the whole `.zip` to a folder, and close After Effects and DaVinci Resolve.

**Windows**: open PowerShell as administrator, from your own user account, in the extracted folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

**macOS**: open Terminal in the extracted folder and run the command below. It may ask for your administrator password.

```bash
bash install.sh
```

---

## ⚠️ System Warnings

The current packages do not carry a Microsoft or Apple developer certificate, so your system will warn you that it does not recognize the publisher. Only continue if the file came from the links on this page and its SHA-256 matches.

- **Windows**: SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**. The administrator prompt will show an unknown publisher.
- **macOS**: the system may say that it cannot verify the app. Close the message, open **System Settings → Privacy & Security** and click **Open Anyway**. On older versions of macOS, right-click the app and choose **Open**.

---

## 🛡️ Verification & Integrity

Calculate the SHA-256 of the file you downloaded and compare it with the table.

| File | SHA-256 |
| :--- | :--- |
| `alano-link-v1.1.2-windows-x64.zip` | `faac95a9164089e59b39ef04aa15d95db2c60817afaeadf17ab4ae0fb39fcde4` |
| `alano-link-v1.1.1-macos-arm64.zip` | `912559a57cdde6f754b7b7e338816372724f440005dd34e2b1a98fa6e4ba15bf` |

**Windows (PowerShell):**

```powershell
Get-FileHash .\alano-link-v1.1.2-windows-x64.zip -Algorithm SHA256
```

**macOS (Terminal):**

```bash
shasum -a 256 alano-link-v1.1.1-macos-arm64.zip
```

If the values differ, delete the file and download it again. Upper and lower case letters do not matter. The Launcher installer hashes are in the [Launcher repository](https://github.com/Alano-Tools/alano-tools-launcher-releases#%EF%B8%8F-verification--integrity).

---

## 🗄️ Archive

Current downloads come from `dl.alanotools.com`. This GitHub repository is an archive: previous versions and their notes are in the [Releases tab](https://github.com/Alano-Tools/alano-link-releases/releases). For everyday use, install the latest version.

---

## 📄 Terms & Licensing

Alano Link is commercial proprietary software developed by **Alano Tools**.  
All rights reserved. For licenses, documentation, and customer support, visit [alanotools.com](https://www.alanotools.com).
