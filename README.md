<!-- discoverability-v1 -->
<div align="center">

<img src="assets/banner.svg" alt="Drone Flight Log & Battery Health Analyzer | محلّل سجلات طيران المسيّرات وصحة البطارية" width="100%"/>

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Open_Now-e11d2e?style=for-the-badge)](https://murtaza-omr.github.io/drone-flight-log-analyzer/)
[![GitHub Stars](https://img.shields.io/github/stars/Murtaza-omr/drone-flight-log-analyzer?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/drone-flight-log-analyzer/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Murtaza-omr/drone-flight-log-analyzer?style=for-the-badge)](https://github.com/Murtaza-omr/drone-flight-log-analyzer/commits)
[![Arabic / English](https://img.shields.io/badge/Arabic_%2F_English-bilingual-green?style=for-the-badge)](https://murtaza-omr.github.io/drone-flight-log-analyzer/)

### ▶️ [جرّبه الآن مباشرة | Try the Live Demo](https://murtaza-omr.github.io/drone-flight-log-analyzer/)

</div>

# محلّل سجلات طيران المسيّرات وصحة البطارية
# Drone Flight Log & Battery Health Analyzer

**المبرمج مرتضى · Programmer Mortada**

🔗 المعاينة Live Preview: https://murtaza-omr.github.io/drone-flight-log-analyzer/
📦 المستودع Repository: https://github.com/Murtaza-omr/drone-flight-log-analyzer

## الوصف | Description

أداة حقيقية لتحليل سجلات طيران الطائرات المسيّرة داخل المتصفح، على غرار Airdata وDronelogbook المنتشرة في أمريكا وأوروبا والنادر وجودها بالعربية. ارفع سجل طيران CSV فتُكتشف أعمدته تلقائياً (عربي/إنجليزي) وتُحسب المسافة بصيغة Haversine، ويُرسم مسار GPS الحقيقي ورسوم الارتفاع والسرعة والبطارية، وتُولَّد تنبيهات سلامة محسوبة. تضم أيضاً سجل طيران يدوياً، وصحة كل بطارية بمعادلة شفافة، وقائمة فحص قبل الإقلاع وصيانة مستحقة، ولوحة تحكم حية، ومساعد صابونة AI. بيانات الطيران تبقى على جهاز المستخدم (الأسئلة العامة لصابونة AI فقط تُرسل لخادمها، دون بيانات طيران).

A real in-browser drone flight-log analyzer, in the spirit of Airdata/Dronelogbook (common in the US/Europe, rare in Arabic). Upload a CSV flight log: columns are auto-detected (Arabic/English), distance is computed with the Haversine formula, the real GPS track and altitude/speed/battery charts are drawn, and computed safety warnings are generated. Includes a manual logbook, per-battery health with a transparent formula, a pre-flight checklist, maintenance due, a live dashboard, and the Sabouna AI assistant. Flight data stays on the user's device (only general Sabouna AI questions go to its server, with no flight data).

## طريقة الاستخدام | How to use

### بالعربي
1. افتح رابط المعاينة — لوحة التحكم الحية في الأعلى تعرض مؤشراتك المحسوبة من بياناتك الفعلية.
2. تبويب «تحليل سجل CSV»: اسحب ملف سجل الطيران أو اضغط للاختيار (يمكن عدة ملفات). الأعمدة المدعومة: `time_s, latitude, longitude, altitude, speed_ms, battery, voltage, current, satellites, signal` وبأسماء عربية أيضاً (الوقت بالثواني أو mm:ss أو تاريخ؛ التيار يظهر أقصاه في التقرير، والإشارة تُنبّه عند ضعفها). نزّل «قالب CSV» إن أردت الصيغة الجاهزة، واضبط حد الارتفاع وتنبيه البطارية ووحدة السرعة في لوحة التحكم.
3. راجع مسار GPS والرسوم وتنبيهات السلامة وجدول الرحلات المحلّلة، ونزّل «تقرير التحليل» عند الحاجة.
4. تبويب «سجل الطيران»: أضف رحلاتك الحقيقية (التاريخ، الطائرة، رمز البطارية، المدة، المسافة، البطارية، الدورات) — تُحفظ على جهازك وتغذّي اللوحة فوراً، ويمكن تصديرها CSV.
5. تبويب «صحة البطارية»: درجة صحة كل بطارية بمعادلة معلنة داخل الصفحة مع نصيحة حالة.
6. تبويب «فحص قبل الإقلاع»: علّم البنود الثمانية قبل كل طيران، وراجع الصيانة المستحقة المحسوبة من ساعات طيرانك.
7. اضغط كرة صابونة AI الحمراء لأسئلة عن المشروع وبياناتك (محلياً) أو أسئلة عامة عبر خادم صابونة — دون أي مفتاح API منك.
8. بدّل اللغة عربي/English من الزر في الأعلى.

### In English
1. Open the live preview — the live dashboard on top shows indicators computed from your actual data.
2. "Analyze CSV Log" tab: drop your flight-log file or click to choose (multiple files allowed). Supported columns: `time_s, latitude, longitude, altitude, speed_ms, battery, voltage, current, satellites, signal` (Arabic headers too; time in seconds, mm:ss, or datetime; max current appears in the report, weak signal warns). Download the CSV template for the ready format, and set altitude limit, low-battery alert and speed unit in the dashboard.
3. Review the GPS track, charts, safety warnings and analyzed-flights table; download the analysis report if needed.
4. "Flight Logbook" tab: add your real flights (date, drone, battery ID, duration, distance, battery, cycles) — saved on your device, feeding the dashboard instantly, exportable as CSV.
5. "Battery Health" tab: each battery's health score with the formula stated in-page, plus condition advice.
6. "Pre-Flight Check" tab: tick the eight items before every flight and review maintenance due computed from your flight hours.
7. Tap the red Sabouna AI ball for project/data questions (local) or general questions via the Sabouna server — no API key from you.
8. Switch Arabic/English with the top button.

## ملاحظات صدق | Honesty notes

- لا بيانات وهمية ولا محاكاة: كل مؤشر محسوب من ملفاتك ومدخلاتك الفعلية؛ الحالات الفارغة تظهر كما هي.
- ملخصات الرحلات والسجل تُحفظ محلياً (localStorage)؛ صفوف CSV الخام تبقى في ذاكرة الجلسة فقط.
- أداة تحليل وسلامة فقط — لا تحكم بالطائرة ولا توجيه. التزم بقوانين الطيران المحلية.
- No fake data or simulation: every indicator is computed from your actual files/entries; empty states are shown honestly. Flight summaries and the logbook persist locally; raw CSV rows stay in session memory only. Analysis & safety tool only — no drone control. Follow local flight laws.

**الاعتماد | Credit: المبرمج مرتضى · Programmer Mortada**

---

## 🔎 كلمات بحث | Keywords

**English:** drone flight log analyzer, UAV telemetry, GPS track analysis, battery health, drone logbook, pre-flight checklist, Arabic RTL, bilingual web app, real dashboard, Sabouna AI assistant, Programmer Mortada.

**بالعربي:** تحليل سجلات طيران مسيّرات، صحة بطارية الدرون، مسار GPS، فحص قبل الإقلاع، تطبيق ويب عربي إنجليزي، لوحة تحكم حقيقية، مساعد صابونة AI، المبرمج مرتضى.

**Topics:** `drone · uav · flight-log · telemetry · battery-health · gps · logbook · arabic`

