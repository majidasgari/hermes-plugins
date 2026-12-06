# hermes-plugins

پلاگین‌های شخصیِ هرمس (Hermes Agent) — دسکتاپ و ایجنت. همه برای استفادهٔ خودم نوشته شده‌اند و
محل نصبشان دو پوشهٔ زیر است:

```
~/.hermes/desktop-plugins/<id>/plugin.js      ← پلاگین‌های رابط دسکتاپ
~/.hermes/plugins/<id>/                       ← پلاگین‌های سمت ایجنت (پایتون + منیفست)
```

## نصب

**پلاگین دسکتاپ** (فقط یک فایل، بدون بیلد):

```bash
cp -r desktop-plugins/<id> ~/.hermes/desktop-plugins/
# سپس در اپ: ⌘K → «Reload desktop plugins»  (یا برنامه را ببند و باز کن)
```

نام پوشه همان `id` پلاگین است و باید با آن یکی باشد. غیرفعال‌کردن هم از
Settings ▸ Plugins انجام می‌شود.

**پلاگین ایجنت**:

```bash
cp -r plugins/<id> ~/.hermes/plugins/
hermes config set plugins.enabled.<id> true   # یا از Settings ▸ Plugins فعال کن
# نیمهٔ پایتونی بعد از بستن و باز کردن اپ بالا می‌آید
```

> چند پلاگین دو نیمه دارند: `plugins/<id>/` (سمت ایجنت) + `desktop-plugins/<id>/plugin.js`
> (سمت رابط). برای نصب کامل، هر دو را کپی کن.
> در این مخزن فایل نشانگر `.hermes-package.json` نیامده تا کپیِ تازه *فعال* نصب شود.

## پلاگین‌ها

| پلاگین | سمت | کار |
|---|---|---|
| **sidebar-overlay** | دسکتاپ | سایدبار سشن‌ها را روی چت شناور می‌کند؛ روی پنجرهٔ بزرگ خودکار پین (ستون ثابت) و روی پنجرهٔ باریک شناور می‌شود. چیپ نوار وضعیت: خودکار / پین / شناور. کلیک روی چت پنل را می‌بندد. |
| **window-rim** | دسکتاپ | قاب رنگی دور لبهٔ پنجره تا بین پنجره‌های باز شناخته شود؛ رنگ/ضخامت/گردی گوشه از چیپ نوار وضعیت. |
| **pretty-sidebar** | دسکتاپ | سایدبار مرتب: همهٔ ردیف‌های ناوبری و سوییچ بخش‌ها داخل یک منوی «⋯» انتهای ردیف جستجو (بدون هیچ نوار بالا/پایین)، ردیف‌های سشن به‌شکل کارت، و راست‌چین‌کردن عنوان‌های فارسی. |
| **vazirmatn-font** | دسکتاپ | فونت کل رابط با پنج خانواده (Vazirmatn / Google Sans / Inter / IBM Plex / سیستم): چیپ نوار وضعیت با هر کلیک فونت بعدی را می‌گذارد (برچسبش فونت فعلی است) و ⌘K هم یک ردیف برای هر فونت دارد. + راست‌چین‌کردن هر بلوکی که حرف فارسی دارد (سلول جدول، پاراگراف، فیلد فرم) و چپ‌چین‌ماندن کد. |
| **chat-wallpaper** | دسکتاپ | تصویر پس‌زمینه پشت چت‌ها با تنظیم شفافیت از نوار وضعیت. |
| **session-color-tint** | دسکتاپ | رنگ خودِ سشن را به دو جای دیگر همان چت هم می‌برد (نه فقط نقطهٔ سایدبار). |
| **session-changes** | دسکتاپ | «این سشن چه چیزی را عوض کرد؟» بدون git — فایل‌های تغییریافته/ساخته‌شده در طول سشن، حتی وقتی پوشه ریپو نیست. |
| **auto-topic** | دسکتاپ + ایجنت | عنوان‌گذاری خودکار سشن با مدل؛ دکمهٔ «✨ Auto-topic» در دیالوگ تغییر نام + بازنویسی مولد عنوان. ایموجی اول عنوان پیش‌فرض **خاموش** و از سوییچ پاپ‌اور چیپ «رنگ تاپیک» روشن/خاموش می‌شود. |
| **opencode-launcher** | دسکتاپ + ایجنت | دکمهٔ «opencode»: سرویس OpenCode v2 را بالا می‌آورد و رابط وبش را در پنل پیش‌نمایش هرمس نشان می‌دهد (لینک جفت‌شدن یک‌بارمصرف). |
| **dsh-launcher** | دسکتاپ + ایجنت | همان الگو برای DeepSeek Harness (`dsh web`) روی پورت 3080، همراه RTL/فونت فارسی رابط dsh. |
| **file-opener** | ایجنت | مسیر بک‌اند برای «باز کردن فایل در ادیتور سیستم» (Kate، وگرنه پیش‌فرض OS) که پنل Changes صدا می‌زند — رندرر اجازهٔ اجرای پروسه ندارد. |

## نکته‌ها

