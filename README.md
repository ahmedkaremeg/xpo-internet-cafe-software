<img src="docs/banner.png" alt="XPO — internet cafe, cyber cafe and PlayStation lounge management" width="100%">

# XPO

**Management software for internet cafés, cyber cafés, gaming lounges and PlayStation halls.**
Sessions, point of sale, stock, shifts, reports, cameras and customer wallets in one place — Arabic-first, fully bilingual, and it keeps taking money when the internet drops.

![XPO in use: starting a session, ringing up a sale, reading the report](docs/demo.gif)

<p>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000?style=flat-square">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square">
  <img alt="Postgres" src="https://img.shields.io/badge/PostgreSQL-Prisma-336791?style=flat-square">
  <img alt="Arabic and English" src="https://img.shields.io/badge/UI-Arabic%20%2B%20English-10b981?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-yes-2563eb?style=flat-square">
</p>

---

## What it is

XPO runs the counter of a gaming venue. A cashier opens a device, the clock runs, the player orders a drink, the bill is one number, the shift closes with the drawer counted, and the owner reads the day from a phone.

It is a web application. It runs in any browser on the counter PC, the owner's laptop or a phone, and it also ships as a Windows desktop app for the till itself. Both talk to the same account.

## Who it is for

- Internet cafés and cyber cafés with rows of PCs
- PlayStation halls with PS4 and PS5 stations
- Gaming lounges that also sell drinks, snacks and hourly packages
- Owners running more than one branch

## What it does

| | |
|---|---|
| **Sessions** | Start a PC, PS4 or PS5 session as continuous (stop when the customer leaves) or timed. Live elapsed time, remaining time, overtime with an alarm the cashier can mute per device or all at once. |
| **Point of sale** | Ring up items from the counter or straight onto a running session. Cash received, change due, receipt printed or shown on screen. |
| **Stock** | Product list with units, prices and stock counts. Adding an item to a session deducts it. Low-stock and out-of-stock states are visible before the customer asks. |
| **Shifts** | Open a shift, close it, count the drawer, and get a shift report that can be printed or downloaded. Every sale and session belongs to a shift. |
| **Reports** | Revenue, sessions, hours played, device charges, mart revenue, per-device breakdown, per-shift export, date range. Print output is always white, even in dark mode. |
| **Customers and wallet** | Customer records with balances, top-ups and packages, and paying a session or a sale from the wallet. |
| **Cameras** | Cameras listed next to the devices with their connection type (Wi-Fi, DVR/NVR, cloud, RTSP), live view where the stream is a web stream, and one click to open the rest. |
| **Employees** | Staff accounts with per-section permissions: dashboard, devices, mart, reports, chat, cameras, mart editing. The plan caps how many users an account may have. |
| **Branches** | Each branch is its own account with its own devices, staff, stock and reports. The Business plan covers five branches. |
| **Offline** | The cashier screens are cached on the device, so the till opens and works with no internet. Sessions, sales and shift closes are queued on the device and go to the server by themselves when the connection returns. |
| **Licensing** | Each venue gets a licence code, entered once on the machine and bound to it. It is checked offline against a signed token and never outlives the subscription. |

### The interface

Arabic and English, both complete, right-to-left and left-to-right, dark and light. The language and the theme follow the person from the landing page into the system.

