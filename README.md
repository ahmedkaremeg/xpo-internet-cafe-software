<h1 align="center">XPO</h1>

<p align="center">
  <strong>The whole internet café on one screen.</strong><br>
  PCs and consoles, sessions, the cashier, the mart, stock, shifts, reports and cameras, in one system, in Arabic and English, online and offline.
</p>

<p align="center">
  <a href="https://xpo-copy.vercel.app"><strong>https://xpo-copy.vercel.app</strong></a> ·
  <a href="#install-the-windows-app">Install the Windows app</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#العربية">العربية</a> ·
  <a href="docs/legal/terms.md">Terms</a> ·
  <a href="docs/legal/terms.ar.md">الشروط والأحكام</a>
</p>

<p align="center">
  <img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20·%2064--bit-0078d4?style=flat-square">
  <img alt="Arabic and English" src="https://img.shields.io/badge/UI-Arabic%20%2B%20English-10b981?style=flat-square">
  <img alt="Works offline" src="https://img.shields.io/badge/offline-yes-2563eb?style=flat-square">
  <img alt="Built with Rust" src="https://img.shields.io/badge/till-Rust%20%2B%20Tauri-b7410e?style=flat-square">
  <img alt="Online system on Next.js" src="https://img.shields.io/badge/online-Next.js-000000?style=flat-square">
</p>

<p align="center">
  <img src="docs/hero.png" alt="XPO at the counter: every PC and PlayStation with its live timer, the charge so far and the mart items on the same screen" width="100%">
</p>

## See it in action

<p align="center">
  <img src="docs/demo.gif" alt="Ringing up a sale and closing the day in the XPO Windows app" width="100%">
</p>

A sale at the counter, then the end of the shift with the drawer counted and the report written.

<p align="center">
  <a href="docs/xpo-demo.mp4"><img src="docs/landing-en-hero.png" alt="Play the demo video" width="70%"></a><br>
  <a href="docs/xpo-demo.mp4"><b>▶ Watch the demo video</b></a> · the app at the counter, from the first sale to the closed shift.
</p>

## What XPO is

XPO runs the counter of a gaming venue. A cashier opens a PC or a PlayStation, the clock runs, the player orders a tea, the bill is one number, the shift closes with the drawer counted, and the owner reads the day from a phone.

It is two parts that share one account:

- **The Windows app for the till.** Installed on the counter PC, it starts fullscreen and keeps taking money with no internet at all.
- **The online system in the browser.** The same shop from the owner's phone or laptop: the devices, the reports, the staff, the plan.

## Who it is for

- Internet cafés and cyber cafés with rows of PCs
- PlayStation halls with PS4 and PS5 stations
- Gaming lounges that also sell drinks, snacks and hourly packages
- Owners running more than one branch

## Everything in the system

