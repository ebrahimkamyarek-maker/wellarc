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
| **AI Advisor, voice and live data** | AI Advisor prepares a question from your well data for an AI service and brings the answer back. Voice commands work offline. Live data can be read from a WITSML server; this part has so far been tested with a simulated server only. |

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
| Android 7 or newer | [WellArc-1.0.0-android.apk](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-android.apk) (81 MB) | `bad1e00fd698ce2df45e6b60e57c1ad015bf5d6a6c6be9aa0e77595f3788aee2` |
| Windows | [WellArc-1.0.0-windows-setup.exe](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-windows-setup.exe) (11 MB) | `f055949406f0742fa3a047ed9479561f4ceac69dfc1e16b8d6eb86bc0bda56d9` |

Compare the SHA-256 of the file with the table before you install.

## Licence and use

- **Licence:** the program opens with a licence code for each device. USD 500 for 6 months or USD 1,000 for a year per device, all modules included.
- **Free trial:** 30 days on up to three devices for a company, in return for written comments. Write to software.ek2026@gmail.com with the device code shown in the licence window.
- **Validation:** [report (PDF)](docs/validation.pdf) with every check, its source, the difference found and the limits of the models.
- **Requirements:** Android 7 or newer, or Windows. One file has three languages: English, Arabic and Persian. In Arabic, the names of tabs and quantities and the Help section are in English.
- **Origin and availability:** WellArc is developed in Iran. It is not offered to persons or companies in the United States, or to anyone who may not lawfully buy software from Iran. Buyers elsewhere should check the sanctions and import rules that apply to them.
- **Source code:** this repository holds the download files and the product page only. The source code is not published.
- **Questions:** open an [issue](https://github.com/ebrahimkamyarek-maker/wellarc/issues) or write to software.ek2026@gmail.com. Do not post well data in an issue.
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
| **AI Advisor والأوامر الصوتية والبيانات الحية** | يجهز AI Advisor سؤالًا من بيانات البئر لخدمة ذكاء اصطناعي ثم يعيد الجواب إلى البرنامج. تعمل الأوامر الصوتية دون إنترنت. يمكن قراءة البيانات الحية من خادم WITSML، وقد اختُبر هذا الجزء حتى الآن مع خادم محاكاة فقط. |

- **التنزيل:** [أندرويد 7 أو أحدث](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-android.apk) أو [ويندوز](https://github.com/ebrahimkamyarek-maker/wellarc/raw/main/downloads/WellArc-1.0.0-windows-setup.exe)
- **الترخيص:** لكل حاسوب أو هاتف رمز ترخيص خاص به. سعر البرنامج الكامل 500 دولار أمريكي لستة أشهر أو 1,000 دولار لسنة لكل جهاز، شاملًا جميع الوحدات.
- **تجربة مجانية 30 يومًا:** حتى ثلاثة أجهزة لكل شركة مع فتح جميع الوحدات، ونطلب في المقابل ملاحظات مهندسيكم مكتوبة. راسلنا على software.ek2026@gmail.com واذكر شركتك وبلدك ورمز الجهاز الظاهر في نافذة الترخيص.
- **تقرير التحقق:** [كل فحص ومصدره والفرق الناتج، مع حدود النماذج (PDF بالإنجليزية)](docs/validation.pdf)
- **اللغة:** ملف واحد بثلاث لغات: العربية والإنجليزية والفارسية. في العربية تبقى أسماء التبويبات والكميات وقسم المساعدة بالإنجليزية.
- **التوفر:** يُطوَّر WellArc في إيران. لا يُعرض على الأشخاص أو الشركات في الولايات المتحدة، ولا على أي جهة لا يجوز لها قانونًا شراء برمجيات من إيران. على المشترين في البلدان الأخرى التحقق من قواعد العقوبات والاستيراد المطبقة عليهم قبل الطلب.

النتائج أداة هندسية مساعدة ولا تحل محل برنامج البئر المعتمد.

</div>

## فارسی

<div dir="rtl">

WellArc یک نرم‌افزار کامل مهندسی حفاری است: شماتیک و مسیر سه‌بعدی چاه، هیدرولیک و ECD، کنترل چاه، گشتاور و کشش، بهینه‌سازی با MSE و d-exponent، سیمان‌کاری، گل، مادلاگینگ، زمین‌شناسی و گزارش روزانه. یک بار داده‌ی چاه را وارد می‌کنید و همه‌ی بخش‌ها از آن استفاده می‌کنند؛ بدون اینترنت، روی اندروید و ویندوز.

| بخش | شامل |
|---|---|
| **داده‌ی چاه و شماتیک** | چاه عمودی، جهت‌دار، افقی، Extended-Reach و چندشاخه، خشکی و دریایی. حفاری دورانی، کویل تیوبینگ، MPD، بدون رایزر، زیرتعادلی و با هوا. شماتیک چاه از روی کیسینگ و رشته‌ی خودتان رسم می‌شود: دوبعدی در هر دو سیستم و سه‌بعدی در ویندوز. |
| **هیدرولیک** | حجم‌ها، دبی و توان پمپ، سرعت‌ها، رئولوژی با مقایسه‌ی مدل‌ها، افت فشار، نمودار ECD، هیدرولیک مته و بهینه‌سازی نازل، تمیزکاری چاه، Lag Time، Surge و Swab، پیمایش و Trip Tank، MPD و دمای گردش. |
| **کنترل چاه** | Kill Sheet به روش حفار، W&W و چاه دریایی، Bullhead، روش حجمی، Lubricate & Bleed، تحمل کیک، تشخیص کیک، Dynamic Kill و بررسی آکومولاتور و BOP. |
| **حفاری جهت‌دار و مسیر سه‌بعدی** | پیمایش با حداقل انحنا، برنامه در برابر واقعی، نمای افقی و مقطع، نمای سه‌بعدی قابل چرخش، موتور و BHA، برنامه‌ی اسلاید، ضدبرخورد با نمودارهای Ladder، Spider و Travelling Cylinder، چاه امدادی، کنترل کیفیت پیمایش و فایل مسیر WITSML. |
| **بهینه‌سازی حفاری** | بهترین WOB و RPM از روی داده‌ی خودتان با نقشه‌ی WOB × RPM، آزمون Drill-off، نمودار ROP و MSE، سایش مته، ارتعاش پیچشی، سابقه‌ی مته با درجه‌بندی IADC، خستگی، هزینه‌ی هر فوت و زمان در برابر عمق. |
| **MSE و d-exponent** | MSE به روش Teale، HMSE و MSE بدون گشتاور، محدوده‌های بازده، d-exponent و dxc اصلاح‌شده در برابر عمق، روند نرمال و تخمین فشار منفذی با روش نسبت Eaton. |
| **نمودارها** | ROP، WOB، RPM، گشتاور، فشار استندپایپ، دبی، بار قلاب، وزن گل و ECD، d-exponent و MSE در برابر عمق، با بزرگ‌نمایی و خواندن مقدار. |
| **گشتاور، کشش و طراحی رشته** | بار قلاب، نقطه‌ی خنثی، نمودار Broomstick، راندن کیسینگ، کمانش، خمش، ازدیاد طول، گیر لوله و Free Point، Back-off، جار، دور بحرانی، Ton-Mile، بالابری، طراحی رشته با API RP 7G و Pipe Tally. |
| **ریمینگ** | حدود کار، سرعت تمیزکاری، ثبت پاس‌ها، RPM و ROP هر پاس و گزارش ریمینگ. |
| **سیمان‌کاری و طراحی کیسینگ** | سیمان‌کاری اولیه و دومرحله‌ای، طراحی دوغاب و ترکیب، آزمایش‌ها، هیدرولیک عملیات، سنترالایزر، Squeeze، سیمان فوم، پلاگ متعادل، متروکه کردن چاه، طراحی کیسینگ و تیوبینگ، بررسی سه‌محوری و افزایش فشار آنولوس. |
| **سیال حفاری** | آزمایش گل، وزن‌دهی، اسلاگ، رقیق‌سازی، Spot Pill، آب‌نمک، درمان آلودگی، کنترل جامدات، هرزروی و انتخاب LCM، نسبت نفت به آب و کیفیت فوم. |
| **مادلاگینگ** | کروماتوگراف گاز با نسبت‌های Pixler، هرزروی و ورود سیال با حد هشدار، Drilling Break و لاگ گرافیکی چاه با لیتولوژی، گاز و منحنی‌های حفاری. |
| **زمین‌شناسی و پنجره‌ی گل** | سرسازندها، لیتولوژی، مقایسه‌ی چاه‌ها، پیش‌بینی، تفسیر لاگ، شیب و ضخامت، پنجره‌ی فشار منفذی، شکست و ریزش. |
| **گزارش‌ها** | گزارش روزانه‌ی Company Man، گل، مادلاگینگ و زمین‌شناس، با فعالیت‌ها، زمان تلف‌شده، موجودی، تأیید و سابقه‌ی تغییر. خروجی PDF، Word و Excel. |
| **جدول لوله‌ها** | لوله‌ی حفاری با تول‌جوینت، کالر، کیسینگ، لاینر و تیوبینگ. |
| **AI Advisor، فرمان صوتی و داده‌ی زنده** | AI Advisor از داده‌ی چاه برای سرویس هوش مصنوعی پرسش می‌سازد و پاسخ را به برنامه برمی‌گرداند. فرمان صوتی بدون اینترنت کار می‌کند. داده‌ی زنده از سرور WITSML خوانده می‌شود؛ این بخش تا امروز فقط با سرور شبیه‌سازی‌شده آزمایش شده است. |

[معرفی کامل به فارسی](https://ebrahimkamyarek-maker.github.io/wellarc/docs/fa.html) · تماس: software.ek2026@gmail.com

</div>

© 2026 EK Software. All rights reserved. The files may be downloaded and installed; they may not be changed or redistributed.
