# ZeroHero / Networking · الشبكات

[ZeroHero](https://github.com/ZeroHero-Labs) · [Collection 1.2](https://github.com/ZeroHero-Labs/Hero-Network/releases/tag/v1.2.0) · [SHA-256 1.2](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/SHA256SUMS.txt) · [Collection 1.1](https://github.com/ZeroHero-Labs/Hero-Network/releases/tag/v1.1.0) · [SHA-256 1.1](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/SHA256SUMS.txt) · [Release 1.0](https://github.com/ZeroHero-Labs/Hero-Network/releases/tag/v1.0.0) · [SHA-256](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/SHA256SUMS.txt) · [Issues](https://github.com/ZeroHero-Labs/Hero-Network/issues)

In 1.2, select a row for details. Collapse the sidebar with ☰. Click a chart bar to see the result count for that run. Use Save settings to keep preferences beside the EXE.

في إصدار ١٫٢ اختار صف لعرض التفاصيل، واضغط ☰ لو محتاج مساحة أكبر للجدول. اضغط على عمود في الرسم عشان تعرف عدد النتائج في كل مرة. حفظ الإعدادات اختياري.

**Windows x64** · Each new utility is a single unsigned EXE with the runtime bundled. No PowerShell or separate .NET installation is required. Temporary extraction may occur. Verify the hash before running. Start normally and elevate only when necessary.

Switch language or theme in the sidebar. Right-click rows for actions. Search and sort before exporting CSV, HTML or PDF. The chart tracks result counts unless specified below. Cancel takes effect between steps and cannot undo system changes. Screenshots show sample data.

<div dir="rtl">

كل أداة جديدة ملف تشغيل مستقل غير موقّع. راجع البصمة قبل التشغيل. من القائمة الجانبية تقدر تغيّر اللغة والمظهر وتصدّر النتائج. استخدم البحث والكليك اليمين على الصفوف. الإلغاء بيوقف الخطوات الجاية ومش بيرجّع تغييرات اتنفذت. الصور ببيانات تجريبية. راجع التقارير قبل مشاركتها.

</div>

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero IPAM](https://github.com/ZeroHero-Labs/Hero-Network#hero-ipam) · IPv4 register | سجل العناوين | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroIPAM.exe) |
| [Hero DNS Manager](https://github.com/ZeroHero-Labs/Hero-Network#hero-dns-manager) · Windows DNS A records | سجلات DNS | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroDNSManager.exe) |
| [Hero Route Monitor](https://github.com/ZeroHero-Labs/Hero-Network#hero-route-monitor) · IPv4 route changes | تغييرات المسار | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroRouteMonitor.exe) |
| [Hero VPN Monitor](https://github.com/ZeroHero-Labs/Hero-Network#hero-vpn-monitor) · Tunnel status | متابعة اتصال VPN | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroVPNMonitor.exe) |
| [Hero Subnet Studio](https://github.com/ZeroHero-Labs/Hero-Network#hero-subnet-studio) · VLSM planning | تخطيط الشبكات | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroSubnetStudio.exe) |
| [Hero SNMP Dashboard](https://github.com/ZeroHero-Labs/Hero-Network#hero-snmp-dashboard) · Interface traffic and errors | عدادات المنفذ | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroSNMPDashboard.exe) |
| [Hero Network Diagram](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-diagram) · Interactive CSV topology | رسم الشبكة | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroNetworkDiagram.exe) |
| [Hero DHCP Manager](https://github.com/ZeroHero-Labs/Hero-Network#hero-dhcp-manager) · IPv4 scopes and utilization | متابعة نطاقات DHCP | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroDHCPManager.exe) |
| [Hero WiFi Analyzer](https://github.com/ZeroHero-Labs/Hero-Network#hero-wifi-analyzer) · Review signal and channels | تحليل الإشارة والقنوات | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroWiFiAnalyzer.exe) |
| [Hero Network Repair](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-repair) · Diagnose adapter and DNS issues | تشخيص وإصلاح الاتصال | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroNetworkRepair.exe) |
| [Hero Bandwidth](https://github.com/ZeroHero-Labs/Hero-Tools#hero-bandwidth) · Live TCP rates by process | سرعة النقل لكل برنامج | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroBandwidth.exe) |
| [Hero Uptime](https://github.com/ZeroHero-Labs/Hero-Tools#hero-uptime) · Host and website availability | متابعة توافر المواقع والأجهزة | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUptime.exe) |

Existing tools retain their original guides and releases. الأدوات السابقة محتفظة بروابطها الأصلية.

## Hero IPAM

Enter a subnet from /16 to /32. Right-click an address to assign or reserve it, then save the JSON register. Map shows the first 1,024 addresses. Unassigned means no entry in your register. No network probes or DHCP changes are made.

<div dir="rtl">

اكتب النطاق وبعدها كليك يمين لتخصيص عنوان أو حجزه. احفظ السجل قبل الخروج. الخريطة بتعرض أول ١٠٢٤ عنوان. العنوان الفاضي في السجل ممكن يكون مستخدم فعليًا على الشبكة.

</div>

![Hero IPAM sample](HeroIPAM.png)

## Hero DNS Manager

Enter example.test dns01 dns02 to compare IPv4 records using Windows DNS WMI. Dynamic timestamps older than 30 days need review. Add A creates a static record with a one-hour TTL after confirmation. Requires authorized DNS access.

<div dir="rtl">

اكتب اسم المنطقة وبعده اسم سيرفر أو اتنين وبينهم مسافات. راجع اختلاف العناوين وتاريخ السجل قبل أي تعديل. السجل اللي عدّى عليه ٣٠ يوم ممكن يكون لسه مستخدم. إضافة A محتاجة صلاحية على خادم Windows DNS.

</div>

![Hero DNS Manager sample](HeroDNSManager.png)

## Hero Route Monitor

Enter a single destination and run Trace. Compare the last responding hop with Changes. Each hop gets three attempts, up to 30 hops or five silent hops in a row. Routers can ignore probes while forwarding traffic normally.

<div dir="rtl">

اكتب وجهة واحدة وابدأ التتبع. كل نقطة ليها ٣ محاولات. لو راوتر ما ردّش والوجهة النهائية ردّت، ما تعتبرش ده لوحده دليل على فقد بيانات. راجع تغيّر العناوين من Changes.

</div>

![Hero Route Monitor sample](HeroRouteMonitor.png)

## Hero VPN Monitor

Watch recognized Windows tunnel adapters and compare disconnects against RasClient events. Duration starts when the app first observes a connection. Latency uses the Windows route to your endpoint, which may bypass the tunnel.

<div dir="rtl">

فعّل المتابعة وراجع وقت الفصل مع أحداث RasClient. المدة محسوبة من أول ما البرنامج شاف الاتصال. اختار عنوان داخلي لاختبار الاستجابة وراجع المسار، خصوصًا مع تقسيم حركة المرور.

</div>

![Hero VPN Monitor sample](HeroVPNMonitor.png)

## Hero Subnet Studio

Try 192.0.2.0/24 10:100 20:50. The first VLAN needs 100 hosts and the second needs 50. VLSM assigns the largest block first. Overlap compares space-separated CIDRs without changing network settings.

<div dir="rtl">

جرّب المثال الجاهز. الرقم قبل النقطتين هو رقم VLAN واللي بعده عدد الأجهزة. البرنامج بيبدأ بأكبر نطاق. لو عندك تقسيمة جاهزة، اكتب النطاقات وبينها مسافات في Overlap عشان تراجع التداخل.

</div>

![Hero Subnet Studio sample](HeroSubnetStudio.png)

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

