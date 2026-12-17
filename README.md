# NetPulse — Smart Windows Network Monitor & Controller

<div align="center">

**مراقب ومُتحكّم ذكي في استهلاك الإنترنت للتطبيقات على Windows 10 / Windows 11**  
**Smart Real-Time Per-App Internet Monitor & Firewall Controller for Windows**

[![Latest Release](https://img.shields.io/badge/Version-v5.2.0-14F1D9?style=for-the-badge)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0F766E?style=for-the-badge)](#system-requirements)

### ⬇️ تحميل الإصدار الرسمي / Download Official Release (`v5.2.0`)

- **[تحميل المثبّت الرسمي NetPulse v5.2.0 Setup (ZIP — ~7.0 MB)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Setup.zip)** *(الموصى به / Recommended)*
- **[تحميل النسخة المحمولة Portable (ZIP — ~6.7 MB)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Portable.zip)**
- **[SHA-256 Checksums (`SHA256SUMS.txt`)](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/SHA256SUMS.txt)**

</div>

---

## المميزات الرئيسية / Key Features

- **مراقبة فورية بدقة نواة Windows (`ETW`):** عرض سرعة التنزيل والرفع الحية لكل تطبيق وعملية (`PID`، المسار، الأيقونة الحقيقية)، بالإضافة إلى تفصيل خدمات `svchost.exe`.
- **تحديد استهلاك كل شبكة على حدة (`Wi-Fi` / `Ethernet` / `Hotspot`):** يحتفظ التطبيق بسجل استهلاك كل شبكة تتصل بها حتى بعد قطع الاتصال أو التبديل إلى شبكة أخرى، مع مزامنة ذكية لبيانات النظام (`SRUM` / Windows Usage).
- **تحكم فوري وآمن في الإنترنت (`WFP`):**
  - حظر دائم أو مؤقت بمدة محددة لأي تطبيق دون إغلاقه ودون التأثير على بقية التطبيقات.
  - حماية تلقائية لتطبيقات النظام الحرجة (`System Safelist`).
  - جلسة ديناميكية آمنة (`FWPM_SESSION_DYNAMIC`) تحرّر فلاتر الشبكة تلقائيًا عند إيقاف الخدمة أو إزالة التثبيت، مع زر **فك حظر الكل فورًا (Emergency Unblock)**.
- **رسوم بيانية تفاعلية وتنبيهات ذكية:**
  - مخطط زمني تفاعلي (`ساعة / اليوم / أسبوع / شهر / فترة مخصصة بالساعات`) مع سحب للتكبير.
  - إشعارات `Windows 11 Toast` بالصوت عند تجاوز حد السرعة أو الاستهلاك اليومي أو الباقة الشهرية أو اتصال تطبيق جديد لأول مرة.
- **الخصوصية والعمل محليًا 100%:** لا يرسل أي بيانات لخوادم خارجية، ولا يفك تشفير المحتوى، ولا يجمع كلمات مرور؛ كل البيانات محفوظة محليًا في SQLite على جهازك.
- **واجهة ثنائية اللغة (العربية RTL + English LTR):** مع دعم وضع الخلفية في شريط النظام (`System Tray`).

---

## متطلبات التشغيل / System Requirements

1. **نظام التشغيل:** `Windows 10` أو `Windows 11` (معمارية `x64`).
2. **بيئة التشغيل المطلوبة (مرة واحدة فقط):**  
   يتطلب التطبيق تثبيت **`.NET 10.0 Windows Desktop Runtime (x64)`** من Microsoft (إذا لم يكن مثبتًا لديك مسبقًا):  
   👉 [Download .NET 10 Desktop Runtime (x64) — Microsoft Official](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
3. **صلاحيات المسؤول (UAC):** تُطلب **مرة واحدة فقط** أثناء التثبيت لتسجيل خدمة الخلفية `NetPulseService`؛ أما الاستخدام اليومي للواجهة فيعمل بدون نوافذ موافقة.

---

## خطوات التثبيت / Installation Steps

1. حمّل ملف **[`NetPulse-v5.2-Setup.zip`](https://github.com/sorouromar98-lang/NetPulse-Releases/releases/latest/download/NetPulse-v5.2-Setup.zip)**.
2. **فك الضغط بالكامل** عن الملف في مجلد مؤقت *(أبقِ جميع الملفات المستخرجة معًا في نفس المجلد)*.
3. شغّل **`NetPulse-Setup.exe`** واتبع خطوات معالج التثبيت الأربعة.
4. *(ملاحظة SmartScreen)*: لأن الملف جديد غير موقّع بشهادة تجارية مدفوعة، إذا ظهرت شاشة `Windows protected your PC` اضغط **More info** ثم **Run anyway** بعد التحقق من بصمة `SHA-256` أدناه.
5. **إزالة التثبيت الآمنة:** من **Settings → Apps → Installed apps → NetPulse** أو عبر تشغيل `NetPulse-Setup.exe --uninstall` (يزيل أولًا جميع فلاتر الشبكة قبل إيقاف وحذف الخدمة).

---

## التحقق الأمني / SHA-256 Checksums (`v5.2.0`)

```text
D74EB1B2D1477238CE5FD4AD8747724E12945B39ADC5BE3FCC3B484A8FC58622  NetPulse-v5.2-Setup.zip
44746C05C16A5502BB0F15A2E2B4D9595C0206B99A2B6F8236492CCA5DA5BF6C  NetPulse-v5.2-Portable.zip
B950C86F872BACEF99E3B8FDCC606AF083E80DA914E4ADB72EE9C6DC6ACC48DF  NetPulse-Setup.exe
```

للتحقق عبر `PowerShell`:
```powershell
Get-FileHash .\NetPulse-v5.2-Setup.zip -Algorithm SHA256
```

---

## سجل التغييرات في الإصدار `v5.2.0` / Changelog

- **حماية استمرارية الاتصال (`Fail-Safe WFP`):** الاعتماد على جلسة `FWPM_SESSION_DYNAMIC` وتنظيف أي فلاتر عالقة مباشرة من داخل المثبّت ومزيل التثبيت حتى في حال تعطل الخدمة أو إيقافها.
- **إصلاح تعارض الواجهة والخدمة:** إصلاح فتح نافذة مزدوجة عند التشغيل، وتسريع إقلاع الخدمة (`<50ms`) مع تبعية `BFE`، وإضافة التعافي التلقائي لقاعدة البيانات (`SQLite Self-Healing`) وتخطي قواعد المسارات المحذوفة بأمان.
- **تعزيز الأمان والحماية:** تشويش وحماية شيفرات المحرك والواجهة (`Obfuscar`) وإزالة رموز التصحيح مع التحقق المحلي عبر `SHA-256` (`netpulse.seal`) دون إثارة برامج الحماية.