| | |
|---|---|
| **Devices** | PCs, PS4 and PS5 stations as cards, each with its own rate, a multi-player rate for consoles, a tag when a station is special, and a maintenance state. |
| **Sessions** | Open or timed. Live elapsed time, remaining time, and overtime with an alarm the cashier can mute for one device or for all of them. |
| **The bill** | Device time plus everything the player ordered, one total, with cash received and change due. |
| **Mart and stock** | Products with units, prices and stock counts. Every sale takes from the stock, and restock, count and adjustment are recorded and appear in the reports. |
| **Shifts** | Open a shift, take sales, close it with the drawer counted. The shift report says who opened it, who closed it, what was sold, what was added to the stock, and what should be in the drawer. |
| **Reports** | Revenue, sessions, hours, device and mart revenue, a per-device breakdown, items sold and stock added. Per shift, per day, or over any range you pick, printed or saved as a PDF file. |
| **Customers and wallet** | Customer records with a balance, top-ups, time packages, and paying a session or a sale from the wallet or from the package minutes. |
| **Staff** | Accounts with a permission per section, and edits to the mart locked until the shop's admin allows them. |
| **Cameras** | The venue's cameras listed next to the devices with their connection type (Wi-Fi, DVR/NVR, cloud, RTSP). A web stream opens inside the app; the others open in their own player. |
| **Two languages, two themes** | Arabic and English, right to left and left to right, light and dark. The choice follows the person. |
| **Licence** | A code entered once on the machine and bound to it, checked offline, and it does not outlive the subscription. |

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/dashboard-ar.png" alt="Device dashboard in Arabic"><br><sub><b>Dashboard, Arabic.</b> Every station, its state, its timer and its running total.</sub></td>
<td width="50%"><img src="docs/pos-en.png" alt="Point of sale in English"><br><sub><b>Point of sale.</b> The products, the cart, cash received and the change due.</sub></td>
</tr>
<tr>
<td><img src="docs/pos-ar.png" alt="Point of sale in Arabic"><br><sub><b>The same till in Arabic.</b> Right to left, same screen, same speed.</sub></td>
<td><img src="docs/session-invoice-ar.png" alt="Closing a session with its invoice"><br><sub><b>Closing a session.</b> The time, the rate, the items and the total on one invoice.</sub></td>
</tr>
<tr>
<td><img src="docs/stock-ar.png" alt="Stock and products"><br><sub><b>Stock.</b> Every item with its price, its count, and what ran out.</sub></td>
<td><img src="docs/reports-ar.png" alt="Reports"><br><sub><b>Reports.</b> Revenue, sessions, hours, a per-device breakdown, print or PDF.</sub></td>
</tr>
<tr>
<td><img src="docs/shift-report-ar.png" alt="Shift report"><br><sub><b>Closing a shift.</b> What was sold, what was added, and the drawer counted.</sub></td>
<td><img src="docs/customers-ar.png" alt="Customers and wallet"><br><sub><b>Customers and wallet.</b> Balances, top-ups and time packages.</sub></td>
</tr>
</table>

## The website

The public site is the front door of the product: the plans, the features and the request form, in Arabic and English. These are screenshots of the deployed site, not mockups.

<table>
<tr>
<td width="50%"><img src="docs/landing-ar-hero.png" alt="The landing page in Arabic"><br><sub><b>العربية.</b> The whole café, one screen.</sub></td>
<td width="50%"><img src="docs/landing-en-hero.png" alt="The landing page in English"><br><sub><b>English.</b> The same page, same content.</sub></td>
</tr>
<tr>
<td><img src="docs/landing-ar-features.png" alt="Features section in Arabic"><br><sub><b>What the system does.</b> Every card is a feature that runs today.</sub></td>
<td><img src="docs/landing-en-pricing.png" alt="Plans in English"><br><sub><b>Plans.</b> Monthly or yearly, and the lowest plan carries four cameras.</sub></td>
</tr>
</table>

## What is new in this version

The build attached to the release below is 0.2.4. What it adds over the previous one:

- **Billing in whole pounds.** A session's bill is rounded to the nearest pound, with the half going up, and a session that ran at all costs at least one pound. No piastres in the account: 1.49 is charged 1, 1.50 is charged 2.
- **The rounding in the report.** Every closed session shows what its minutes were worth exactly, what was charged, and the difference, with the sessions charged more and the sessions charged less added up separately and the net underneath, per shift and per day. Printed reports carry the same numbers.
- **A camera permission of its own.** Watching the cameras and adding or editing them are two different things now. The cashier keeps the list and the streams; adding, editing and deleting needs a grant the shop's admin gives by name, and the till refuses the write itself, not just hides the button.
- **Balances as a permission.** Changing a customer's balance needs its own grant, and a cashier without it can file a request that the owner accepts or rejects from the online system, even when the till is offline.
- **Cash change onto a balance.** The change from a cash payment can go onto the customer's balance instead of back in the drawer.
- **Arabic refusals.** A refused write now says what to do next in Arabic instead of showing a database error.
- **A product picker built for landscape,** a refresh key that reloads the screen without losing the cart, and a balance request queue that shows how many operations are waiting to sync.

## Online and offline

The till does not wait for the internet. Sessions, sales, stock and shift closes are written to a database on the shop's own PC, so the counter keeps working when the connection drops, which is exactly the moment a café cannot afford to stop.

What happened while it was offline is queued on the device and goes up to the online system by itself when the connection returns. Coming down is deliberate: the shop's list of devices, products, customers and cameras arrives when it is asked for, with a preview of what will be added before anything is written.

## Install the Windows app

