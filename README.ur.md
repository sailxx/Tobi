[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · **اردو** · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**ایک چھوٹا مددگار جو آپ کی سکرین کے اوپر رہتا ہے اور Windows، Linux اور macOS پر آپ کے AI کوڈنگ ایجنٹس پر نظر رکھتا ہے۔ اس کی Android ایپ آپ کے فون کو آپ کے اپنے نیٹ ورک سے لنک کرتی ہے۔**

دبائیں `Ctrl+Alt+N` اور Tobi یہ بتانے کے لیے آتا ہے کہ Claude Code کیا کر رہا ہے: سوچنا، پڑھنا، فائلوں میں ترمیم کرنا، کمانڈز چلانا۔ ایک کلک میں کسی ایجنٹ کی درخواست کی اجازت دیں یا انکار کریں، اس پر ایک فائل ڈالیں، کلاڈ کے ساتھ چیٹ کریں، اپنے Telegram، Gmail اور دیگر میل کو پڑھے بغیر جو آپ کر رہے ہیں اسے چھوڑ دیں۔

**کوئی ٹیلی میٹری، کوئی اکاؤنٹ نہیں۔** اوپن سورس، Apache 2.0 ۔

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="ورژن">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | آر پی ایم">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="ستارے">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : ایک ایجنٹ کی اجازت کی درخواست کے ساتھ اسکرین کے اوپری حصے میں جزیرہ">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Windows کے لیے ڈاؤن لوڈ کریں۔"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Linux کے لیے ڈاؤن لوڈ کریں۔"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="macOS کے لیے ڈاؤن لوڈ کریں۔"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="نیا کیا ہے۔"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="خصوصیات: ایجنٹس، اجازتیں، ٹرمینل اور VS کوڈ، GitHub، چیٹ، کردار">

<details>
<summary><b>خصوصیات کے بارے میں مزید</b></summary>

### 🤖 زندہ ایجنٹس

Claude Code , Codex , Cursor, Gemini CLI , Antigravity، Copilot CLI , OpenCode، Amp، Claude Desktop اور بہت کچھ۔ سیشن کا ہر مرحلہ ونڈو میں ظاہر ہوتا ہے: ایجنٹ کیا پڑھتا ہے، ترمیم کرتا ہے اور چلاتا ہے۔ ایک فائل میں ترمیم اس کے نام کے ساتھ دکھاتی ہے۔ `+N −M`, اور ایک کلک سے پورا فرق کھل جاتا ہے۔ فرق سے, **کوڈ** فائل کو اس کی اپنی ایک ونڈو میں کھولتا ہے: لائیو، لائن نمبرز، رنگوں اور ایجنٹ کی نئی لائنوں کے نشان کے ساتھ، اور اسے تبدیل کرنے کے لیے ایک ترمیم موڈ (Ctrl+S محفوظ کرتا ہے؛ اگر ایجنٹ نے اس دوران فائل لکھی ہے، تو کچھ بھی اوور رائٹ نہیں ہوتا ہے)۔ یہ صرف سیشن کے فولڈر کے اندر فائلوں کو کھولتا ہے، کبھی بھی راز نہیں جیسے `.env` یا کیز، اور انہیں صرف اس کمپیوٹر پر دکھاتا ہے۔ جب کام ہو جاتا ہے، Tobi ایک خوش کن چھلانگ لگاتا ہے۔

### ✅ اجازتیں اور سوالات

Claude Code اجازت کی درخواست کے ساتھ آتا ہے۔ **اجازت / انکار / ہمیشہ**. `AskUserQuestion` اشارے ونڈو میں اپنے انتخاب دکھاتے ہیں، ایک ساتھ 4 سوالات تک۔ جب تک آپ جواب نہیں دیتے کارڈ رہتا ہے۔ اسے جوڑیں اور اس کے ساتھ واپس آئیں `Ctrl+Alt+A`.

### 🧑💻 ٹرمینل اور VS کوڈ

`Ctrl+Alt+T` سیشن کی کھڑکی کو سامنے لاتا ہے۔ فرق میں ایک بٹن VS کوڈ میں ترمیم شدہ فائل کو کھولتا ہے۔

### 🔌 GitHub اور خدمات

PRs کھولیں، درخواستوں کا جائزہ لیں اور CI پر حیثیت GitHub, علاوہ Vercel، Stripe، n8n، تصور، دوبارہ بھیجیں، Cal.com, Spotify اور YouTube Music (ایک منی پلیئر: چلائیں اور توقف کریں، اگلا، پچھلا، تلاش اور حجم)، ہر ایک اپنی اپنی رنگ کی گولی میں تھوڑا سا Tobi. چابیاں سسٹم کی اسٹور میں رہتی ہیں۔: Windows کریڈینشل مینیجر، سیکرٹ سروس آن Linux (GNOME کیرنگ، کے والیٹ) یا کیچین آن macOS.

### 💬 چیٹ اور فائلیں۔

Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot یا مقامی ماڈل ( Ollama , LM اسٹوڈیو) کے ساتھ اپنی کلید کے ساتھ چیٹ کریں۔ ونڈو پر ایک فائل چھوڑیں: Tobi ایک باکس میں بدل جاتا ہے، اسے نگلتا ہے اور اس کے بارے میں سوالات کا جواب دیتا ہے۔

### ✈️ Telegram، میل اور WhatsApp (تجرباتی)

جزیرے میں آپ کی بغیر پڑھی ہوئی چیٹس: اس کے آخری پیغامات پڑھنے اور جواب دینے کے لیے ایک کھولیں (انٹر بھیجیں، شفٹ+انٹر ایک نئی لائن شروع کریں)؛ کسی پیغام کو ونڈو میں کھولنے کے لیے اس پر کلک کریں جس کا آپ سائز تبدیل کر سکتے ہیں، اس کے تمام متن کو منتخب کرنے کے قابل، اس کی تصویر ( Telegram ) اور متن یا تصویر کو کاپی کرنے کے لیے بٹنوں کے ساتھ۔ Telegram آپ کے اپنے اکاؤنٹ سے آپ کی اپنی API id (مفت، my.telegram.org سے) کے ذریعے سائن ان کرتا ہے، فون نمبر اور Telegram جو کوڈ بھیجتا ہے؛ Gmail آپ کے اپنے Google OAuth کلائنٹ کے ساتھ سائن ان کرتا ہے (براؤزر گوگل کا صفحہ کھولتا ہے)، آپ کے بغیر پڑھے ہوئے میل کی فہرست بناتا ہے، ایک پیغام کو سادہ متن کے طور پر کھولتا ہے اور آپ کو جواب دینے، نیا پیغام لکھنے، محفوظ شدہ دستاویزات یا ڈبے میں حذف کرنے دیتا ہے۔ کوئی دوسرا میل باکس (Yandex, Mail.ru, Yahoo, iCloud یا آپ کا اپنا سرور) IMAP پر ایپ پاس ورڈ کے ساتھ کام کرتا ہے۔ WhatsApp اس کمپیوٹر پر ایک گیٹ وے سے گزرتا ہے۔ سبھی بطور ڈیفالٹ بند ہیں، پیغامات کو صرف میموری میں رکھیں اور انہیں کہیں بھی نہ لکھیں۔: **ترتیبات → انضمام**.

### 🫥 بیکار ہونے پر چھپائیں۔

جبکہ Tobi کے پاس دکھانے کے لیے کچھ نہیں ہے، کچھ بھی اسکرین کے اوپری حصے میں نہیں رہتا ہے۔ `Ctrl+Alt+N` اور آپ کے ایجنٹوں کی درخواستیں اسے باہر لے آئیں۔ بند کر دیں۔ **سیٹنگز → غیر فعال ہونے پر چھپائیں۔** جب پوائنٹر اوپری کنارے کو چھوتا ہے تو اسے باہر جھانکنے کے لیے۔

### 🎭 کردار

Tobi پلکیں جھپکتے ہیں، آپ کے کرسر کی پیروی کرتے ہیں، خوش ہوتے ہیں، ڈوز آف کرتے ہیں، پوک کرنے پر بڑبڑاتے ہیں اور اگر آپ چلتے رہتے ہیں تو چکر آتے ہیں۔ اسے ڈیسک ٹاپ پر گھسیٹیں، یا الماری کے لیے اس پر دائیں کلک کریں۔ وہ اپنے طور پر موسموں کے لیے بھی تیار کرتا ہے۔ تمام 29 آوازیں کوڈ میں ترکیب کی جاتی ہیں۔

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="کی بورڈ شارٹ کٹس: Tobi کھولیں، چیٹ، درخواست، ٹرمینل، گولیاں، آواز">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Tobi کا بیان ہے: بیکار، سوچنا، کام کرنا، آپ کی ضرورت ہے، ہو گیا، سو گیا۔">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="نمبروں سے: 9 MB، کوئی ٹیلی میٹری نہیں، 10+ ایجنٹس، 12 زبانیں، 29 آوازیں">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="روڈ میپ: تازہ ترین ریلیز، آگے کیا آتا ہے اور معلوم خلا">

<details>
<summary><b>انسٹال کریں۔</b></summary>

**Windows 10 یا 11۔** ڈاؤن لوڈ کریں۔ [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) یا [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). انسٹالر ابھی تک دستخط شدہ نہیں ہے، لہذا SmartScreen آپ کو خبردار کرتا ہے۔: **مزید معلومات → بہرحال چلائیں۔**.

**Linux (x86_64)۔** ڈاؤن لوڈ کریں۔ [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` اسے اور چلائیں، یا انسٹال کریں۔ `.deb` / `.rpm` سے [رہائی](https://github.com/sailxx/Tobi/releases/latest). یہ جزیرہ KDE، COSMIC اور wlroots کمپوزیٹرز پر، اور GNOME پر XWayland یا X11 کے ذریعے ایک پرت شیل کی سطح کے طور پر اوپر کے کنارے پر بیٹھا ہے (دیکھیں [پلیٹ فارمز](#platforms)).

**macOS 11 یا بعد کا۔** ڈاؤن لوڈ کریں۔ [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (ایپل سلکان) یا [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) اور Tobi کو ایپلی کیشنز میں گھسیٹیں۔ ایپ ایڈہاک پر دستخط شدہ ہے اور **نوٹرائزڈ نہیں** (جس کو ایک ادا شدہ ایپل ڈویلپر اکاؤنٹ کی ضرورت ہے)، لہذا macOS پہلی لانچ سے انکار کرتا ہے: ایپ پر دائیں کلک کریں اور منتخب کریں **کھولیں۔**, یا چلائیں `xattr -dr com.apple.quarantine /Applications/Tobi.app` ایک بار

پھر Tobi کھولیں۔ (`Ctrl+Alt+N`) → **ترتیبات → ایجنٹ** اور Claude Code کو جوڑیں۔ Tobi بیک اپ `~/.claude/settings.json` اور ان کو لکھنے سے پہلے تبدیلیاں دکھاتا ہے۔ انٹرفیس بطور ڈیفالٹ روسی میں ہے۔ اس میں سوئچ کریں **ترتیبات → زبان**.

</details>

<a id="platforms"></a>

<details>
<summary><b>پلیٹ فارمز اور معلوم حدود</b></summary>

CI ہر تبدیلی کے لیے Windows، Ubuntu اور macOS پر Tobi بناتا اور ٹیسٹ کرتا ہے، اور ریلیز تینوں کو لے جاتی ہے۔ **Windows پلیٹ فارم ہے Tobi تیار اور استعمال کیا جاتا ہے۔** Linux کو اس کے صارفین نے اصلی ڈیسک ٹاپس پر چلایا ہے۔ **macOS تعمیر کو اس کے مصنف نے کبھی میک پر نہیں چلایا**: یہ مرتب کرتا ہے اور اس کے ٹیسٹ CI میں پاس ہوتے ہیں، مزید کچھ نہیں کہا جاتا۔ براہ کرم کسی بھی چیز کے لئے ایک مسئلہ کھولیں جو غلط نظر آتا ہے۔

| | Windows | Linux | macOS |
|---|---|---|---|
| جزیرہ، کلک کے ذریعے، آنکھیں | کرسر پول | لیئر شیل ( KDE , COSMIC , wlroots) , XWayland GNOME پر , X11 | کرسر پول (نوچ ڈسپلے پر غیر تجربہ شدہ) |
| ایجنٹ ہکس | نامی پائپ | یونکس ساکٹ اندر `$XDG_RUNTIME_DIR` | یونکس ساکٹ اندر `~/Library/Application Support/Tobi` |
| راز | کریڈینشل مینیجر | سیکرٹ سروس | کیچین |
| ٹرے | اطلاع کا علاقہ | ٹرے آئیکن (AppIndicator) | مینو بار |
| ٹرمینل / ونڈو جمپ (`Ctrl+Alt+T`) | ہاں | KWin، X11، کٹی | نہیں: فولڈر کو VS کوڈ میں کھولتا ہے۔ |
| فلو ڈکٹیشن (ایک کلید پکڑو) | ہاں | X11 اور Wayland پورٹل | نہیں: صرف گولی کے بٹن |
| نوٹ کرنے والا | مائیک اور سسٹم کی آواز | مائیک اور سسٹم کی آواز | صرف مائیک (کوئی سسٹم ساؤنڈ کیپچر نہیں) |
| Spotify گولی | ہاں | MPRIS | نہیں |
| YouTube Music گولی | ہاں (ایپ یا براؤزر ٹیب) | نہیں | نہیں |
| فون لنک، Telegram، میل، WhatsApp، چیٹ | ہاں | ہاں | ہاں (مرتب کردہ؛ میک پر نہیں چلایا گیا) |
| درون ایپ اپ ڈیٹس | کارڈ سے انسٹال کریں۔ | رہائی کا صفحہ کھولتا ہے۔ | رہائی کا صفحہ کھولتا ہے۔ |
| دستخط کرنا | غیر دستخط شدہ | کوئی نہیں | ایڈہاک، نوٹریائزڈ نہیں۔ |

</details>

<details>
<summary><b>ترقی</b></summary>

Tauri 2: زنگ لگانا `src-tauri/`, اسکرپٹ میں ٹائپ کریں۔ `src/`, ایجنٹوں کے ہک ریلے میں `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

نوڈ 24 اور زنگ کی ضرورت ہے۔ Windows : MSVC اور C++ کے ساتھ بصری اسٹوڈیو بلڈ ٹولز۔ Linux : GTK/WebKit پیکیجز درج ہیں۔ `.github/workflows/ci.yml`. macOS : ایکس کوڈ کمانڈ لائن ٹولز۔ اے `vX.Y.Z` ٹیگ ریلیز؛ CI تینوں سسٹمز پر انسٹالرز بناتا ہے۔

آئیکن لوگو ان ہے۔ `assets/logo.png` (میں کاٹنا `src-tauri/icons/`). آوازیں اور README تصاویر بنتی ہیں۔ ہاتھ سے ان میں ترمیم نہ کریں:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi کے کوڈ پر مبنی ہے۔ [Windows کے لیے کوکو](https://github.com/louis-cfm/coucou) (MIT، © Louis Raillé، اندر رکھا [NOTICE.md](NOTICE.md)). کردار، شبیہہ اور آوازیں اس کی اپنی ہیں۔ README تصاویر میں Golos Text اور JetBrains Mono SIL اوپن فونٹ لائسنس 1.1 کے تحت ہیں۔

</details>
