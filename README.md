# 🚀 Evolution X 17.0 (Android 17) + Official Google Apps — Xiaomi Redmi Note 7 (lavender)

> **Complete step-by-step guide to flash the latest Android 17 with official Google Play Services on the Xiaomi Redmi Note 7 (codename: `lavender`, Snapdragon 660).**

[![Android](https://img.shields.io/badge/Android-17-brightgreen?style=flat-square&logo=android)](https://source.android.com/)
[![ROM](https://img.shields.io/badge/ROM-Evolution%20X%2017.0-blue?style=flat-square)](https://evolution-x.org/)
[![GApps](https://img.shields.io/badge/GApps-MindTheGapps%2017.0.0-orange?style=flat-square)](https://mindthegapps.com/)
[![Device](https://img.shields.io/badge/Device-Redmi%20Note%207%20(lavender)-red?style=flat-square&logo=xiaomi)](https://www.mi.com/)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [What You Get](#-what-you-get)
- [Prerequisites](#-prerequisites)
- [Downloads](#-downloads)
- [Step-by-Step Installation Guide](#-step-by-step-installation-guide)
- [Post-Install Verification](#-post-install-verification)
- [Troubleshooting](#-important-notes--troubleshooting)
- [Restoring to Stock MIUI](#-restoring-to-stock-miui)
- [Technical: Retrofit Dynamic Partitions](#-technical-retrofit-dynamic-partitions)
- [Credits](#-credits)

---

## 🌟 Overview

This guide documents the complete process of installing **Evolution X 17.0 (Android 17)** with **official Google Play Services** on the **Xiaomi Redmi Note 7 (lavender)**. The Redmi Note 7 uses **Retrofit Dynamic Partitions**, which requires a specific flashing procedure different from standard A/B or A-only devices.

| Property | Value |
|----------|-------|
| **Device** | Xiaomi Redmi Note 7 |
| **Codename** | `lavender` |
| **SoC** | Qualcomm Snapdragon 660 (SDM660) |
| **Architecture** | `arm64-v8a` |
| **Partition Scheme** | Retrofit Dynamic Partitions |
| **ROM** | Evolution X 17.0 (Vanilla, Unofficial) |
| **Android Version** | 17 |
| **Build ID** | `CP2A.260605.016` |
| **Security Patch** | 2026-08-01 |
| **GApps** | MindTheGapps 17.0.0 (arm64) |

---

## ✅ What You Get

- ✅ **Android 17** — Latest Android with Material You 3.0 Expressive
- ✅ **Google Play Store** — Official, fully functional
- ✅ **Google Play Services** — SMS Retriever API for banking OTP auto-fill
- ✅ **Google Account Sync** — Gmail, Drive, Photos, Chrome, YouTube
- ✅ **Play Protect Certified** — Banking apps work without security warnings
- ✅ **OTA-ready Recovery** — Built-in recovery matching the ROM

---

## 📦 Prerequisites

### Hardware
- Xiaomi Redmi Note 7 (`lavender`) with **unlocked bootloader**
- USB data cable (not charge-only)
- Windows PC (10/11)

### Software
- [Android Platform Tools (ADB & Fastboot)](https://developer.android.com/tools/releases/platform-tools)

> **⚠️ WARNING: This process will wipe all data on your phone. Back up everything first.**

---

## 📥 Downloads

| File | Size | Source |
|------|------|--------|
| `EvolutionX-17.0-*-lavender-*-Vanilla-Unofficial.zip` | ~1.87 GB | [Evolution X](https://evolution-x.org/) / [XDA Forums](https://forum.xda-developers.com/) |
| `MindTheGapps-17.0.0-arm64-*.zip` | ~547 MB | [MindTheGapps](https://mindthegapps.com/) / [GitHub](https://github.com/MindTheGapps/17.0.0-arm64/releases) |

> **⚠️ IMPORTANT: GApps version MUST match Android version!**
> Android 17 ROM → **MindTheGapps 17.0.0** only. Wrong version = no Google services.

---

## 🛠 Step-by-Step Installation Guide

### Flash Order (Critical!)

```
1. Fastboot  → Flash boot.img, recovery.img, vbmeta.img
2. Recovery  → Factory Reset / Format Data
3. Recovery  → Sideload ROM (Evolution X 17.0)
4. Recovery  → Sideload GApps (MindTheGapps 17.0.0)  ← WITHOUT rebooting!
5. Recovery  → Factory Reset / Format Data
6. Recovery  → Reboot System
```

> **⚠️ GApps MUST be flashed immediately after the ROM, before the first boot.**

---

### Step 1: Unlock Bootloader

If already unlocked, skip to Step 2.

1. Enable Developer Options: `Settings → About Phone → Tap "MIUI Version" 7 times`
2. Enable OEM Unlocking: `Settings → Developer Options → OEM Unlocking`
3. Apply at [Xiaomi Unlock](https://en.miui.com/unlock/download_en.html) (7-day wait)
4. Use Mi Unlock Tool to unlock

---

### Step 2: Boot into Fastboot Mode

1. Power off the phone
2. Hold **Power + Volume Down** for 7-10 seconds
3. Release when **FASTBOOT** bunny logo appears
4. Connect USB cable

```powershell
.\fastboot.exe devices
# Expected: 621b22e2    fastboot
```

---

### Step 3: Flash Matching Recovery

> **⚠️ You MUST use the recovery from inside the ROM zip, NOT TWRP or OrangeFox.**
> Third-party recoveries don't support this device's Retrofit Dynamic Partitions.

Extract images from ROM:
```powershell
tar.exe -xf EvolutionX-17.0-*-lavender-*-Vanilla-Unofficial.zip recovery.img boot.img vbmeta.img
```

Flash and boot into recovery:
```powershell
.\fastboot.exe flash boot boot.img
.\fastboot.exe flash recovery recovery.img
.\fastboot.exe flash vbmeta vbmeta.img
.\fastboot.exe reboot recovery
```

Expected output:
```
Sending 'boot' (65536 KB)       OKAY [  1.654s]
Writing 'boot'                  OKAY [  0.403s]
Sending 'recovery' (65536 KB)   OKAY [  1.654s]
Writing 'recovery'              OKAY [  0.442s]
Sending 'vbmeta' (8 KB)         OKAY [  0.005s]
Writing 'vbmeta'                OKAY [  0.001s]
Rebooting into recovery         OKAY [  0.000s]
```

---

### Step 4: Flash Evolution X 17.0 via Sideload

On the phone's recovery screen:
1. **Volume Down** → `Factory reset` → `Format data / factory reset` → Confirm
2. Back to main menu
3. `Apply update` → `Apply from ADB` → **Power Button**

On PC:
```powershell
.\adb.exe sideload EvolutionX-17.0-*-lavender-*-Vanilla-Unofficial.zip
```

> If "Signature verification failed" appears → Select **Yes**

Wait for completion (~2-3 minutes):
```
Total xfer: 0.98x    ← This is normal and successful!
```

---

### Step 5: Flash Google Apps (MindTheGapps 17.0.0)

**⚠️ Do NOT reboot yet!**

1. If signature verification prompt appears → **Yes**
2. `Apply update` → `Apply from ADB`
3. On PC:

```powershell
.\adb.exe sideload MindTheGapps-17.0.0-arm64-*.zip
```

```
Total xfer: 1.00x    ← 100% success!
```

---

### Step 6: Factory Reset & First Boot

1. `Factory reset` → `Format data / factory reset` → Confirm
2. `Reboot system now`
3. If "Previous boot failed" warning → **Yes** (harmless stale log)

#### First Boot Notes
- 🕐 First boot takes **2-3 minutes**
- 🔄 Setting a PIN for the first time may trigger **one automatic reboot** (data encryption). Just go through setup again — it won't reboot the second time.

---

## 🔍 Post-Install Verification

```powershell
# Verify Google packages
.\adb.exe shell "pm list packages | grep -iE 'google|gms|vending'"

# Expected:
# package:com.google.android.gms     (Play Services)
# package:com.android.vending        (Play Store)
# package:com.google.android.gsf     (Services Framework)

# Verify system info
.\adb.exe shell "getprop ro.build.version.release"   # → 17
.\adb.exe shell "getprop ro.product.model"            # → Redmi Note 7
```

---

## ⚠️ Important Notes & Troubleshooting

<details>
<summary><b>❌ "ERROR: This recovery does not support retrofit dynamic partitions"</b></summary>

**Cause:** Using TWRP/OrangeFox recovery.<br>
**Fix:** Use the `recovery.img` from inside the ROM zip. See [Step 3](#step-3-flash-matching-recovery).
</details>

<details>
<summary><b>❌ Google Play Store missing after boot</b></summary>

**Cause:** Wrong GApps version (e.g., 16.0.0 for Android 17).<br>
**Fix:** Reboot to recovery, sideload correct MindTheGapps 17.0.0, factory reset, reboot.
</details>

<details>
<summary><b>❌ Stuck on "MIUI" / "Redmi" splash screen</b></summary>

**Cause:** Stock MIUI can't parse dynamic partition tables created by custom ROMs.<br>
**Fix:** Force Fastboot (Power + Vol Down 10s), flash matching boot/recovery from custom ROM.
</details>

<details>
<summary><b>❌ Phone reboots when setting PIN during setup</b></summary>

**Cause:** Normal — Android encrypting data partition on first PIN set.<br>
**Fix:** Go through setup again. Works normally on second attempt.
</details>

<details>
<summary><b>❌ "Total xfer: 0.00x" during sideload</b></summary>

**Cause:** Recovery not in ADB Sideload mode.<br>
**Fix:** Select `Apply update → Apply from ADB` on phone first.
</details>

<details>
<summary><b>❌ "Failed to mount" errors in recovery</b></summary>

**Cause:** Normal after format/wipe.<br>
**Fix:** Ignore — doesn't affect installation.
</details>

---

## 🔄 Restoring to Stock MIUI

1. Download official **MIUI Fastboot ROM** from [Xiaomi Firmware Updater](https://xiaomifirmwareupdater.com/)
2. Install [Mi Flash Tool](https://xiaomiflash.com/)
3. Boot phone to Fastboot (Power + Vol Down)
4. Flash with Mi Flash Tool (`flash_all.bat` rewrites all partitions)

> **⚠️ NEVER re-lock bootloader while a custom ROM is installed. Restore stock MIUI first, then re-lock.**

---

## 🏗 Technical: Retrofit Dynamic Partitions

The Redmi Note 7 shipped with Android 9 using fixed partitions. Modern ROMs implement **Retrofit Dynamic Partitions**:

```
┌──────────────────────────────────────────────┐
│              Physical Storage                 │
├──────────────────────────────────────────────┤
│  super_dummy.img → Virtual Super Partition    │
│  ┌──────────────────────────────────────────┐ │
│  │  dm-0: system      (1.0 GB)             │ │
│  │  dm-1: vendor      (from physical)      │ │
│  │  dm-2: product     (2.2 GB) ← GApps     │ │
│  │  dm-3: odm         (dynamic)            │ │
│  │  dm-4: system_ext  (1.0 GB)             │ │
│  └──────────────────────────────────────────┘ │
│  dynamic_partitions_op_list (layout config)   │
└──────────────────────────────────────────────┘
```

- `super_dummy.img` creates a virtual super partition
- Kernel device-mapper creates `/dev/block/dm-*` devices
- Enables flexible partition resizing without physical repartitioning
- **Stock MIUI cannot boot** after this conversion (legacy kernel incompatible)
- **ROM's own recovery required** (contains correct device-mapper config)

---

## 🙏 Credits

- [Evolution X](https://evolution-x.org/) — Android 17 ROM
- [MindTheGapps](https://mindthegapps.com/) — Google Apps package
- [LineageOS](https://lineageos.org/) — Recovery and base system
- [XDA Developers](https://forum.xda-developers.com/) — Community support

---

## 📄 License

This guide is released under the [MIT License](LICENSE).

---

<p align="center">
  <b>Made with ❤️ for the Android modding community</b><br><br>
  <i>If this guide helped you, give it a ⭐!</i>
</p>