Download the installer from the [latest release](../../releases/latest) of this repository, then follow these steps. The app itself needs the licence code of an active subscription, which comes with the account.

1. Run the setup file. It installs for the user who is signed in, so the cashier's Windows account does not need administrator rights.
2. Windows shows a SmartScreen warning because the installer is not signed with a paid certificate yet. Choose **More info**, then **Run anyway**.
3. Read the terms and tick the box. The installer shows them in Arabic and English, and it installs nothing until the box is ticked. The version you accepted and the date are kept on the machine, and the app shows them in الإعدادات / Settings.
4. The installer asks one question: should the till start with Windows? Answer either way. You can change it later in الإعدادات / Settings.
5. Open XPO and enter the licence code we gave you. It is checked on the machine and kept there, so the app opens with no internet. Without an active subscription the till does not open: it shows a screen with the website address and a button that opens it.
6. Add your devices and their rates, your products, and your staff. Then open a shift and start selling.

**System requirements**

| | |
|---|---|
| Windows | **Windows 10 or Windows 11, 64-bit.** |
| Not supported | Windows 7, Windows 8 and 8.1, and 32-bit Windows of any version. |
| Runtime | WebView2. Windows 11 already has it. The installer carries the runtime, so a machine without it still installs, even with no internet. |
| Disk and memory | The program is small. The shop's data is one local database file on that PC. |
| Display | 1280×800 or larger. The app opens fullscreen by default. |

Uninstalling removes the program, its Start menu shortcut and its entry in Programs and Features. **The shop's data is kept** in `%APPDATA%\app.xpo.rustdemo` unless you tick the box that asks to delete it, because losing a shop's records is worse than leaving a folder behind.

## Plans

Monthly or yearly, in Egyptian pounds, from the public price list. Yearly gives two months free. The 15-day trial is on the website and needs no card; the Windows app itself has no trial, it opens on the licence code of a real subscription.

| Plan | Devices | Cameras | Users | Branches |
|---|---|---|---|---|
| **Basic** · 449 / month · 4,490 / year | up to 14 | up to 4 | 1 | 1 |
| **Pro** · 699 / month · 6,990 / year | up to 30 | up to 8 | 2 | 1 |
| **Business** · 1,149 / month · 11,490 / year | unlimited | up to 40 | 3 | up to 5 |

Customers and the wallet are on Pro and above. Per-staff permissions and the support chat inside the system are on Pro and above too. If a plan goes down, the extra devices stay in the list, greyed out, and the owner picks once which ones keep running. Nothing is deleted.

The full price list, the trial and the sign-up are on the website: **https://xpo-copy.vercel.app**

**The documents.** The terms you accept when you install are in [`docs/legal/terms.md`](docs/legal/terms.md) in English and [`docs/legal/terms.ar.md`](docs/legal/terms.ar.md) in Arabic, with ready HTML copies beside them for this page. The licence that covers the program is [`docs/legal/LICENSE`](docs/legal/LICENSE). The same documents ship inside the program folder in `legal/`.

## Built with

**The till is Rust, with Tauri.** The counter is the one place where waiting costs money: a sale has to land the moment the cashier presses the button. Rust gives a native window with no browser engine to boot, no garbage collector to pause mid-sale, and a small, quiet process on a PC that is also running games. The shop lives in one SQLite file on that machine, so a sale is a local write, not a request that can time out. Tauri keeps the window thin: the interface follows the same design as the online system, drawn by the WebView2 runtime Windows already has.

**The online system is Next.js and React, with PostgreSQL.** The owner opens it on a phone, often on a slow connection, so the pages are rendered on the server and shipped small. One codebase serves the dashboard, the reports and the plans, and it uses the same screens and the same translations as the desktop app, so the two stay in step.

Staff can sign in with no internet: the online system issues a signed login grant, and the app verifies its Ed25519 signature on the machine before letting anyone in. The till's own access is a lease with an end date, and if the machine's clock disagrees with the last check or the lease runs out, the app asks to verify again instead of opening.

## Built to be quick at the counter

Most of the work in the till is the work that removes steps from a cashier's day:

