# WellArc: drilling engineering software for Android and Windows

[![WellArc drilling engineering software](docs/img/social.png)](https://ebrahimkamyarek-maker.github.io/wellarc/docs/)

WellArc is a complete drilling engineering program: 3D well schematic and well path, hydraulics and ECD, well control, torque and drag, drilling optimization with MSE and d-exponent, cementing, mud, mud logging, geology and daily reports. One set of well data feeds them all, offline, on Android and Windows. For drilling, mud and directional engineers, mud loggers, geologists and company men.

**[Product page](https://ebrahimkamyarek-maker.github.io/wellarc/docs/)** · **[Download](#download)** · **[Validation report](docs/validation.pdf)** · **[العربية](#العربية)** · **[فارسی](#فارسی)**

## What it does

| Part | Contents |
|---|---|
| **Well data and schematic** | Vertical, directional, horizontal, extended-reach and multilateral wells, onshore and offshore. Rotary, coiled tubing, MPD, riserless, underbalanced and air drilling. The well schematic is drawn from your casing and string, in 2D everywhere and in 3D on Windows. |
| **Hydraulics** | Volumes, pump output and power, velocities, rheology with a comparison of models, pressure losses, ECD profile, bit hydraulics and nozzle optimisation, hole cleaning, lag time, surge and swab, tripping and trip tank, MPD and circulating temperature. |
| **Well control** | Kill sheets for the driller's method, wait and weight and subsea wells, bullheading, volumetric method, lubricate and bleed, kick tolerance, kick detection, dynamic kill, accumulator and BOP checks. |
| **Directional and 3D well path** | Survey by minimum curvature, plan against actual, plan and section views, a 3D view you can turn, motor and BHA, slide plan, anti-collision with ladder, spider and travelling-cylinder plots, relief well, survey quality checks, WITSML trajectory files. |
| **Drilling optimization** | Best WOB and RPM from your own data with a WOB × RPM map, drill-off test, ROP and MSE curves, bit wear, torsional vibration, bit records with IADC dull grading, fatigue, cost per foot, time against depth. |
| **MSE and d-exponent** | MSE by Teale, HMSE and MSE without torque, efficiency zones, d-exponent and corrected dxc against depth, normal trend and pore-pressure estimate by the Eaton ratio method. |
| **Charts** | ROP, WOB, RPM, torque, standpipe pressure, flow, hook load, mud weight and ECD, d-exponent and MSE against depth, with zoom and value reading. |
| **Torque, drag and string design** | Hook load, neutral point, broomstick chart, casing running, buckling, bending, stretch, stuck pipe and free point, back-off, jarring, critical speed, ton-miles, hoisting, drill-stem design to API RP 7G, pipe tally. |
| **Reaming** | Operation limits, cleaning speed, pass log, RPM and ROP by pass, reaming report. |
| **Cementing and casing design** | Primary and two-stage jobs, slurry and blend design, laboratory tests, job hydraulics, centralizers, squeeze, foam cement, balanced plugs, plug and abandonment, casing and tubing design, triaxial checks, annular pressure build-up. |
| **Drilling fluids** | Mud checks, weight-up, slug, dilution, spotting pills, brines, contamination treatment, solids control, lost circulation and LCM selection, oil and water ratio, foam quality. |
| **Mud logging** | Gas chromatograph with Pixler ratios, losses and gains with alarm limits, drilling breaks, and a graphic well log with lithology, gas and drilling curves. |
| **Geology and mud window** | Formation tops, lithology, comparison of wells, prognosis, log interpretation, dip and thickness, pore, fracture and collapse window. |
| **Reports** | Company man, mud, mud logging and geologist daily reports, with activities, non-productive time, inventory, sign-off and change history. Output in PDF, Word and Excel. |
| **Pipe tables** | Drill pipe with tool joints, drill collars, casing, liner and tubing sizes. |
| **AI Advisor, voice and live data** | The Assistant answers questions about your well data without internet, carries out commands and gives Excel, PDF and chart files. With your own API key, ChatGPT, Claude, Gemini and other services also work inside the program. You can speak and listen in English, Persian and Arabic; on Android, English voice commands work offline, and Persian and Arabic use the speech service of the phone. Live data can be read from a WITSML server; this part has so far been tested with a simulated server only. |

Help names the source of the formulas, among them API RP 13D and API RP 7G. Units can be oilfield, metric or mixed.

## Screens

Sample data for a 12,000 ft deviated well.

**3D well schematic on Windows, with the BHA enlarged**

<img src="docs/img/well_3d.webp" width="860" alt="3D well schematic on Windows, with the BHA enlarged">

**Best WOB and RPM: map, ROP and MSE curves**

<img src="docs/img/best_wob_rpm.webp" width="860" alt="Best WOB and RPM: map, ROP and MSE curves">

**MSE, d-exponent and dxc against depth, with the normal trend**

<img src="docs/img/mse_dexponent.webp" width="860" alt="MSE, d-exponent and dxc against depth, with the normal trend">

**Well path in 3D, turned by dragging**

<img src="docs/img/path_3d.webp" width="860" alt="Well path in 3D, turned by dragging">

**Phone screens**

<p><img src="docs/img/schematic.webp" width="180" alt="Well schematic"> <img src="docs/img/hydraulics.webp" width="180" alt="ECD at the bit and the shoe"> <img src="docs/img/killsheet.webp" width="180" alt="Kill sheet"> <img src="docs/img/torque_drag.webp" width="180" alt="Hook load chart"> <img src="docs/img/directional.webp" width="180" alt="Plan and section views"> <img src="docs/img/time_depth.webp" width="180" alt="Time against depth"></p>

## Download

| System | File | SHA-256 |
|---|---|---|
| Android 7 or newer | [WellArc-1.0.0-android.apk](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-android.apk) (81 MB) | `0128513705fe83c1e24ff31df3c7a9fc3e10ed89968762d48f8fc82826497a99` |
| Windows | [WellArc-1.0.0-windows-setup.exe](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-windows-setup.exe) (13 MB) | `25539b02126a06b16649d5931041d295ec931b179ba7f337cbb669edceee33a2` |

Compare the SHA-256 of the file with the table before you install.

## Live data: how a company connects

Live reading is in the Company edition for Android and Windows, and is off until you turn it on. Each company uses its own server, its own address and its own user name and password. WellArc has no server in between.

1. **Ask your data provider:** The mud logging or data company gives you four things: the WITSML address, a user name, a password, and the name of the well. Ask for read-only access, and ask them to allow your network.
2. **Check the server type:** WellArc reads WITSML STORE servers of version 1.4.1.1 or 1.3.1.1, with a time log. WITSML 2.x (ETP) and WITS Level 0 (serial or TCP) are not read.
3. **Enter the connection:** Open Live ▸ Monitor and set Source to WITSML. Fill in WITSML URL, User and Password, then press Connect. Example address: https://server.company.com/witsml/wmls.asmx. An http:// address works only with an IP address or a one-word network name, and it is not encrypted.
4. **Choose the well:** Choose Well, Wellbore and Time Log from the lists that the server sends.
5. **Check the curves:** WellArc matches each value with a curve by its name and converts its unit. Check the table. Where a unit is missing or unknown, choose it yourself; the value stays empty until you do.
6. **Start:** Press Start. Live values, alarms, loss and gain, run hours and playback then use the live data. While live is on, bit depth and well depth come from the server and are locked. Your own typed values are not changed.

WellArc only reads: it cannot write to the server. The password is sent only to the address you enter. It is stored, encrypted on your device, only if you tick Remember password. So far the live part has been tested with a simulated server, not with a real one, so please try it with us during the free trial before you rely on it.

## Licence and use

- **Licence:** the program opens with a licence code for each device. USD 500 for 6 months or USD 1,000 for a year per device, all modules included.
- **Free trial:** 30 days on up to three devices for a company, in return for written comments. Write to software.ek2026@gmail.com with the device code shown in the licence window.
- **Validation:** [report (PDF)](docs/validation.pdf) with every check, its source, the difference found and the limits of the models.
- **Requirements:** Android 7 or newer, or Windows. One file has three languages: English, Arabic and Persian. Help is in English, Arabic and Persian; the names of tabs and quantities stay in English.
- **Origin and availability:** WellArc is developed in Iran. It is not offered to persons or companies in the United States, or to anyone who may not lawfully buy software from Iran. Buyers elsewhere should check the sanctions and import rules that apply to them.
- **Source code:** this repository holds the download files and the product page only. The source code is not published.
- **Questions:** open an [issue](https://github.com/ebrahimkamyarek-maker/wellarc/issues) or write to software.ek2026@gmail.com or Telegram [@softwareek](https://t.me/softwareek). Do not post well data in an issue.
- **Use:** results are an engineering aid and do not replace the approved well program.

## العربية

<div dir="rtl">

WellArc برنامج متكامل لهندسة الحفر: مخطط ومسار ثلاثي الأبعاد للبئر، والهيدروليك وECD، والتحكم بالبئر، والعزم والسحب، وتحسين الأداء باستخدام MSE وd-exponent، والسمنتة والطين وتسجيل الطين والجيولوجيا والتقارير اليومية. مجموعة واحدة من بيانات البئر تكفي لها جميعًا، دون إنترنت، على أندرويد وويندوز.

| القسم | المحتوى |
|---|---|
| **بيانات البئر والمخطط** | آبار عمودية وموجهة وأفقية وممتدة المدى ومتعددة الأفرع، برية وبحرية. الحفر الدوراني والأنابيب الملفوفة وMPD ودون رايزر وتحت التوازن وبالهواء. يُرسم مخطط البئر من التغليف وعمود الحفر، ثنائي الأبعاد على الجهازين وثلاثي الأبعاد على ويندوز. |
| **الهيدروليك** | الأحجام، وتدفق المضخة وقدرتها، والسرعات، والريولوجيا مع مقارنة النماذج، وفواقد الضغط، ومنحنى ECD، وهيدروليك الحافرة واختيار الفوهات، وتنظيف البئر، وزمن التأخر، وSurge وSwab، وخزان الرحلة، وMPD، وحرارة الدوران. |
| **التحكم بالبئر** | ورقة قتل البئر بطريقة الحفار والانتظار والتثقيل والآبار البحرية، وBullheading، والطريقة الحجمية، وتحمل الرفسة، وكشف الرفسة، والقتل الديناميكي، وفحوص المراكم وBOP. |
| **الحفر الموجه والمسار ثلاثي الأبعاد** | المسح بأقل انحناء، والمخطط مقابل الفعلي، والمسقط والمقطع، وعرض ثلاثي الأبعاد قابل للتدوير، والمحرك وBHA، وخطة الانزلاق، وتجنب التصادم بمخططات Ladder وSpider وTravelling Cylinder، وبئر الإغاثة، وفحص جودة المسح، وملفات WITSML للمسار. |
| **تحسين أداء الحفر** | أفضل WOB وRPM من بياناتك مع خريطة WOB × RPM، واختبار Drill-off، ومنحنيات ROP وMSE، وتآكل الحافرة، والاهتزاز الالتوائي، وسجل الحافرات بتصنيف IADC، والكلال، وتكلفة القدم، والزمن مقابل العمق. |
| **MSE وd-exponent** | MSE بطريقة Teale وHMSE وMSE دون عزم، ومناطق الكفاءة، وd-exponent وdxc المصحح مقابل العمق، والاتجاه الطبيعي وتقدير ضغط المسام بطريقة نسبة Eaton. |
| **الرسوم البيانية** | ROP وWOB وRPM والعزم وضغط الأنبوب القائم والتدفق وحمل الخطاف ووزن الطين وECD وd-exponent وMSE مقابل العمق، مع التكبير وقراءة القيم. |
| **العزم والسحب وتصميم العمود** | حمل الخطاف ونقطة التعادل ومخطط Broomstick وإنزال التغليف والانبعاج والانحناء والاستطالة والاستعصاء والنقطة الحرة وBack-off وJarring والسرعة الحرجة وTon-miles والرفع وتصميم العمود وفق API RP 7G وجرد الأنابيب. |
| **التوسيع Reaming** | حدود التشغيل وسرعة التنظيف وسجل المرات وRPM وROP لكل مرة وتقرير التوسيع. |
| **السمنتة وتصميم التغليف** | السمنتة الأولية وعلى مرحلتين، وتصميم الملاط والخلطة، والاختبارات المخبرية، وهيدروليك العملية، والممركزات، وSqueeze، والإسمنت الرغوي، والسدادات المتوازنة، وهجر البئر، وتصميم التغليف والأنابيب، والفحص ثلاثي المحاور، وتراكم الضغط الحلقي. |
| **سوائل الحفر** | فحوص الطين والتثقيل وSlug والتخفيف وPills والمحاليل الملحية ومعالجة التلوث والتحكم بالمواد الصلبة وفقد الدوران واختيار LCM ونسبة الزيت إلى الماء وجودة الرغوة. |
| **تسجيل الطين** | كروماتوغراف الغاز مع نسب Pixler، والفقد والزيادة مع حدود إنذار، وDrilling break، وسجل بئر رسومي يضم الصخور والغاز ومنحنيات الحفر. |
| **الجيولوجيا ونافذة الطين** | قمم التكوينات والصخور ومقارنة الآبار والتوقعات وتفسير السجلات والميل والسماكة ونافذة ضغط المسام والتكسير والانهيار. |
| **التقارير** | تقارير يومية لممثل الشركة والطين وتسجيل الطين والجيولوجي، مع الأنشطة والوقت غير المنتج والمخزون والاعتماد وسجل التغييرات. الإخراج بصيغة PDF وWord وExcel. |
| **جداول الأنابيب** | أنابيب الحفر مع الوصلات وأعناق الحفر والتغليف والبطانة وأنابيب الإنتاج. |
| **AI Advisor والأوامر الصوتية والبيانات الحية** | يجيب المساعد دون إنترنت عن الأسئلة المتعلقة ببيانات البئر، وينفذ الأوامر، ويعطي ملفات Excel وPDF ورسومًا بيانية. وبمفتاح API الخاص بك تعمل ChatGPT وClaude وGemini وخدمات أخرى داخل البرنامج. التحدث والاستماع بالعربية والفارسية والإنجليزية؛ وعلى أندرويد تعمل الأوامر الصوتية الإنجليزية دون إنترنت، وتستخدم العربية والفارسية خدمة الكلام في الهاتف. يمكن قراءة البيانات الحية من خادم WITSML، وقد اختُبر هذا الجزء حتى الآن مع خادم محاكاة فقط. |

- **التنزيل:** [أندرويد 7 أو أحدث](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-android.apk) أو [ويندوز](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-windows-setup.exe)
- **الترخيص:** لكل حاسوب أو هاتف رمز ترخيص خاص به. سعر البرنامج الكامل 500 دولار أمريكي لستة أشهر أو 1,000 دولار لسنة لكل جهاز، شاملًا جميع الوحدات.
- **تجربة مجانية 30 يومًا:** حتى ثلاثة أجهزة لكل شركة مع فتح جميع الوحدات، ونطلب في المقابل ملاحظات مهندسيكم مكتوبة. راسلنا على software.ek2026@gmail.com أو عبر تيليجرام [@softwareek](https://t.me/softwareek) واذكر شركتك وبلدك ورمز الجهاز الظاهر في نافذة الترخيص.
- **تقرير التحقق:** [كل فحص ومصدره والفرق الناتج، مع حدود النماذج (PDF بالإنجليزية)](docs/validation.pdf)
- **اللغة:** ملف واحد بثلاث لغات: العربية والإنجليزية والفارسية. قسم المساعدة بالعربية والإنجليزية والفارسية، وتبقى أسماء التبويبات والكميات بالإنجليزية.
- **التوفر:** يُطوَّر WellArc في إيران. لا يُعرض على الأشخاص أو الشركات في الولايات المتحدة، ولا على أي جهة لا يجوز لها قانونًا شراء برمجيات من إيران. على المشترين في البلدان الأخرى التحقق من قواعد العقوبات والاستيراد المطبقة عليهم قبل الطلب.

النتائج أداة هندسية مساعدة ولا تحل محل برنامج البئر المعتمد.

### البيانات الحية: كيف تتصل الشركة

القراءة الحية موجودة في نسخة الشركات لأندرويد وويندوز، وهي متوقفة حتى تشغّلها. تستخدم كل شركة خادمها وعنوانها واسم المستخدم وكلمة المرور الخاصة بها. لا يوجد خادم وسيط لـ WellArc.

1. **اطلب من مزود البيانات:** تعطيك شركة تسجيل الطين أو شركة البيانات أربعة أشياء: عنوان WITSML واسم المستخدم وكلمة المرور واسم البئر. اطلب صلاحية قراءة فقط، واطلب السماح لشبكتك بالوصول.
2. **تحقق من نوع الخادم:** يقرأ WellArc خوادم WITSML STORE بالإصدار 1.4.1.1 أو 1.3.1.1 مع سجل زمني. لا يقرأ WITSML 2.x (ETP) ولا WITS Level 0 (التسلسلي أو TCP).
3. **أدخل بيانات الاتصال:** افتح Live ▸ Monitor واجعل Source على WITSML. املأ WITSML URL وUser وPassword ثم اضغط Connect. مثال للعنوان: https://server.company.com/witsml/wmls.asmx. يعمل عنوان http:// مع عنوان IP أو اسم شبكة من كلمة واحدة فقط، وهو غير مشفر.
4. **اختر البئر:** اختر Well وWellbore وTime Log من القوائم التي يرسلها الخادم.
5. **راجع المنحنيات:** يطابق WellArc كل قيمة مع منحنى حسب اسمه ويحوّل وحدته. راجع الجدول. إذا كانت الوحدة ناقصة أو غير معروفة فاخترها بنفسك، وتبقى القيمة فارغة حتى تختارها.
6. **ابدأ:** اضغط Start. بعدها تستخدم القيم الحية والتنبيهات والفقد والزيادة وساعات التشغيل والإعادة البيانات الحية. أثناء التشغيل الحي يأتي عمق الحافرة وعمق البئر من الخادم ويكونان مقفلين. القيم التي أدخلتها لا تتغير.

يقرأ WellArc فقط ولا يستطيع الكتابة على الخادم. تُرسل كلمة المرور إلى العنوان الذي تدخله فقط، ولا تُحفظ مشفرة على جهازك إلا إذا اخترت Remember password. اختُبر الجزء الحي حتى الآن بخادم محاكاة وليس بخادم حقيقي، لذا نرجو تجربته معنا خلال الفترة المجانية قبل الاعتماد عليه.

</div>

## فارسی

<div dir="rtl">

WellArc یک نرم‌افزار کامل مهندسی حفاری است: شماتیک و مسیر سه‌بعدی چاه، هیدرولیک و ECD، کنترل چاه، گشتاور و کشش، بهینه‌سازی با MSE و d‑exponent، سیمان‌کاری، گل، مادلاگینگ، زمین‌شناسی و گزارش روزانه. یک بار داده‌ی چاه را وارد می‌کنید و همه‌ی بخش‌ها از آن استفاده می‌کنند؛ بدون اینترنت، روی اندروید و ویندوز.

| بخش | شامل |
|---|---|
| **داده‌ی چاه و شماتیک** | چاه عمودی، جهت‌دار، افقی، Extended-Reach و چندشاخه، خشکی و دریایی. حفاری دورانی، کویل تیوبینگ، MPD، بدون رایزر، زیرتعادلی و با هوا. شماتیک چاه از روی کیسینگ و رشته‌ی خودتان رسم می‌شود: دوبعدی در هر دو سیستم و سه‌بعدی در ویندوز. |
| **هیدرولیک** | حجم‌ها، دبی و توان پمپ، سرعت‌ها، رئولوژی با مقایسه‌ی مدل‌ها، افت فشار، نمودار ECD، هیدرولیک مته و بهینه‌سازی نازل، تمیزکاری چاه، Lag Time، Surge و Swab، پیمایش و Trip Tank، MPD و دمای گردش. |
| **کنترل چاه** | Kill Sheet به روش حفار، W&W و چاه دریایی، Bullhead، روش حجمی، Lubricate & Bleed، تحمل کیک، تشخیص کیک، Dynamic Kill و بررسی آکومولاتور و BOP. |
| **حفاری جهت‌دار و مسیر سه‌بعدی** | پیمایش با حداقل انحنا، برنامه در برابر واقعی، نمای افقی و مقطع، نمای سه‌بعدی قابل چرخش، موتور و BHA، برنامه‌ی اسلاید، ضدبرخورد با نمودارهای Ladder، Spider و Travelling Cylinder، چاه امدادی، کنترل کیفیت پیمایش و فایل مسیر WITSML. |
| **بهینه‌سازی حفاری** | بهترین WOB و RPM از روی داده‌ی خودتان با نقشه‌ی WOB × RPM، آزمون Drill-off، نمودار ROP و MSE، سایش مته، ارتعاش پیچشی، سابقه‌ی مته با درجه‌بندی IADC، خستگی، هزینه‌ی هر فوت و زمان در برابر عمق. |
| **MSE و d‑exponent** | MSE به روش Teale، HMSE و MSE بدون گشتاور، محدوده‌های بازده، d‑exponent و dxc اصلاح‌شده در برابر عمق، روند نرمال و تخمین فشار منفذی با روش نسبت Eaton. |
| **نمودارها** | ROP، WOB، RPM، گشتاور، فشار استندپایپ، دبی، بار قلاب، وزن گل و ECD، d‑exponent و MSE در برابر عمق، با بزرگ‌نمایی و خواندن مقدار. |
| **گشتاور، کشش و طراحی رشته** | بار قلاب، نقطه‌ی خنثی، نمودار Broomstick، راندن کیسینگ، کمانش، خمش، ازدیاد طول، گیر لوله و Free Point، Back-off، جار، دور بحرانی، Ton-Mile، بالابری، طراحی رشته با API RP 7G و Pipe Tally. |
| **ریمینگ** | حدود کار، سرعت تمیزکاری، ثبت پاس‌ها، RPM و ROP هر پاس و گزارش ریمینگ. |
| **سیمان‌کاری و طراحی کیسینگ** | سیمان‌کاری اولیه و دومرحله‌ای، طراحی دوغاب و ترکیب، آزمایش‌ها، هیدرولیک عملیات، سنترالایزر، Squeeze، سیمان فوم، پلاگ متعادل، متروکه کردن چاه، طراحی کیسینگ و تیوبینگ، بررسی سه‌محوری و افزایش فشار آنولوس. |
| **سیال حفاری** | آزمایش گل، وزن‌دهی، اسلاگ، رقیق‌سازی، Spot Pill، آب‌نمک، درمان آلودگی، کنترل جامدات، هرزروی و انتخاب LCM، نسبت نفت به آب و کیفیت فوم. |
| **مادلاگینگ** | کروماتوگراف گاز با نسبت‌های Pixler، هرزروی و ورود سیال با حد هشدار، Drilling Break و لاگ گرافیکی چاه با لیتولوژی، گاز و منحنی‌های حفاری. |
| **زمین‌شناسی و پنجره‌ی گل** | سرسازندها، لیتولوژی، مقایسه‌ی چاه‌ها، پیش‌بینی، تفسیر لاگ، شیب و ضخامت، پنجره‌ی فشار منفذی، شکست و ریزش. |
| **گزارش‌ها** | گزارش روزانه‌ی Company Man، گل، مادلاگینگ و زمین‌شناس، با فعالیت‌ها، زمان تلف‌شده، موجودی، تأیید و سابقه‌ی تغییر. خروجی PDF، Word و Excel. |
| **جدول لوله‌ها** | لوله‌ی حفاری با تول‌جوینت، کالر، کیسینگ، لاینر و تیوبینگ. |
| **AI Advisor، فرمان صوتی و داده‌ی زنده** | دستیار برنامه بدون اینترنت به پرسش درباره‌ی داده‌های چاه جواب می‌دهد، فرمان‌ها را اجرا می‌کند و اکسل، PDF و نمودار می‌دهد. با کلید API خودتان، ChatGPT، Claude، Gemini و سرویس‌های دیگر هم در برنامه کار می‌کنند. گفتن و شنیدن به فارسی، عربی و انگلیسی است؛ در اندروید فرمان صوتی انگلیسی بدون اینترنت و فارسی و عربی با سرویس گفتار گوشی کار می‌کند. داده‌ی زنده از سرور WITSML خوانده می‌شود؛ این بخش تا امروز فقط با سرور شبیه‌سازی‌شده آزمایش شده است. |

### داده‌ی زنده: شرکت چطور وصل می‌شود

خواندن زنده در نسخه‌ی شرکت اندروید و ویندوز است و تا روشنش نکنید خاموش می‌ماند. هر شرکت سرور، نشانی، نام کاربری و رمز خودش را به کار می‌برد. WellArc سرور واسط ندارد.

1. **از شرکت داده بگیرید:** شرکت مادلاگینگ یا شرکت داده چهار چیز می‌دهد: نشانی WITSML، نام کاربری، رمز و نام چاه. دسترسی فقط‌خواندنی بخواهید و بخواهید شبکه‌ی شما را مجاز کنند.
2. **نوع سرور را بررسی کنید:** WellArc سرور WITSML STORE نسخه‌ی 1.4.1.1 یا 1.3.1.1 را با لاگ زمانی می‌خواند. WITSML 2.x (ETP) و WITS Level 0 (سریال یا TCP) خوانده نمی‌شود.
3. **مشخصات اتصال را وارد کنید:** Live ▸ Monitor را باز کنید و Source را روی WITSML بگذارید. WITSML URL، User و Password را پر کنید و Connect را بزنید. نمونه‌ی نشانی: https://server.company.com/witsml/wmls.asmx. نشانی http:// فقط با IP یا نام شبکه‌ی یک‌کلمه‌ای کار می‌کند و رمزنگاری ندارد.
4. **چاه را انتخاب کنید:** Well، Wellbore و Time Log را از فهرست‌هایی که سرور می‌فرستد انتخاب کنید.
5. **منحنی‌ها را بررسی کنید:** WellArc هر مقدار را از روی نام با یک منحنی جفت و واحدش را تبدیل می‌کند. جدول را بررسی کنید. اگر واحدی نبود یا ناشناخته بود، خودتان انتخاب کنید؛ تا آن زمان مقدار خالی می‌ماند.
6. **شروع کنید:** Start را بزنید. از آن پس مقدارهای زنده، هشدارها، هرزروی و ورود، ساعت کارکرد و بازپخش از داده‌ی زنده استفاده می‌کنند. تا وقتی زنده روشن است، عمق مته و عمق چاه از سرور می‌آید و قفل است. مقدارهایی که خودتان وارد کرده‌اید عوض نمی‌شود.

WellArc فقط می‌خواند و نمی‌تواند چیزی روی سرور بنویسد. رمز فقط به نشانی‌ای می‌رود که وارد کرده‌اید و فقط اگر Remember password را بزنید، رمزشده روی دستگاه خودتان می‌ماند. بخش زنده تا امروز با سرور شبیه‌سازی‌شده آزمایش شده، نه با سرور واقعی؛ پیش از تکیه بر آن، در دوره‌ی آزمایشی رایگان با ما امتحانش کنید.

[معرفی کامل به فارسی](https://ebrahimkamyarek-maker.github.io/wellarc/docs/fa.html) · پشتیبانی: software.ek2026@gmail.com · تلگرام: [@softwareek](https://t.me/softwareek)

</div>

© 2026 EK Software. All rights reserved. The files may be downloaded and installed; they may not be changed or redistributed.