<table>
<tr>
<td width="50%"><img width="480" src="docs/screenshots/02-dashboard.png" alt="Device dashboard"><br><sub><b>Dashboard</b> — every PC, PS4 and PS5 with its state and a start button</sub></td>
<td width="50%"><img width="480" src="docs/screenshots/03-mart.png" alt="Point of sale"><br><sub><b>Point of sale</b> — items on the left, the running cart on the right</sub></td>
</tr>
<tr>
<td><img width="480" src="docs/screenshots/04-reports.png" alt="Reports"><br><sub><b>Reports</b> — revenue, sessions, hours, per-device breakdown, print and PDF</sub></td>
<td><img width="480" src="docs/screenshots/05-cameras.png" alt="Cameras"><br><sub><b>Cameras</b> — the venue's cameras beside the devices</sub></td>
</tr>
<tr>
<td><img width="480" src="docs/screenshots/07-dashboard-arabic.png" alt="Dashboard in Arabic"><br><sub><b>Arabic, right to left</b> — the same dashboard</sub></td>
<td><img width="480" src="docs/screenshots/08-mart-arabic.png" alt="Point of sale in Arabic"><br><sub><b>Arabic point of sale</b> — same screen, Arabic interface</sub></td>
</tr>
<tr>
<td><img width="480" src="docs/screenshots/01-landing.png" alt="Landing page"><br><sub><b>Landing page</b> — plans and sign-up</sub></td>
<td><img width="480" src="docs/screenshots/06-settings.png" alt="Settings"><br><sub><b>Settings</b> — devices, categories, staff, password</sub></td>
</tr>
</table>

## How it compares

The market splits in two. International tools are mature and English-first, built around Windows clients and game libraries. The Arabic tools built for Egypt and the Gulf are close to the local way of working and several of them already work offline. XPO sits in the second group, with a browser-based system and a desktop shell.

Everything below is from the vendors' own public pages (December 2026). Where a competitor is stronger, it says so.