- One screen for the floor. Every station, its state, its timer and its running total, with the button that starts or ends a session right there.
- The bill is one number. Device time and everything the player ordered are added as they happen, so closing a session is a confirmation, not a calculation.
- Enter works where it should. The licence screen and the sign-in screen submit from the keyboard, like any form.
- Every PDF is a real file. Reports and shift reports save straight to the Downloads folder with one click, with no print dialog to fight and no "Save as PDF" detour.
- The drawer is checked by the system. The shift report says what should be in the drawer, so a difference is visible before the cashier goes home.
- The till opens ready: fullscreen on the counter PC, and it starts with Windows if the shop asked for that.
- Nothing is lost on a bad night. What happened offline is queued on the device and sent when the connection is back, and the same numbers appear in the reports either way.

---

<div dir="rtl" align="right">

<h2 id="العربية">العربية</h2>

**XPO** نظام إدارة للسايبرات وصالات البلاي‌ستيشن: الأجهزة والجلسات، الكاشير والمتجر، المخزون، الورديات، التقارير، الكاميرات، ومحافظ العملاء، في نظام واحد، بالعربية والإنجليزية، ويعمل مع الإنترنت وبدونه.

**لمن؟** لأصحاب السايبرات ومقاهي الإنترنت التي فيها صفوف من أجهزة الكمبيوتر، وصالات البلاي‌ستيشن ٤ و٥، وصالات الألعاب التي تبيع المشروبات والسناكس، ولمن يدير أكثر من فرع.

**نظامان بحساب واحد:**

- **تطبيق ويندوز للكاشير:** يُثبَّت على جهاز الكاشير، ويفتح بملء الشاشة، ويستمر في البيع دون إنترنت إطلاقاً.
- **النظام على الإنترنت:** المتجر نفسه من هاتف المالك أو حاسبه: الأجهزة، والتقارير، والموظفون، والباقة.

**ما يفعله النظام:**

- **الأجهزة:** أجهزة الكمبيوتر والبلاي‌ستيشن كبطاقات، لكل جهاز سعره، وسعر خاص للعب الجماعي، وحالة صيانة، ووسم للجهاز المميز.
- **الجلسات:** جلسة مفتوحة أو بوقت محدد، مع الوقت المنقضي والمتبقي، وحساب الوقت الإضافي، وتنبيه يمكن كتمه لجهاز واحد أو للجميع.
- **الفاتورة:** وقت الجهاز مع كل ما طلبه اللاعب في رقم واحد، مع المبلغ المستلم والباقي.
- **المتجر والمخزون:** أصناف بأسعارها ووحداتها وأرصدتها، وكل بيعة تخصم من المخزون، والتوريد والجرد والتسويات مسجلة وتظهر في التقارير.
- **الورديات:** تفتح وردية وتسجل المبيعات وتغلقها بجرد الدرج، وتقرير الوردية يوضح من فتحها ومن أغلقها وما بِيع وما أُضيف إلى المخزون وما يجب أن يكون في الدرج.
- **التقارير:** الإيراد، والجلسات، والساعات، وإيراد الأجهزة والمتجر، وتفصيل لكل جهاز، والأصناف المباعة، والمخزون المضاف، لكل وردية أو ليوم أو لفترة تختارها، مطبوعة أو محفوظة في ملف PDF.
- **العملاء والمحفظة:** بيانات العملاء وأرصدتهم، والشحن، وباقات الوقت، والدفع من المحفظة أو من دقائق الباقة.
- **الموظفون:** حساب لكل موظف بصلاحية لكل قسم، وتعديل المتجر مقفول حتى يسمح به المسؤول.
- **الكاميرات:** كاميرات المحل بجانب الأجهزة مع نوع الاتصال (واي فاي، أو DVR/NVR، أو سحابة، أو RTSP)، وفتح البث من الشاشة نفسها.
- **العربية والإنجليزية، والوضعان الفاتح والداكن:** الواجهة بالعربية والإنجليزية، من اليمين إلى اليسار ومن اليسار إلى اليمين، والاختيار يتبع المستخدم.
- **الترخيص:** كود يُكتب مرة على الجهاز ويُربط به، ويُتحقق منه دون إنترنت، ولا يتجاوز مدة الاشتراك.

