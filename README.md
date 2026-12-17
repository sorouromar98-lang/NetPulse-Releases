<div align="center">

<img src="assets/netpulse-icon.png" alt="NetPulse Logo" width="96" height="96" />

# NetPulse

**Smart Real-Time Network Monitor, Data Usage Tracker & App Internet Controller for Windows**  
**مراقب الإنترنت الذكي والتحكم الفوري في استهلاك التطبيقات لنظام Windows 10 و Windows 11**

[![Version](https://img.shields.io/badge/Release-v5.2.0-14F1D9?style=for-the-badge)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0F766E?style=for-the-badge)](#requirements)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%26%20Offline-10B981?style=for-the-badge)](#privacy--security)
[![Bilingual](https://img.shields.io/badge/UI-English%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-3B82F6?style=for-the-badge)](#key-features)

<br/>

**[⬇️ Download NetPulse v5.2.0 Installer (Recommended — ~7.0 MB)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Setup.zip)**  
[📦 Portable Edition (~6.7 MB)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Portable.zip) • [🔐 SHA-256 Checksums](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/SHA256SUMS.txt) • [📋 Release Notes](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/tag/v5.2.0)

</div>

---

## Why NetPulse? / لماذا NetPulse؟

Ever wondered **which app is silently burning through your mobile hotspot or limited internet quota** in the background?  
Windows only shows basic totals for your *currently connected* network — once you disconnect from Wi-Fi or switch hotspots, those per-network numbers vanish, and blocking a single app quickly without closing it is cumbersome.

**NetPulse** solves this in a fast, dark-themed, native Windows desktop app:
- See **real-time download & upload speeds** for every running app, background process, and Windows service.
- Remember **how much data you spent on every Wi-Fi, Hotspot, or Ethernet network**, even after you disconnect.
- **Block or temporarily pause** any app's internet access in **one click** without closing it — with zero impact on your other apps.

هل لاحظت نفاذ باقة الإنترنت فجأة دون أن تعرف أي برنامج يستهلكها في الخلفية؟  
يمنحك **NetPulse** رؤية دقيقة ولحظية لسرعة التنزيل والرفع لكل تطبيق على حدة، مع سجل مستقل لكل شبكة `Wi-Fi` أو `Hotspot` تتصل بها، والقدرة على **قطع الإنترنت عن أي تطبيق بضغطة واحدة** (بشكل دائم أو مؤقت) دون إغلاقه ودون التأثير على بقية جهازك.

---

## NetPulse vs. Built-in Windows Tools

| Capability | Built-in Windows Settings | **NetPulse** |
| :--- | :---: | :---: |
| Live per-app Download & Upload speed (`KB/s`, `MB/s`) | ❌ No | ✅ Real-time (`1s` refresh) |
| Identify individual Windows `svchost.exe` services | ❌ Grouped | ✅ Separated by service name |
| Remember usage per Wi-Fi / Hotspot after disconnecting | ❌ Resets / hidden | ✅ Saved per network profile |
| One-click **Block / Timed Block / Allow** without closing app | ❌ Manual Firewall rules | ✅ 1-click Permanent or Timed |
| Smart speed, daily quota & monthly data plan alerts | ❌ Limited | ✅ Native Windows Toast + Sound |
| Custom date & hour interactive timeline zoom (`AM/PM`) | ❌ Last 30 days total only | ✅ Hourly / Daily / Custom range |
| Local privacy (zero cloud, zero telemetry) | ⚠️ OS telemetry | ✅ **100% Local on-device** |

---

## Key Features / المميزات الرئيسية

### 1. Accurate Real-Time Monitoring
- **Per-Application Speed & Totals:** Live download/upload rates, today's total, executable path, PID, and real app icons.
- **Background & Short-Lived Processes:** Captures background updaters and transient processes accurately.
- **Internet vs. Local Separation:** Separates Internet (WAN) usage from local network (LAN) traffic so local file transfers never distort your internet quota.
- **Service Breakdown:** Identifies hosted Windows services (`svchost.exe`) individually.

### 2. Per-Network Memory (`Wi-Fi`, `Hotspot`, `Ethernet`)
- Automatically tracks usage under each network profile separately.
- Switch between your home Wi-Fi, office network, and phone hotspot — NetPulse remembers exactly how much each network consumed even when disconnected.

### 3. Instant & Safe Internet Control
- **Block / Allow in One Click:** Cut internet access for any app while keeping the app open.
- **Timed Temporary Block:** Pause an app's connection for a custom duration (e.g., 15 minutes, 1 hour) with automatic restore.
- **Built-in System Protection:** Essential Windows system processes are safeguarded by default so you never accidentally break your connection.
- **One-Click Emergency Unblock All:** Instantly restore internet access to all blocked applications at any time.

### 4. Interactive Analytics & Smart Alerts
- **Interactive Usage Timeline:** View `Hour`, `Today`, `Week`, `Month`, or **Custom Date + Hour (`AM/PM`)** ranges with drag-to-zoom.
- **Smart Alerts with Windows 11 Toast Notifications:** Get desktop alerts with sound when an app exceeds a speed limit, hits a daily quota, connects for the first time, or when your monthly data plan reaches `80%` / `95%`.
- **Full Bilingual UI:** Switch seamlessly between **English (LTR)** and **العربية (RTL)** right from the top bar.

---

## Privacy & Security / الخصوصية والأمان

NetPulse is engineered to respect your privacy and system stability:

- **100% Local Storage:** All traffic statistics, rules, and logs are stored locally on your machine (`SQLite`).
- **Zero Cloud or Telemetry:** NetPulse makes **zero** outbound connections, sends no analytics, and requires no account or sign-in.
- **No Content Inspection:** NetPulse only measures traffic byte counts and active connection states — it never inspects, logs, or decrypts your browsing content or passwords.
- **Built for System Safety:** Firewall rules automatically clean up when the service stops or when you uninstall the application, ensuring your internet connection never gets stuck.

---

## Requirements & Quick Installation / التثبيت السريع

### Requirements
- **OS:** Windows 10 or Windows 11 (`64-bit / x64`).
- **Runtime (free Microsoft component, required once):**  
  **[Download .NET 10.0 Windows Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)**

### Install in 3 Easy Steps
1. Download **[`NetPulse-v5.2-Setup.zip`](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Setup.zip)** and extract all files into a folder.
2. Run **`NetPulse-Setup.exe`** and follow the 4-step setup wizard.
   - *Note on Windows SmartScreen:* Because NetPulse is an independent release without a paid EV code-signing certificate, Windows may show a *"Windows protected your PC"* notice on first launch. Click **More info → Run anyway** after verifying the `SHA-256` hash below.
3. Once installed, NetPulse runs smoothly from your **System Tray** with **zero UAC Admin prompts** during daily use.

### Clean Uninstall
Open **Windows Settings → Apps → Installed apps → NetPulse → Uninstall** (or run `NetPulse-Setup.exe --uninstall`). All firewall rules are safely cleared before removing the application.

---

## Verify Download (`SHA-256`)

Verify the integrity of your download anytime in PowerShell:

```powershell
Get-FileHash .\NetPulse-v5.2-Setup.zip -Algorithm SHA256
```

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `NetPulse-v5.2-Setup.zip` | `7.02 MB` | `D74EB1B2D1477238CE5FD4AD8747724E12945B39ADC5BE3FCC3B484A8FC58622` |
| `NetPulse-v5.2-Portable.zip` | `6.75 MB` | `44746C05C16A5502BB0F15A2E2B4D9595C0206B99A2B6F8236492CCA5DA5BF6C` |
| `NetPulse-Setup.exe` | `228 KB` | `B950C86F872BACEF99E3B8FDCC606AF083E80DA914E4ADB72EE9C6DC6ACC48DF` |

---

## Frequently Asked Questions (FAQ)

- **Does NetPulse slow down my internet or PC?**  
  No. NetPulse uses native Windows kernel event tracing rather than a heavy packet-inspection driver, keeping CPU and RAM overhead minimal even at high speeds.
- **Why does installation ask for Administrator permission once?**  
  Monitoring per-app Windows traffic and applying native Windows Filtering Platform rules requires a local background service. Once installed, opening and using the NetPulse app daily requires no Admin prompts.
- **What happens to blocked apps if I close NetPulse?**  
  Closing the window minimizes NetPulse to your System Tray while background monitoring and rules stay active. Uninstalling NetPulse automatically removes all block rules first so no app remains blocked.

---

<div align="center">

Copyright © 2026 **NetPulse** • Free for personal use • [Download Latest v5.2.0](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Setup.zip)

</div>