| | **XPO** | [HandyCafe](https://handycafe.com/en/features) | [iCafeCloud](https://www.icafecloud.com/) | [وقتك / Waqtak](https://waqtak.app/) | [PlayMasr](https://playmasr.com/) |
|---|---|---|---|---|---|
| Interface | Arabic **and** English, both complete, RTL | English-first, Arabic in some materials | English-first | Arabic | Arabic |
| Where it runs | Browser + Windows desktop app | Windows client on each PC | Windows client + cloud panel | Local install | Local install |
| Works with no internet | Yes — screens cached, writes queued and synced | Local network, licence checks online | Cloud-first | Yes | Yes |
| PC sessions and billing | Yes | Yes | Yes | Yes | Yes |
| PlayStation power / rest control | No | **Yes** — console switched on and put to rest | Console TV screen | **Yes** — timer over the game, game frozen at time-up | **Yes** — screen control |
| Game library and shared licence pool | No | No | **Yes** | No | No |
| Billiards tables | No | No | No | **Yes** | No |
| Point of sale and stock | Yes | Yes | Yes | Yes | Yes |
| Shifts with cash count | Yes | Yes | Yes | Yes | Yes |
| Customer accounts and wallet | Yes (Pro and Business) | Yes | Yes (member portal, app, kiosk) | Partly | Yes |
| Cameras inside the system | **Yes** — Wi-Fi, DVR/NVR, cloud and RTSP cameras listed per venue | No | No | No | No |
| Multi-branch | Yes — Business plan, five branches | Zones, one venue | Multi-venue | Several venues | Several venues |
| Staff permissions | Yes — per section | Yes | Yes | Yes | Yes |
| Player-facing app or kiosk | No | No | **Yes** — member app, kiosk, TV lock screen | No | No |
| Pricing model | Monthly per venue, device and camera caps per plan | Monthly per PC | Per venue | Per venue | Per venue |

**What XPO does that the others in this table do not:** cameras managed inside the same system as the sessions and the till, and a complete Arabic *and* English interface in one product rather than one language with translations bolted on.

**What XPO does not do yet, stated plainly:** it does not switch PlayStation consoles on or off, it does not pool game licences, it does not run billiards tables, and it has no player-facing app or self-service kiosk. Venues that need console power control or a game library should look at HandyCafe, iCafeCloud or Waqtak.

## Plans

Monthly, in Egyptian pounds, from the public price list. A 15-day trial needs no card.

| Plan | Devices | Cameras | Users | Customers and wallet | Branches |
|---|---|---|---|---|---|
| **Basic** — 449 | 14 | 2 | 1 | — | 1 |
| **Pro** — 699 | 30 | 8 | 2 | Yes | 1 |
| **Business** — 1,149 | unlimited | 40 | 3 | Yes | 5 |

There is also a 90-day offer at 1,199.

## Built with

Next.js 16 and React 19 on the App Router, TypeScript, Tailwind CSS 4, PostgreSQL through Prisma, `next-intl` for the two languages, Auth.js for sign-in, an Electron shell for the Windows till, and a service worker for the offline screens. Licences are Ed25519-signed tokens checked on the device, so the till opens with no network and cannot be extended by moving the Windows clock.

## About this repository

This repository is the presentation of the product, not its source. The application code is private. Screenshots and the animation are taken from the running application.

---

<div dir="rtl" align="right">

## بالعربي

**XPO** نظام إدارة للكافيهات وصالات البلايستيشن ومحلات السيبر: الجلسات، الكاشير، المخزن، الورديات، التقارير، الكاميرات، ومحافظ العملاء — في مكان واحد. عربي بالكامل، وإنجليزي بالكامل، وبيشتغل لما النت يقطع.

**لمين؟** محلات السيبر والكافيهات اللي فيها أجهزة كمبيوتر، وصالات البلايستيشن ٤ و٥، والجيمنج لاونج اللي بيبيع مشروبات وسناكس، وأصحاب الفروع المتعددة.

**أهم اللي بيعمله:**

- **الجلسات:** تفتح جهاز كمبيوتر أو بلايستيشن جلسة مفتوحة أو بوقت محدد، والوقت المنقضي والمتبقي قدام الكاشير، وتنبيه لما الوقت يخلص تقدر تكتمه لجهاز واحد أو للكل.
- **الكاشير والمخزن:** تبيع من الكاشير أو تضيف الأوردر على الجلسة، والمخزون بينقص لوحده، والباقي والمستلم بيتحسبوا.
- **الورديات:** تفتح وردية وتقفلها بجرد الدرج، وتطلع تقرير الوردية مطبوع أو محمّل.
- **التقارير:** الإيراد، عدد الجلسات، الساعات، إيراد المتجر، تفصيل كل جهاز، ومدة تختارها بنفسك. الطباعة بيضاء دايماً.
- **العملاء والمحفظة:** رصيد العميل، الشحن، الباقات، والدفع من المحفظة.
- **الكاميرات:** كاميرات المحل جوه النظام نفسه بأنواع الاتصال المختلفة (واي فاي، DVR، كلاود، RTSP).
- **الموظفون:** حساب لكل موظف بصلاحيات لكل قسم، والباقة بتحدد عدد المستخدمين.
- **الفروع:** كل فرع حساب لوحده بأجهزته وموظفيه ومخزنه وتقاريره، وباقة الأعمال بتغطي خمس فروع.
- **بدون إنترنت:** شاشات الكاشير متخزنة على الجهاز، فالتل يفتح ويشتغل والنت مقطوع، وكل جلسة أو بيعة أو قفل وردية بتتسجل على الجهاز وتطلع للسيرفر لوحدها أول ما النت يرجع.
- **الترخيص:** كود لكل محل، بيتكتب مرة على الجهاز وبيتربط بيه، وبيتأكد منه بدون إنترنت، وبيقف في نفس يوم انتهاء الاشتراك.

**المقارنة بصراحة:** في السوق برامج أقوى في حاجات معينة — HandyCafe وWaqtak بيشغلوا ويقفلوا البلايستيشن نفسه، وiCafeCloud عنده مكتبة ألعاب وتراخيص مشتركة وتطبيق للاعبين، ووقتك عنده طاولات بلياردو. XPO مش بيعمل الحاجات دي. اللي بيميزه إن الكاميرات جوه نفس النظام، وإن العربي والإنجليزي كاملين في نفس المنتج، وإنه ويب + تطبيق ويندوز مش برنامج ويندوز بس.

**الباقات:** أساسية ٤٤٩، احترافية ٦٩٩، أعمال ١,١٤٩ جنيه شهرياً، وتجربة ١٥ يوم.

</div>

---

## Keywords

`internet cafe software` · `cyber cafe management` · `PlayStation lounge` · `gaming lounge software` · `cafe POS` · `session billing` · `offline-first` · `Arabic RTL` · `Egypt` · `Next.js`
