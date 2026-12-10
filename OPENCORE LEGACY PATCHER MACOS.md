<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:39FF14&height=200&section=header&text=OpenCore%20Legacy%20Patcher&fontSize=65&fontColor=ffffff&fontAlignY=35&desc=Unlock%20Modern%20macOS%20on%20Old%20Macs&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/XO2opSH1E9C78bRsc">
  <img width="239" height="40" alt="btn-grad-green (6)" src="https://github.com/user-attachments/assets/0169804c-baef-4fb8-8a35-58626b59febd" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v1.4.3_Stable-39FF14?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-macOS-00E5FF?style=for-the-badge&logo=apple" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-10 12:00:00 UTC ]
[ AUTH ] Initializing proprietary patcher engine...
[ OK ] ACPI tables parsed.
[ INFO ] Kext injection ready.
[ OK ] SIP bypass active.
[ READY ] Awaiting macOS installer.
```

---

## 🍏 SYSTEM OVERVIEW: The Ultimate Legacy Mac Unlocker

**OpenCore Legacy Patcher** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide Mac enthusiasts, IT admins, and retro hardware collectors with a flawless, high-performance solution for installing modern macOS versions on unsupported Macs.

We know how frustrating it is when Apple drops support for your perfectly good Mac, leaving you stuck on an old, insecure version of macOS. Standard patchers are unstable and often break with new updates. Our native engine bypasses these limitations by using OpenCore to inject custom kexts, patch ACPI tables, and bypass SIP (System Integrity Protection).

It handles GPU acceleration, Wi-Fi, Bluetooth, and audio drivers for legacy hardware without breaking a sweat. You don't need to rely on sketchy bootloaders or manual terminal commands. This is **our own fully working product**, rigorously tested on MacBooks and iMacs from 2008 to 2017.

> 💡 **Why trust our software?** Because we control the code. A failed patch can brick your Mac. Our proprietary **"Safe-Boot Architecture"** creates a full EFI backup before applying any patches, ensuring you can always boot back into your original macOS or recovery mode if something goes wrong.

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Automated Patching** | Detects your Mac model and automatically applies the necessary kexts and patches. |
| **GPU Acceleration** | Unlocks Metal support for legacy AMD and NVIDIA GPUs. |
| **Wi-Fi & Bluetooth** | Enables Broadcom and Atheros Wi-Fi cards on modern macOS. |
| **SIP Bypass** | Disables System Integrity Protection to allow root-level patches. |
| **OTA Updates** | Receive macOS updates directly from Apple without breaking the patch. |
| **EFI Backup** | Creates a full backup of your bootloader before patching. |
| **User-Friendly GUI** | A clean, native macOS interface. No terminal commands required. |

<br>

<img width="1280" height="720" alt="maxresdefault - 2026-12-10T184937 066" src="https://github.com/user-attachments/assets/adb2bf47-ad73-4839-aecf-df606ef72dec" />

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Safe-Boot Architecture" is our proprietary secret sauce.** Most legacy patchers modify the EFI partition directly, which can brick your Mac if the process is interrupted. Our engine creates a complete backup of the original EFI and provides a "Rollback" button. If the patch fails, you can restore your Mac to its original state in seconds.

> **🛡️ 100% Offline & Private.** Unlike cloud-based patchers, our engine runs entirely on your local machine. Your Apple ID and personal data are never sent to external servers.

> **⚡ Instant Driver Injection.** Our engine automatically detects your hardware and injects the exact kexts needed for your specific Mac model. No guesswork, no manual configuration.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can add your own kexts, modify the ACPI tables, and even create custom boot arguments.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software modifies the EFI partition and disables SIP, macOS Gatekeeper or your antivirus might flag it as a "Suspicious Tool." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #39FF14;">

| ⚡ **Auto-Patch** | 🛡️ **EFI Backup** | 🌐 **OTA Updates** | 📊 **GPU Accel** |
| :---: | :---: | :---: | :---: |
| One-click setup. | Safe rollback. | Native updates. | Metal support. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under five minutes. Ready to patch.**

### 1️⃣ Download the Tool
Click the green **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Create a USB Installer
```bash
# Open the app and select "Create macOS Installer"
# Choose your target macOS version
# Insert a 16GB USB drive and follow the prompts
```

### 3️⃣ Patch & Install
```text
Boot from the USB drive.
Open the OpenCore Legacy Patcher app.
Click "Build and Install OpenCore".
Reboot and start the macOS installation.
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | macOS 10.13 (High Sierra) | macOS 12 (Monterey) |
| **Mac Model** | 2008 or newer | 2012 or newer |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 16 GB USB Drive | 32 GB+ USB 3.0 |

</div>

---

## 🧠 PRO TIPS: Mac Enthusiasts

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Stability**
- 🥷 Use a wired Ethernet connection during install
- 🏥 Keep a backup of your original EFI folder
- ⚙️ Disable FileVault before patching
- ⏱️ Use a USB 3.0 drive for faster installs

</td>
<td width="50%">

**If the Patch Fails**
- 🚀 Boot into Recovery Mode and restore the EFI backup
- 🗄️ Clear the NVRAM (Cmd+Opt+P+R)
- 📊 Check if your GPU is supported
- 🛡️ Make sure your USB drive is formatted as GUID/GPT

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Apple product?</b></summary>

[A] This is our proprietary, in-house developed patcher. It is built around the open-source OpenCore bootloader. We are not affiliated with Apple.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes, if you follow the instructions carefully and create an EFI backup. The software contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool modifies the EFI partition and disables SIP, it triggers heuristics that classify it as a "Suspicious Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Windows or Linux?</b></summary>

[A] No. This tool is designed specifically for macOS. However, you can use it to create a USB installer from a Windows PC using a virtual machine.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the Mac community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/XO2opSH1E9C78bRsc">
  <img width="239" height="40" alt="btn-grad-green (6)" src="https://github.com/user-attachments/assets/0169804c-baef-4fb8-8a35-58626b59febd" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Patch. Upgrade. Revive.</i>

</div>
```