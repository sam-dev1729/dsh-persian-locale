# بستهٔ زبان فارسی برای DeepSeek Harness

**نسخه:** 1.2.1 · **DSH تست‌شده:** 0.3.0-rc.4 · **مخزن:** [sam-dev1729/dsh-persian-locale](https://github.com/sam-dev1729/dsh-persian-locale)

پلاگینی برای [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) که رابط وب و دسکتاپ را فارسی می‌کند و هنگام فعال‌بودن فارسی، چیدمان صفحه را راست‌به‌چپ (RTL) می‌کند.

[English documentation](#english)

## امکانات

- ترجمهٔ فارسی رابط کاربری برای ۹۱ فضای‌نام (namespace) سرویس locale کلاینت DSH؛ در مجموع ۵٬۲۱۷ کلید از ۵٬۴۵۰ کلید انگلیسی ترجمه شده‌اند. هر ۱۶ فضای‌نام تازهٔ نسخهٔ 0.3 پوشش داده شده‌اند؛ باقی‌مانده نام محصول یا شناسه‌های فنی و قالب‌های عددی است که عمداً انگلیسی می‌مانند.
- افزودن گزینهٔ **فارسی** به **Settings → General → Language**.
- چیدمان راست‌به‌چپ برای صفحهٔ فارسی؛ سایدبار، ستون گفتگو، کادر پیام و پنل‌ها آینه می‌شوند.
- کلیدهای ترجمه‌نشده به انگلیسی برمی‌گردند؛ بنابراین پوشش ناقص رابط را از کار نمی‌اندازد.
- بدون درخواست شبکه، بدون تلمتری و بدون تغییر در داده‌های حساب یا گفتگو.

## نصب

### روش اول: نصب مستقیم از GitHub (پیشنهادی)

1. DSH را باز کنید و به **Settings → Plugins** بروید (در رابط فارسی: «تنظیمات ← پلاگین‌ها»).
2. **Add plugin** («افزودن پلاگین») را بزنید.
3. آدرس مخزن را وارد کنید:

   ```text
   https://github.com/sam-dev1729/dsh-persian-locale
   ```

4. **Install** را بزنید و پیام‌های تأیید/راه‌اندازی را دنبال کنید.
5. اگر پلاگین بعد از نصب فعال نبود، در همان صفحه **Persian language pack** را فعال کنید.
6. اگر DSH از شما خواست، آن را دوباره راه‌اندازی کنید.

### روش دوم: نصب از پوشهٔ محلی

```powershell
git clone https://github.com/sam-dev1729/dsh-persian-locale.git
```

سپس در **Settings → Plugins → Add plugin** مسیر پوشه‌ای را که کلون کرده‌اید وارد کنید. این پوشه باید `package.json` و `cordis.patch.yml` را در ریشهٔ خود داشته باشد.

### پیش‌نیازها

- DSH Desktop یا رابط وب DSH با Plugin Manager.
- نسخهٔ تست‌شده: `0.3.0-rc.4`. این پلاگین مخصوص رابط کلاینت (وب/دسکتاپ) است و CLI یا headless DSH را تغییر نمی‌دهد.

## استفاده

1. به **Settings → General** بروید (در رابط فارسی: «تنظیمات ← عمومی»).
2. بخش **Language** («زبان») را پیدا کنید و **فارسی** را انتخاب کنید.
3. اگر گزینهٔ زبان فوراً ظاهر نشد، صفحه را نوسازی کنید.
4. انتخاب شما به‌صورت `locale.preference` ذخیره می‌شود و بعد از راه‌اندازی مجدد هم باقی می‌ماند.

اگر زبان مرورگر یا سیستم‌عامل شما از قبل فارسی باشد، ممکن است فارسی به‌طور موقت و خودکار انتخاب شود. برای برگشتن به رابط انگلیسی، کافی است در بخش Language دوباره **English** را انتخاب کنید.

## چیدمان راست‌به‌چپ (RTL)

وقتی زبان فعال `fa` باشد:

- پلاگین `dir="rtl"` را روی `<html>` می‌گذارد و چیدمان اصلی آینه می‌شود.
- با تغییر زبان به زبان دیگر، جهت قبلی صفحه برمی‌گردد.
- بلوک‌های کد و فیلدهای URL، ایمیل، گذرواژه و شماره تلفن همچنان چپ‌به‌راست می‌مانند تا محتوای لاتین خوانا بماند.
- ترتیب کلیدهای میانبر چندبخشی مانند `Ctrl+P` در RTL حفظ می‌شود و متن کارت‌های صفحهٔ «شروع» پنل راست راست‌چین می‌شود.
- آیکون‌های جهت‌دار (فلش‌ها، Chevronهای منو و آیکون پنل کناری) آینه می‌شوند و جای‌گیری منوهای بازشونده برای RTL اصلاح می‌شود.
- دستگیره‌های کشیدن برای تغییر اندازهٔ پنل‌ها در حالت راست‌به‌چپ موقتاً غیرفعال‌اند تا ناحیهٔ نامرئی آن‌ها در لبهٔ اشتباه قرار نگیرد.
- پنل راست (ترمینال‌ها و فایل‌ها) در RTL به لبهٔ چپ لنگر می‌اندازد و انیمیشن باز و بسته شدن آن آینه شده است. حاشیه و گوشهٔ گرد پنجره هم با چیدمان آینه‌ای هم‌تراز شده‌اند.
- در پنل نشست، فاصلهٔ نوار پیمایش و دستگیرهٔ کشیدن با جهت راست‌به‌چپ هم‌تراز شده‌اند. کارت «از سرگیری نشست‌ها پس از راه‌اندازی مجدد» و دکمهٔ بازگرداندن کنترل ترمینال به سمت چپ منتقل می‌شوند و دکمه‌ها، فهرست خطاها و پابرگ صفحه‌های اتصال‌دهنده‌ها نیز در RTL تراز شده‌اند.
- منوی بومی بالای پنجره (Edit/Application)، منوی tray و دیالوگ‌های Desktop در خودِ DSH Desktop ساخته می‌شوند. دیکشنری‌های Desktop فعلاً فقط زبان‌های `en, zh, ja, es, fr, de, ru, pt` را دارند و برای `fa` دیکشنری ندارند؛ بنابراین این بخش‌ها در Desktop انگلیسی می‌مانند. پلاگین‌های DSH نمی‌توانند به آن دیکشنری زبان اضافه کنند؛ فارسی‌شدن آن‌ها نیاز به پشتیبانی خود DSH Desktop دارد.
- ممکن است بعضی صفحه‌ها یا کنترل‌های فرعی هنوز به اصلاح RTL نیاز داشته باشند. در صورت مشاهدهٔ موردی، لطفاً اسکرین‌شات و نسخهٔ DSH را در Issues گزارش کنید.

## آنچه ترجمه می‌شود و آنچه ترجمه نمی‌شود

**ترجمه می‌شود:** متن‌های رابط کاربری کلاینت، منوها، دکمه‌ها، اعلان‌ها، تنظیمات، کارت‌های ابزار و گفتگو، راهنماها و پیام‌های خطای کلاینت.

**به زبان اصلی می‌ماند:**

- پاسخ مدل، متن‌های استدلال و خروجی ابزارها.
- پیام‌های Host، CLI و سرور.
- متن‌های تأیید ارائه‌شده توسط Host (مثلاً بازبین خودکار و کنترل رایانه).
- عنوان و توضیح پلاگین‌های داخلی DSH (فایل زبان `fa` ندارند).
- نام‌های محصول/ابزار و شناسه‌های فنی (مثل VS Code، GitHub، JSON، `read_image` و…).
- نام انگلیسی فرمان‌های اسلش عمداً انگلیسی می‌ماند؛ مثلاً `/goal` و `/plan`.

## عیب‌یابی

**گزینهٔ «فارسی» در لیست زبان‌ها نیست:**

1. مطمئن شوید **Persian language pack** در **Settings → Plugins** نصب و فعال است.
2. صفحه را نوسازی کنید؛ اگر باز هم نبود، DSH را یک‌بار ببندید و دوباره باز کنید.
3. اگر پیام «locale "fa" is already registered» دیدید، پلاگین دیگری زبان `fa` را ثبت کرده است؛ آن پلاگین را غیرفعال کنید.

**زبان را انتخاب کردم، اما بخشی هنوز انگلیسی است:**

- ابتدا بررسی کنید زبان فعلی فارسی باشد.
- بعضی متن‌ها خارج از دیکشنری‌های کلاینت هستند و طبق محدودیت‌های بالا انگلیسی می‌مانند.
- اگر DSH را به نسخهٔ جدیدتری به‌روزرسانی کرده‌اید، ممکن است کلید یا فضای‌نام جدیدی اضافه شده باشد که هنوز ترجمه ندارد.

**چیدمان هنوز درست نیست:**

- صفحه را نوسازی کنید و اگر لازم شد DSH را دوباره راه‌اندازی کنید.
- اگر مشکل ادامه داشت، اسکرین‌شات صفحه و نسخهٔ DSH را در [Issues](https://github.com/sam-dev1729/dsh-persian-locale/issues) گزارش کنید.

**نصب از GitHub انجام نمی‌شود:**

- اتصال به GitHub و تنظیمات پروکسی را بررسی کنید.
- مخزن را با `git clone` بگیرید و از روش دوم (نصب از پوشهٔ محلی) استفاده کنید.

## غیرفعال‌سازی، حذف و به‌روزرسانی

- **غیرفعال کردن:** در **Settings → Plugins** پلاگین **Persian language pack** را خاموش کنید. زبان و دیکشنری‌های فارسی حذف می‌شوند و انتخاب ذخیره‌شدهٔ `fa` تا فعال‌سازی دوباره بی‌اثر می‌ماند.
- **حذف:** در همان صفحه گزینهٔ **Uninstall** را بزنید.
- **به‌روزرسانی:** نسخهٔ فعلی را حذف و نسخهٔ جدید را از همین مخزن نصب کنید. اگر Plugin Manager به‌روزرسانی را پیشنهاد داد، از همان استفاده کنید.

## سازگاری و محدودیت‌ها

- این بسته برای فهرست ۹۱ فضای‌نام نسخهٔ `0.3.0-rc.4` ساخته شده و تمام ۱۶ فضای‌نام تازهٔ نسخهٔ 0.3 (از جمله پنل نشست، تایم‌لاین، اتصال‌دهنده‌ها، دستگاه‌های راه دور، خواندن با صدای بلند، پخش برنامه، بازرس اسلات و از سرگیری خودکار نشست‌ها) را پوشش می‌دهد.
- در نسخه‌های بعدی DSH، فضای‌نام یا کلید جدید تا به‌روزرسانی پلاگین به انگلیسی نمایش داده می‌شود.
- اگر پلاگین دیگری از قبل زبان `fa` را ثبت کرده باشد، این پلاگین بدون خطا از فعال‌سازی صرف‌نظر می‌کند. اگر پلاگین دیگری دیکشنری `fa` یک فضای‌نام را در اختیار داشته باشد، همان فضای‌نام نادیده گرفته می‌شود.
- ترجمه‌ها با هدف فارسی محاوره‌ای/رسمیِ رابط کاربری نوشته شده‌اند و ممکن است بعضی عبارت‌ها با سلیقهٔ شما متفاوت باشد.

## تغییرات

### 1.2.1

- اصلاح ترتیب نمایش کلیدهای میانبر در RTL؛ ترکیب‌هایی مثل `Ctrl+P`، `Ctrl+T` و `Ctrl+\`` دیگر برعکس نمایش داده نمی‌شوند.
- راست‌چین شدن متن کارت‌های صفحهٔ «شروع» پنل راست (فایل‌های فضای کاری، ترمینال جدید، مرورگر و ابزارهای بیشتر) در چیدمان راست‌به‌چپ.

### 1.2.0

- به‌روزرسانی پوشش دیکشنری برای DSH `0.3.0-rc.4`: ۹۱ فضای‌نام و ۵٬۲۱۷ کلید فارسی، شامل ۱۶ فضای‌نام تازه و عبارت‌های جدید نسخهٔ 0.3 (اتصال‌دهنده‌ها، دستگاه‌های راه دور، تایم‌لاین، پنل نشست، خواندن با صدای بلند، پخش برنامه، بازرس اسلات، از سرگیری خودکار نشست‌ها و…).
- هم‌تراز کردن استخراج دیکشنری‌ها با ساختار فعلی localeها، از جمله دیکشنری‌های تودرتوی `deviceLocales`، افزودن فضای‌نام `directory-browser` تازه و حذف فضای‌نام‌های منسوخ `settings.plugins` و `settings.pluginInventory`.
- اصلاح‌های RTL برای نماهای تازه: لنگر پنل راست روی لبهٔ چپ و آینه‌کردن انیمیشن باز و بسته‌شدن آن، آینه‌کردن حاشیه و گوشهٔ پنجره، تکمیل جای‌گیری و نوار پیمایش پنل نشست، انتقال کارت ازسرگیری نشست به سمت چپ، و تراز کردن دکمه‌ها و فهرست خطاهای صفحه‌های اتصال‌دهنده‌ها.
- خواندن خودکار نسخهٔ DSH نصب‌شده در گزارش ساخت و به‌روزرسانی تست‌های شبیه‌سازی برای فضای‌نام‌های فعلی.

### 1.1.3

- بازتاب «پنل جلسه» (Session panel) نسخهٔ 0.3 به سمت چپ در چیدمان راست‌به‌چپ، همراه با دستگیره‌های کشیدن و انیمیشن ورود/خروج.

### 1.1.2

- اصلاح جای‌گیری منوهای کشویی (از جمله منوی «افزودن پلاگین») در حالت راست‌به‌چپ.

### 1.1.1

- آینه‌کردن آیکون‌های جهت‌دار (فلش‌ها، فلش‌های منو، آیکون پنل کناری و ارسال).
- اصلاح جای‌گیری منوهای بازشونده (context menu) در چیدمان راست‌به‌چپ.

### 1.1.0

- افزودن چیدمان راست‌به‌چپ (RTL) هنگام فعال‌بودن فارسی.
- غیرفعال‌سازی موقت دستگیره‌های تغییر اندازه در RTL.
- اصلاح تراز و راست‌چین‌سازی ردیف‌ها، منوها و ردیف‌های اصلی گفتگو.
- افزودن مستندات کامل نصب، استفاده و عیب‌یابی.

### 1.0.0

- انتشار اولیهٔ بستهٔ زبان فارسی با ترجمهٔ ۷۷ فضای‌نام.

## ساختار مخزن

```text
dsh-persian-locale/
├── client.js          # کد کلاینت: دیکشنری‌های فارسی + منطق RTL
├── cordis.patch.yml   # پچ نصب پلاگین در DSH
├── icon.svg           # آیکون پلاگین
├── index.js           # نیمهٔ Host (خالی؛ منطق در کلاینت است)
├── locale/
│   ├── en.json        # عنوان و توضیح انگلیسی پلاگین
│   └── fa.json        # عنوان و توضیح فارسی پلاگین
├── package.json       # مانیفست بسته و اعلان dsh.client / dsh.bundle
└── README.md
```

## مشارکت و گزارش مشکل

برای گزارش ترجمهٔ نادرست، مشکل RTL یا هر باگ دیگر، یک [Issue](https://github.com/sam-dev1729/dsh-persian-locale/issues) باز کنید و در صورت امکان این موارد را ضمیمه کنید:

- نسخهٔ DSH (مثلاً `0.3.0-rc.4`)
- سیستم‌عامل
- اسکرین‌شات از بخش مشکل‌دار
- متن انگلیسی اصلی (اگر ترجمه اشتباه است)

## مجوز

این پروژه با مجوز [MIT](LICENSE) منتشر شده است.

---

## English

**Version:** 1.2.1 · **Tested against:** DeepSeek Harness `0.3.0-rc.4` · **Repository:** [sam-dev1729/dsh-persian-locale](https://github.com/sam-dev1729/dsh-persian-locale)

A language-pack plugin for [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) that adds Persian (`fa`) UI translations and switches the interface to a right-to-left (RTL) layout while Persian is active.

### Features

- Persian client-UI dictionaries for 91 locale namespaces (5,217 translated keys out of 5,450 English keys). All 16 namespaces new in 0.3 are covered; the remaining English strings are product names, technical identifiers, or numeric/format patterns left intentionally untranslated.
- Adds **فارسی** to **Settings → General → Language**.
- Right-to-left page direction while Persian is active; the main layout mirrors.
- Missing translations fall back to English, so partial coverage does not break the interface.
- No network requests, no telemetry, and no changes to account or conversation data.

### Installation

#### From GitHub (recommended)

1. Open **Settings → Plugins**.
2. Click **Add plugin**.
3. Enter the repository URL:

   ```text
   https://github.com/sam-dev1729/dsh-persian-locale
   ```

4. Click **Install** and follow any confirmation/restart prompts.
5. If the plugin is not enabled automatically, enable **Persian language pack**.
6. Restart DSH if prompted.

#### From a local checkout

```powershell
git clone https://github.com/sam-dev1729/dsh-persian-locale.git
```

Then open **Settings → Plugins → Add plugin** and enter the local directory path. The folder must contain `package.json` and `cordis.patch.yml` at its root.

**Requires:** DSH Desktop or the DSH web app with Plugin Manager. Tested against `0.3.0-rc.4`; this is a client language pack and does not translate the CLI/headless interface.

### Usage

1. Open **Settings → General**.
2. Under **Language**, select **فارسی**.
3. Refresh the page if the language row does not update immediately.
4. The choice is stored as `locale.preference` and survives restarts.

If your browser or operating system already requests Persian, DSH may select it provisionally. Choose **English** in the same setting to switch back.

### Right-to-left behavior

While `fa` is active:

- The plugin sets `dir="rtl"` on `<html>`, mirroring the main layout.
- Switching to another language restores the previous direction.
- Code blocks and URL, email, password, and telephone inputs stay left-to-right.
- Multi-part shortcut combinations such as `Ctrl+P` keep their left-to-right key order in RTL, and the right sidebar's Start guide cards are right-aligned.
- Directional icons (arrows, menu chevrons, sidebar panel glyphs, send) are mirrored, and context-menu placement is adjusted for RTL.
- Drag-to-resize panel handles are temporarily disabled in RTL so their invisible hit areas do not land on the wrong edge.
- The right sidebar (terminals and files) anchors to the mirrored left edge in RTL, with its open/closed slide mirrored too. Frame borders and the rounded window corner follow the mirrored columns.
- Session panel scrollbar padding and drag grip, the session auto-resume card, the terminal hand-back action, connector-card actions, and connector validation lists are also mirrored or aligned for RTL.
- The native menu bar (Edit/Application), tray menu, and Desktop dialogs are produced by DSH Desktop itself. Its built-in dictionaries currently cover `en, zh, ja, es, fr, de, ru, pt`; there is no `fa` dictionary, so these surfaces stay in English. DSH plugins cannot add a language to that dictionary; making them Persian requires upstream DSH Desktop support.
- Some individual screens or secondary controls may still need RTL polish. Please report remaining cases with a screenshot and DSH version.

### What is and is not translated

**Translated:** client UI text, menus, buttons, notifications, settings, tool and conversation cards, guides, and client error messages.

**Left in the source language:** model output and reasoning, tool results, Host/CLI/server messages, Host-provided approval text (for example auto-review and computer-use prompts), built-in plugin display metadata, product/tool names, technical identifiers, and slash-command tokens such as `/goal` and `/plan`.

### Troubleshooting

- **No فارسی option:** confirm the plugin is installed and enabled, refresh the page, and restart DSH if necessary. If you see a message that locale `fa` is already registered, another language pack owns Persian; disable that plugin.
- **Some text is still English:** check that the active language is Persian. Text outside the client dictionaries remains in its source language, and new DSH keys may not be translated yet.
- **Layout still looks wrong:** refresh the page or restart DSH. Report persistent issues with a screenshot and DSH version.
- **GitHub installation fails:** check GitHub access/proxy settings, or clone the repo and install from the local directory.

### Disable, uninstall, and update

- **Disable** the plugin in **Settings → Plugins**. Its dictionaries and language entry are removed; a stored `fa` preference becomes dormant until you enable it again.
- **Uninstall** it from the same page.
- **Update** by uninstalling and reinstalling from this repository, or use the update offered by Plugin Manager when available.

### Compatibility and limitations

- Targets the 91 locale namespaces of DSH `0.3.0-rc.4`, including all 16 namespaces introduced in 0.3 (Session panel, Timeline, Connectors, Remote devices, Read aloud, Application cast, Slot inspector, Session auto-resume, and others).
- New namespaces or keys in later DSH releases stay in English until the pack is updated.
- If another plugin already registers the `fa` language, this plugin skips activation without throwing. If another plugin owns a namespace's `fa` dictionary, that namespace is skipped.

### Changelog

- **1.2.1** — Fixed RTL key order for multi-part shortcuts (`Ctrl+P`, `Ctrl+T`, `Ctrl+\``) and right-aligned the right sidebar Start guide card text.
- **1.2.0** — Updated dictionary coverage for DSH `0.3.0-rc.4`: 91 namespaces and 5,217 Persian keys, including all 16 new 0.3 namespaces and new 0.3 copy. Refreshed the extraction map (nested device dictionaries and the updated directory-browser module; removed obsolete plugin-settings namespaces). Mirrored the right-sidebar anchoring and slide animation, frame borders and window corner, Session panel scrollbar padding, auto-resume card placement, and connector actions/validation lists in RTL. Build reports now read the installed DSH version automatically.
- **1.1.3** — Mirrored the DSH 0.3 Session panel to the left in RTL, including its drag grips and enter/exit animation.
- **1.1.2** — Fixed dropdown-menu positioning in RTL, including the Add plugin menu.
- **1.1.1** — Mirrored directional icons (arrows, menu chevrons, sidebar panel glyphs, send); corrected context-menu positioning in RTL.
- **1.1.0** — RTL layout for Persian; temporarily disabled resize handles in RTL; alignment fixes for main rows and menus; expanded documentation.
- **1.0.0** — Initial Persian language pack with 77 namespaces.

### Privacy and security

The plugin is client-only: it ships static dictionaries, sets a document direction attribute, and injects a scoped stylesheet. It performs no network requests and collects no telemetry.

### License

Released under the [MIT License](LICENSE).

---

**Issues:** [github.com/sam-dev1729/dsh-persian-locale/issues](https://github.com/sam-dev1729/dsh-persian-locale/issues)
