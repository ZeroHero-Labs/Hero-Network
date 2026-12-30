# ZeroHero / Networking · الشبكات

[ZeroHero](https://github.com/ZeroHero-Labs) · [Collection 1.1](https://github.com/ZeroHero-Labs/Hero-Network/releases/tag/v1.1.0) · [SHA-256 1.1](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/SHA256SUMS.txt) · [Release 1.0](https://github.com/ZeroHero-Labs/Hero-Network/releases/tag/v1.0.0) · [SHA-256](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/SHA256SUMS.txt) · [Issues](https://github.com/ZeroHero-Labs/Hero-Network/issues)

New in collection 1.1 • The new apps add XLSX reports, session activity, optional notifications and a Save settings button for language, theme and alerts. Settings are saved next to the EXE.

الأدوات الجديدة بتدعم تصدير Excel وسجل الجلسة والتنبيهات. حفظ اللغة والمظهر اختياري جنب ملف التشغيل.

**Windows x64** · Each new utility is a single unsigned EXE with the runtime bundled. No PowerShell or separate .NET installation is required. Temporary extraction may occur. Verify the hash before running. Start normally and elevate only when necessary.

Switch language or theme in the sidebar. Right-click rows for actions. Search and sort before exporting CSV, HTML or PDF. The chart tracks result counts unless specified below. Cancel takes effect between steps and cannot undo system changes. Screenshots show sample data.

<div dir="rtl">

كل أداة جديدة ملف تشغيل مستقل غير موقّع. راجع البصمة قبل التشغيل. من القائمة الجانبية تقدر تغيّر اللغة والمظهر وتصدّر النتائج. استخدم البحث والكليك اليمين على الصفوف. الإلغاء بيوقف الخطوات الجاية ومش بيرجّع تغييرات اتنفذت. الصور ببيانات تجريبية. راجع التقارير قبل مشاركتها.

</div>

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero SNMP Dashboard](https://github.com/ZeroHero-Labs/Hero-Network#hero-snmp-dashboard) · Interface traffic and errors | عدادات المنفذ | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroSNMPDashboard.exe) |
| [Hero Network Diagram](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-diagram) · Interactive CSV topology | رسم الشبكة | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroNetworkDiagram.exe) |
| [Hero DHCP Manager](https://github.com/ZeroHero-Labs/Hero-Network#hero-dhcp-manager) · IPv4 scopes and utilization | متابعة نطاقات DHCP | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroDHCPManager.exe) |
| [Hero WiFi Analyzer](https://github.com/ZeroHero-Labs/Hero-Network#hero-wifi-analyzer) · Review signal and channels | تحليل الإشارة والقنوات | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroWiFiAnalyzer.exe) |
| [Hero Network Repair](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-repair) · Diagnose adapter and DNS issues | تشخيص وإصلاح الاتصال | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroNetworkRepair.exe) |
| [Hero Bandwidth](https://github.com/ZeroHero-Labs/Hero-Tools#hero-bandwidth) · Live TCP rates by process | سرعة النقل لكل برنامج | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroBandwidth.exe) |
| [Hero Uptime](https://github.com/ZeroHero-Labs/Hero-Tools#hero-uptime) · Host and website availability | متابعة توافر المواقع والأجهزة | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUptime.exe) |

Existing tools retain their original guides and releases. الأدوات السابقة محتفظة بروابطها الأصلية.

## Hero SNMP Dashboard

Enter a managed device IP, known ifIndex and read-only SNMPv2c community. Two readings estimate traffic over two seconds from 32-bit counters. Wraps can distort rates. Community strings travel in plaintext. Use only on an isolated, trusted management network.

<div dir="rtl">

اختار منفذ معروف على جهاز بتديره. قارن أخطاء الاستقبال والإرسال بمعدل المرور. استخدم صلاحية قراءة فقط. الأداة مش بتحفظ اسم المجتمع في ملف الإعدادات.

</div>

![Hero SNMP Dashboard sample](HeroSNMPDashboard.png)

## Hero Network Diagram

Import a CSV with Source,Target,Label columns. Try Router,Switch,LAN as a first row under the header. Click Map, drag nodes and save PNG. Limit 100 nodes and 400 links. Layout changes apply to the open map.

<div dir="rtl">

ابدأ بزر المثال وافتح الخريطة. اسحب الأجهزة عشان توضّح التوصيلات واحفظ الصورة قبل ما تقفل. الرسم بيعتمد على الملف اللي بتختاره.

</div>

![Hero Network Diagram sample](HeroNetworkDiagram.png)

## Hero DHCP Manager

Enter a Windows DHCP server with its management provider available. Select a scope to inspect leases or reservations. Utilization flags scopes at 85% or more. This is a read-only snapshot.

<div dir="rtl">

راجع نسبة الاستخدام واختار نطاق عشان تشوف التأجيرات أو الحجوزات. لو الاستخدام وصل لـ85٪ راجع العناوين المتاحة. الأداة مش بتغير النطاق.

</div>

![Hero DHCP Manager sample](HeroDHCPManager.png)

## Hero WiFi Analyzer

Read the Windows Wi-Fi cache. Live mode refreshes every five seconds. A less negative dBm value means stronger signal. The chart shows the strongest dBm plus 100, clipped to 0–100. Nearby counts estimate overlap at 20 MHz. Requires WLAN support and may need location permission.

<div dir="rtl">

قارن قوة الإشارة في مكانين. قراءة ‎−50 dBm أقوى من ‎−75. تقدير التداخل مبني على عرض قناة 20 ميجاهرتز، والنتائج حسب آخر بيانات متاحة لويندوز.

</div>

![Hero WiFi Analyzer sample](HeroWiFiAnalyzer.png)

## Hero Network Repair

Check addresses, DNS and gateways. The DNS test looks up www.microsoft.com. Choose a folder before flushing DNS or resetting Winsock or TCP/IP. Saved settings are a reference for manual recovery. Resets can interrupt access or require a restart. Avoid remote sessions.

<div dir="rtl">

راجع عنوان الجهاز والبوابة وDNS الأول. قبل أي إصلاح اختار مكان لحفظ الإعدادات. النسخة مرجع للاسترجاع اليدوي. ما تعملش إعادة ضبط وأنت متصل بالجهاز عن بُعد.

</div>

![Hero Network Repair sample](HeroNetworkRepair.png)