- `hermes-memory-ui` اینجا نیست: پلاگین شخص ثالث از کاتالوگ است (مخزن خودش).
- لاگ‌ها و فایل‌های وضعیت (`serve.log`، `state.json`) و `__pycache__` آپلود نمی‌شوند.
- هر پلاگین یک فایل `plugin.js` مستقل است (ESM)؛ تنها importهای مجاز `@hermes/plugin-sdk` و `react` هستند.
- وابستگی بیرونی ندارد؛ همه با API خود اپ کار می‌کنند و با آپدیت‌های Hermes ممکن است سلکتورهای DOM جابه‌جا شوند (بدترین حالت: یک ویژگی بی‌صدا از کار می‌افتد و بقیه سالم می‌مانند).
- تنها استثنا `vazirmatn-font` است که فونت‌ها را با **نام خانوادگی fontconfig** صدا می‌زند، پس فونت‌ها باید روی همان ماشین نصب باشند (Vazirmatn و Inter و IBM Plex Sans معمولا هستند؛ Google Sans Flex نه). نصب Google Sans Flex در سطح کاربر، بدون sudo:
  `mkdir -p ~/.local/share/fonts/google-sans-flex && cp GoogleSansFlex.ttf ~/.local/share/fonts/google-sans-flex/ && fc-cache -f`
  (فایل OFL از مخزن google/fonts: `ofl/googlesansflex/GoogleSansFlex[ROND,opsz,slnt,wdth,wght].ttf`). بعد از نصب باید **اپ یک بار بسته و باز شود** — Chromium فهرست فونت‌ها را در شروع پروسه می‌خواند.
- **فارسیِ Google Sans** در مخزن گوگل‌فونت نیست (خانوادهٔ Google Sans اختصاصی است و بلاک عربی ندارد، ولی خود گوگل در محصولاتش سابست عربی سرو می‌کند). فایل در این مخزن **نیست** (مجوز پخش ندارد). اگر روی ماشینت Antigravity دارید، همان فایل کش خودش را بردار و به TTF تبدیل کن:
  ```bash
  # ۱) بLOBهای woff2 را از کش آنتی‌گراویتی جدا کن، بعد ببین کدامشان فارسی دارد:
  #    یک صفحه با @font-face + CSS.getPlatformFontsForNode، یا ساده‌تر: fc-query روی هر فایل
  #    (فایل درست: خانوادهٔ «Google Sans 18pt» و charset شامل 600-6ff)
  # ۲) woff2 → ttf (Chromium فونت سیستمی woff2 را نمی‌خواند؛ fontconfig فقط لیستش می‌کند)
  python3 -m venv /tmp/ft && /tmp/ft/bin/pip install fonttools brotli
  /tmp/ft/bin/python -c "from fontTools.ttLib import TTFont;f=TTFont('f07.woff2');f.flavor=None;f.save('GoogleSans-18pt-Arabic.ttf')"
  mkdir -p ~/.local/share/fonts/google-sans && cp GoogleSans-18pt-Arabic.ttf ~/.local/share/fonts/google-sans/ && fc-cache -f
  ```
  بدون این فایل، فارسیِ گزینهٔ Google Sans به Noto Sans Arabic UI می‌افتد (که اتفاقاً همان چیزی است که `fc-match :lang=fa` می‌دهد).

## نیمهٔ ایجنت چطور بار می‌شود

منیفست `plugin.yaml` کوچک است: `name` (باید همان نام پوشه باشد)، `version`، `description`، `author`، `kind: standalone`، و اگر لازم بود `provides_hooks` (مثل `pre_llm_call`، `pre_gateway_dispatch`) و `provides_commands`. منطق در `__init__.py` یا `plugin_api.py` است و **در زمان import** به ماژول‌های هرمس وصله می‌زند.

- پوشه‌های `dashboard/` و `desktop/` داخل یک پلاگین ایجنت، بستهٔ سمت رابط‌اند (هرمز آن‌ها را در بستهٔ دسکتاپ می‌نشاند) — نه لایهٔ ایجنت.
- **نیمهٔ پایتونی فقط با بستن و باز کردن دوبارهٔ برنامه بالا می‌آید**؛ «Reload desktop plugins» فقط نیمهٔ JS را تازه می‌کند.
- وصلهٔ زمانِ import یعنی **هر پروسه جداگانه**: بک‌اند دسکتاپ و گیت‌وی systemd هر کدام باید ری‌استارت شوند.
- فایل نشانگر `.hermes-package.json` (کنار `plugin.js`) پلاگین را به نصبِ **اختیاری** محدود می‌کند و چیپ/دکمه‌اش را پنهان می‌کند. در این مخزن این فایل نمی‌آید تا کپی تازه فعال نصب شود؛ اگر روی ماشین مقصد چنین فایلی ماند، پلاگین خاموش می‌ماند.
- فایل‌های وضعیت محلی (`state.json`، `serve.log`، `__pycache__`) هرگز کامیت نمی‌شوند.

## قاعدهٔ انتشار (برای پلاگین‌های تازه)

پلاگینی که برای خودم/دسکتاپ نوشته می‌شود، **همیشه** از همین مخزن پوش می‌شود:

```bash
rsync -a --delete --exclude __pycache__ --exclude state.json --exclude serve.log \
  ~/.hermes/plugins/<id>/ plugins/<id>/
cp ~/.hermes/desktop-plugins/<id>/plugin.js desktop-plugins/<id>/plugin.js
# یک ردیف در جدول بالا هم اضافه کن، بعد:
git add -A && git commit -m "plugin: <id> — <چکار می‌کند>" && git push
```

پیش از پوش، یک چک امنیتی (این مخزن عمومی است):

```bash
grep -rniE 'api[_-]?key|secret|token|passw' plugins/<id> desktop-plugins/<id> && echo "بررسی کن!"
```

پلاگین‌های **شخص ثالث** (نصب‌شده از کاتالوگ، مثل `ponytail` یا `hermes-memory-ui`) هرگز اینجا کپی نمی‌شوند؛ خانهٔ خودشان را دارند.