**على الإنترنت وبدونه:** يكتب الكاشير كل شيء في قاعدة بيانات على جهاز المحل، فيستمر العمل عند انقطاع الشبكة. وما جرى دون إنترنت يُحفظ في قائمة على الجهاز ويُرسَل إلى النظام على الإنترنت تلقائياً عند عودة الاتصال، ويُنزَّل ما على الخادم عند الطلب مع معاينة قبل الكتابة.

**متطلبات التشغيل:** ويندوز ١٠ أو ويندوز ١١، ٦٤ بت. لا يعمل على ويندوز ٧ أو ٨، ولا على نسخ ٣٢ بت.

**التثبيت:** شغّل ملف الإعداد، واختر «مزيد من المعلومات» ثم «تشغيل على أي حال» عند تحذير SmartScreen لأن الملف غير موقَّع بعد، ثم أدخل كود الترخيص. ولا يفتح الكاشير بدون اشتراك سارٍ: تظهر شاشة بعنوان الموقع وزر يفتحه. التثبيت لمستخدم الجهاز فلا يحتاج صلاحيات مدير، ويمكن أن يبدأ البرنامج مع ويندوز إن اخترت ذلك. وإزالة البرنامج تحذف البرنامج واختصاره، وتُبقي بيانات المحل.

**الباقات:** أساسي ٤٤٩ جنيهاً شهرياً (٤٤٩٠ سنوياً)، احترافي ٦٩٩ (٦٩٩٠ سنوياً)، مؤسسات ١١٤٩ (١١٤٩٠ سنوياً)، والاشتراك السنوي يوفّر شهرين. والتجربة ١٥ يوماً على الموقع دون بطاقة، ولا توجد نسخة تجريبية في تطبيق الكاشير. القائمة الكاملة والتجربة والتسجيل على الموقع: **https://xpo-copy.vercel.app**

**ما الجديد في هذا الإصدار (0.2.4):** الحساب بالجنيه الصحيح: يُقرَّب إلى أقرب جنيه والنصف للأعلى، وأقل جلسة بجنيه واحد، فلا قروش في الحساب (1.49 تصبح 1، و1.50 تصبح 2). والتقارير تعرض لكل جلسة قيمة وقتها بالضبط، وما حُسب فعلاً، والفرق بينهما، مع مجموع الزيادة ومجموع النقص والصافي، ولكل وردية ولكل يوم. وصلاحية مستقلة للكاميرات: المشاهدة شيء والإضافة والتعديل شيء آخر يحتاج إذناً يمنحه المسؤول بالاسم، ويرفض البرنامج الكتابة نفسها لا الزر فقط. وصلاحية مستقلة للأرصدة، وطلب رصيد يُسجَّل على الجهاز دون إنترنت ويقبله المالك أو يرفضه من النظام على الإنترنت. والباقي من الدفع النقدي يمكن تحويله إلى رصيد العميل بدل رده نقداً. ورسائل الرفض صارت بالعربية تشرح ما يجب فعله. واختيار المنتج صار مناسباً للشاشة العرضية، مع مفتاح تحديث للشاشة دون فقدان السلة، وعدّاد يبيّن عدد العمليات المنتظرة للمزامنة.

**التنزيل:** ملف التثبيت في قسم Releases في هذا المستودع، ولا يوجد كود مصدري فيه.

**بُني بـ:** تطبيق الكاشير بلغة Rust مع Tauri، لأن الكاشير هو المكان الذي يكون فيه الانتظار خسارة: نافذة أصلية بلا محرك متصفح يُقلع، وكتابة محلية في قاعدة بيانات واحدة على الجهاز، فلا تنتظر البيعة شبكة. والنظام على الإنترنت بـ Next.js وReact مع PostgreSQL، لتُعرض الصفحات من الخادم سريعة على الهاتف، ويتبع النظامان التصميم نفسه والترجمات نفسها بالعربية والإنجليزية.

</div>

---

## Keywords

`internet cafe software` · `cyber cafe management` · `PlayStation lounge` · `gaming lounge software` · `cafe POS` · `session billing` · `offline-first` · `Arabic RTL` · `Egypt` · `Rust` · `Tauri` · `Next.js`

## About this repository

This repository presents the product. The application source is private. The screenshots are taken from the Windows app on a demo venue with made-up names, products and numbers.
