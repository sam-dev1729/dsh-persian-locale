# Persian language pack / بستهٔ زبان فارسی

## فارسی

این پلاگین بستهٔ زبان فارسی (`fa`) را برای رابط وب و دسکتاپ DSH اضافه می‌کند، گزینهٔ «فارسی» را به فهرست زبان‌ها می‌افزاید و هنگام فعال‌بودن فارسی، جهت صفحه را راست‌به‌چپ می‌کند.

### استفاده

1. پلاگین **Persian language pack** را در «تنظیمات ← پلاگین‌ها» فعال کنید.
2. به «تنظیمات ← عمومی» بروید، بخش «زبان» را پیدا کنید و «فارسی» را انتخاب کنید. اگر گزینهٔ زبان فوراً به‌روز نشد، صفحه را نوسازی کنید.
3. انتخاب به‌صورت `locale.preference` ذخیره می‌شود و بلافاصله اعمال می‌شود.

اگر زبان مرورگر یا سیستم‌عامل شما از قبل فارسی باشد، ممکن است فارسی به‌طور موقت و خودکار انتخاب شود. با غیرفعال کردن پلاگین، زبان و دیکشنری‌ها حذف می‌شوند، اما مقدار ذخیره‌شدهٔ `fa` باقی می‌ماند و با فعال‌سازی دوباره بازمی‌گردد.

### چه چیزهایی ترجمه می‌شود؟

پلاگین برای ۷۷ فضای‌نام (namespace) سرویس locale کلاینت که در DSH نسخهٔ 0.2.2-rc.5 ثبت می‌شوند، دیکشنری فارسی آماده دارد. کلیدهای ترجمه‌نشده به انگلیسی برمی‌گردند؛ بنابراین پوشش ناقص رابط را از کار نمی‌اندازد. نام انگلیسی فرمان‌های اسلش عمداً انگلیسی می‌ماند.

### راست‌به‌چپ

وقتی زبان فعال `fa` باشد، پلاگین `dir="rtl"` را روی `<html>` می‌گذارد و با تغییر زبان، جهت قبلی را برمی‌گرداند. چیدمان اصلی (سایدبار، ستون گفتگو، کادر پیام و پنجره‌ها) با همین ویژگی آینه می‌شود. بلوک‌های کد و فیلدهای URL/ایمیل/گذرواژه همچنان چپ‌به‌راست می‌مانند تا متن‌های لاتین درست دیده شوند.

### محدودیت‌ها

- پلاگین جهت صفحه را عوض می‌کند، اما ممکن است بعضی صفحه‌ها یا کنترل‌های فرعی هنوز جزئیات چپ‌به‌راست داشته باشند.
- دستگیره‌های تغییر اندازهٔ کشیدن (resize handles) در حالت راست‌به‌چپ موقتاً غیرفعال‌اند تا ناحیهٔ نامرئی آن‌ها در جای اشتباه قرار نگیرد. تغییر اندازه با آن‌ها از این پس در دسترس نیست.
- نوار عنوان و منوی پنجره که توسط سیستم‌عامل یا Electron اداره می‌شود مستقل از این پلاگین است.
- متن‌هایی که از دیکشنری‌های فضای‌نام کلاینت عبور نمی‌کنند به زبان مبدأ می‌مانند: پاسخ مدل، خروجی ابزارها، پیام‌های Host/CLI و سرور، متن‌های تأیید ارائه‌شده توسط Host (مانند بازبینی خودکار و کنترل رایانه)، و عنوان و توضیح پلاگین‌های داخلی (چون فایل زبان `fa` ندارند).
- اگر نسخهٔ بعدی DSH فضای‌نام یا کلید جدیدی اضافه کند، آن رشته‌ها تا به‌روزرسانی بسته به انگلیسی نمایش داده می‌شوند.
- این بسته فقط شناسهٔ زبان `fa` را ثبت می‌کند. اگر پلاگین دیگری از قبل زبان `fa` را ثبت کرده باشد، این پلاگین بدون خطا از فعال‌سازی صرف‌نظر می‌کند؛ اگر پلاگین دیگری دیکشنری `fa` یک فضای‌نام را در اختیار داشته باشد، همان فضای‌نام نادیده گرفته می‌شود.
- تاریخ‌ها در بخش زمان‌بندی با نام ماه‌ها و رقم‌های فارسی و تقویم میلادی نمایش داده می‌شوند.

## English

Adds a Persian (`fa`) language pack for the DSH web and desktop interface, adds `فارسی` to the language selector, and switches the page direction to right-to-left while Persian is active.

### Use

1. Enable **Persian language pack** in **Settings → Plugins**.
2. Open **Settings → General**, find **Language**, and select **فارسی**. If the language row does not update immediately, refresh the page.
3. The choice is saved as `locale.preference` and takes effect immediately.

If the browser or operating system already requests Persian, the language may be selected provisionally without an explicit choice. Disabling the plugin removes the language and its dictionaries; the stored `fa` preference remains dormant and is restored when the plugin is enabled again.

### What is translated

The pack carries prepared Persian dictionaries for the 77 client locale namespaces registered by DSH 0.2.2-rc.5. Untranslated keys fall back to English, so partial coverage never breaks the interface. Command token spellings (the slash-command names) are intentionally left in English. Schedule dates use Persian month/day names and digits with the Gregorian calendar.

### Right-to-left layout

While the active locale is `fa`, the plugin sets `dir="rtl"` on `<html>` and restores the previous direction when the locale changes. The main layout (sidebar, conversation column, composer, and panels) mirrors through that attribute. Code blocks and URL/email/password inputs stay left-to-right so Latin content remains readable.

### Limitations

- The direction switch covers the main layout, but some individual screens or secondary controls may still need RTL polish.
- Drag-to-resize handles are temporarily disabled in RTL mode so their invisible hit areas do not land at the wrong physical edge. Resizing through those handles is unavailable while Persian is active.
- The window title bar and application menu are controlled by the operating system or Electron and are outside this plugin.
- Text that does not pass through the Client locale namespace dictionaries stays as its source text: model output, tool results, Host/CLI and server messages, Host-provided approval text (for example auto-review and computer-use approval prompts), and the plugin title/description metadata of built-in packages (they do not ship a `fa` locale file).
- A future DSH release that adds new namespaces or keys will show English for those new strings until the pack is updated.
- The pack registers only the locale id `fa`. If another plugin already registers the `fa` language, this plugin skips activation without throwing; if another plugin already owns a namespace's `fa` dictionary, that namespace is skipped.

### Technical notes

- `client.js` embeds prebuilt Persian dictionaries and uses only the public `ctx.locale.addLanguage(...)` and `ctx.locale.register(namespace, 'fa', dictionary)` APIs. It does not read private locale registry internals.
- The RTL behavior adds a `dir="rtl"` attribute, a locale subscription, and one scoped `<style>` element; all are removed when the plugin is disabled or the active locale leaves Persian.
- The namespace list targets DSH 0.2.2-rc.5. No React code, DOM structure changes, or network access are involved.
