[English](README.md) · **العربية** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**مساعد صغير يعيش في الجزء العلوي من شاشتك ويراقب وكلاء التشفير AI لديك، على Windows وLinux وmacOS. يقوم تطبيق Android الخاص به بربط هاتفك عبر شبكتك الخاصة.**

يضعط `Ctrl+Alt+N` ويأتي Tobi لإظهار ما يفعله Claude Code: التفكير والقراءة وتحرير الملفات وتشغيل الأوامر. السماح أو رفض طلب الوكيل بنقرة واحدة، وإسقاط ملف عليه، والدردشة مع كلود، وقراءة Telegram وGmail والبريد الآخر دون ترك ما تفعله.

**لا القياس عن بعد، لا حساب.** مفتوح المصدر Apache 2.0 .

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="إصدار">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | ديب | دورة في الدقيقة">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="النجوم">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi: الجزيرة الموجودة أعلى الشاشة مع طلب إذن الوكيل">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="تحميل Windows"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="تحميل Linux"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="تحميل macOS"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="ما هو الجديد"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="الميزات: الوكلاء، الأذونات، المحطة الطرفية ورمز VS، GitHub، الدردشة، الشخصية">

<details>
<summary><b>المزيد عن الميزات</b></summary>

### 🤖 وكلاء حية

Claude Code، Codex، Cursor، Gemini CLI، Antigravity، Copilot CLI، OpenCode، Amp، Claude Desktop والمزيد. تظهر كل خطوة من الجلسة في النافذة: ما يقرأه الوكيل ويحرره ويديره. يظهر تعديل الملف اسمه مع `+N −M`, وبنقرة واحدة يفتح الفرق كله. من الفرق, **شفرة** يفتح الملف في نافذة خاصة به: مباشرة، مع تحديد أرقام الأسطر والألوان والخطوط الجديدة للوكيل، ووضع تحرير لتغييره (يحفظ Ctrl+S؛ إذا كتب الوكيل الملف في هذه الأثناء، فلن تتم الكتابة فوق أي شيء). فهو يفتح فقط الملفات الموجودة داخل مجلد الجلسة، ولا يفتح أبدًا أسرارًا مثل `.env` أو المفاتيح، ويظهرها فقط على هذا الكمبيوتر. عند الانتهاء من المهمة، تقوم Tobi بقفزة صغيرة سعيدة.

### ✅ الأذونات والأسئلة

يأتي طلب إذن Claude Code مع **السماح / الرفض / دائما**. `AskUserQuestion` تعرض المطالبات اختياراتهم مباشرة في النافذة، بما يصل إلى 4 أسئلة في وقت واحد. تبقى البطاقة حتى تجيب؛ طيها والعودة مع `Ctrl+Alt+A`.

### 🧑‍ محطة 💻 ورمز VS

`Ctrl+Alt+T` يجلب نافذة الجلسة إلى الأمام. زر واحد في الفرق يفتح الملف المحرر في رمز VS.

### 🔌 GitHub والخدمات

افتح PRs وطلبات المراجعة وحالة CI على GitHub، بالإضافة إلى Vercel وStripe وn8n وNotion وResend وCal.com وSpotify وYouTube Music (مشغل صغير: تشغيل وإيقاف مؤقت، التالي، السابق، البحث وحجم الصوت)، كل منها في قرص ملون خاص به مع القليل من Tobi . المفاتيح موجودة في مخزن مفاتيح النظام: Windows Credential Manager، أو الخدمة السرية على Linux (GNOME Keyring، KWallet) أو Keychain على macOS.

### 💬 الدردشة والملفات

قم بالدردشة مع Claude أو OpenAI أو Gemini أو DeepSeek أو Qwen أو Moonshot أو نموذج محلي (Ollama، LM Studio) باستخدام مفتاحك الخاص. قم بإسقاط ملف على النافذة: يتحول Tobi إلى صندوق ويبتلعه ويجيب على الأسئلة المتعلقة به.

### ✈️ Telegram والبريد وWhatsApp (تجريبي)

محادثاتك غير المقروءة في الجزيرة: افتح إحداها لقراءة آخر رسائلها والرد (إدخال الإرسال، Shift+Enter يبدأ سطرًا جديدًا)؛ انقر فوق رسالة لفتحها في نافذة يمكنك تغيير حجمها، مع إمكانية تحديد كل نصها وصورتها ( Telegram )، وأزرار لنسخ النص أو الصورة. يقوم Telegram بتسجيل الدخول باستخدام حسابك الخاص من خلال معرف API الخاص بك (مجانًا، من my.telegram.org)، ورقم الهاتف والرمز الذي يرسله Telegram؛ يقوم Gmail بتسجيل الدخول باستخدام عميل Google OAuth الخاص بك (يفتح المتصفح صفحة Google)، ويدرج بريدك غير المقروء، ويفتح رسالة كنص عادي ويتيح لك الرد، أو كتابة رسالة جديدة، أو أرشفتها أو حذفها في سلة المهملات؛ يعمل أي صندوق بريد آخر (Yandex أو Mail.ru أو Yahoo أو iCloud أو الخادم الخاص بك) عبر IMAP باستخدام كلمة مرور التطبيق؛ يمر WhatsApp عبر بوابة على هذا الكمبيوتر. جميعها معطلة افتراضيًا، احتفظ بالرسائل في الذاكرة فقط ولا تكتبها أبدًا في أي مكان: **الإعدادات → التكامل**.

### 🫥 إخفاء عندما يكون خاملا

في حين أن Tobi ليس لديه أي شيء لإظهاره، فلا شيء يبقى في الجزء العلوي من الشاشة. `Ctrl+Alt+N` وطلبات وكلائك إخراجه. إيقاف **الإعدادات → إخفاء عند الخمول** لجعله يلقي نظرة خاطفة عندما يلمس المؤشر الحافة العلوية.

### 🎭 شخصية

يومض Tobi، ويتبع المؤشر، ويهتف، ويغفو، ويتذمر عند طعنه، ويصاب بالدوار إذا واصلت المضي قدمًا. اسحبه إلى سطح المكتب، أو انقر بزر الماوس الأيمن فوقه للوصول إلى خزانة الملابس؛ كما أنه يرتدي ملابس الفصول بمفرده. يتم تصنيع جميع الأصوات الـ 29 في الكود.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="اختصارات لوحة المفاتيح: فتح Tobi، والدردشة، والطلب، والمحطة، والحبوب، والصوت">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="حالات Tobi: الخمول، التفكير، العمل، يحتاج إليك، القيام به، النوم">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="بالأرقام: 9 MB، بدون قياس عن بعد، أكثر من 10 وكلاء، 12 لغة، 29 صوتًا">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="خريطة الطريق: أحدث الإصدارات، وما سيأتي بعد ذلك، والفجوات المعروفة">

<details>
<summary><b>ثَبَّتَ</b></summary>

**Windows 10 أو 11.** تحميل [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) أو [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). لم يتم توقيع برنامج التثبيت بعد، لذا يحذرك SmartScreen: **مزيد من المعلومات → تشغيل على أي حال**.

**Linux (x86_64).** تحميل [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` وتشغيله، أو تثبيت `.deb` / `.rpm` من [يطلق](https://github.com/sailxx/Tobi/releases/latest). تقع الجزيرة على الحافة العلوية كطبقة سطحية على KDE و COSMIC ومكونات wlroots، ومن خلال XWayland أو X11 على GNOME (انظر [المنصات](#platforms)).

**macOS 11 أو الأحدث.** تحميل [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (أبل السيليكون) أو [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) واسحب Tobi إلى التطبيقات. التطبيق موقّع و **غير موثق** (يحتاج إلى حساب Apple Developer مدفوع)، لذلك يرفض macOS الإطلاق الأول: انقر بزر الماوس الأيمن فوق التطبيق واختر **يفتح**, أو تشغيل `xattr -dr com.apple.quarantine /Applications/Tobi.app` مرة واحدة.

ثم افتح Tobi (`Ctrl+Alt+N`) → **الإعدادات → الوكلاء** وربط Claude Code. Tobi النسخ الاحتياطي `~/.claude/settings.json` ويعرض التغييرات قبل كتابتها. الواجهة باللغة الروسية بشكل افتراضي؛ التبديل فيه **الإعدادات → اللغة**.

</details>

<a id="platforms"></a>

<details>
<summary><b>المنصات والحدود المعروفة</b></summary>

يقوم CI ببناء Tobi واختباره على Windows وUbuntu وmacOS لكل تغيير، ويحمل الإصدار الثلاثة. **Windows هي المنصة التي تم تطوير Tobi واستخدامها عليها.** تم تشغيل Linux على أجهزة سطح مكتب حقيقية بواسطة مستخدميها. **لم يتم تشغيل الإصدار macOS على جهاز Mac من قبل مؤلفه**: يتم تجميعه واختباره في CI، ولا تتم المطالبة بأي شيء آخر. الرجاء فتح موضوع لأي شيء يبدو خاطئا.

| | Windows | Linux | macOS |
|---|---|---|---|
| الجزيرة، النقر، العيون | استطلاع المؤشر | طبقة الغلاف ( KDE , COSMIC , wlroots ), XWayland على GNOME , X11 | استطلاع المؤشر (لم يتم اختباره على شاشة ذات درجة) |
| خطافات الوكيل | الأنابيب المسماة | مقبس يونكس في `$XDG_RUNTIME_DIR` | مقبس يونكس في `~/Library/Application Support/Tobi` |
| أسرار | مدير الاعتماد | الخدمة السرية | سلسلة المفاتيح |
| صينية | منطقة الإعلام | رمز الدرج (مؤشر التطبيق) | شريط القائمة |
| قفزة المحطة / النافذة (`Ctrl+Alt+T`) | نعم | KWin، X11، كيتي | لا: يفتح المجلد في رمز VS |
| إملاء التدفق (اضغط مع الاستمرار على المفتاح) | نعم | بوابة X11 وWayland | لا: أزرار الحبة فقط |
| مدون ملاحظات | هيئة التصنيع العسكري وصوت النظام | هيئة التصنيع العسكري وصوت النظام | ميكروفون فقط (لا يوجد التقاط صوت النظام) |
| حبة Spotify | نعم | MPRIS | لا |
| حبة YouTube Music | نعم (التطبيق أو علامة تبويب المتصفح) | لا | لا |
| رابط الهاتف Telegram البريد WhatsApp الدردشة | نعم | نعم | نعم (مترجم، لا يعمل على جهاز Mac) |
| تحديثات داخل التطبيق | التثبيت من البطاقة | يفتح صفحة الإصدار | يفتح صفحة الإصدار |
| التوقيع | غير موقعة | لا أحد | مخصص، غير موثق |

</details>

<details>
<summary><b>تطوير</b></summary>

Tauri 2: الصدأ `src-tauri/`, تايب سكريبت في `src/`, تتابع الخطاف الخاص بالوكلاء `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

يحتاج إلى العقدة 24 والصدأ. Windows: أدوات بناء MSVC وVisual Studio مع C++. Linux : حزم GTK /WebKit المدرجة في `.github/workflows/ci.yml`. macOS: أدوات سطر أوامر Xcode. أ `vX.Y.Z` إصدارات العلامات؛ يقوم CI ببناء أدوات التثبيت على الأنظمة الثلاثة جميعها.

الرمز هو الشعار في `assets/logo.png` (قطع في `src-tauri/icons/`). يتم إنشاء الأصوات والصور README؛ لا تقم بتحريرها باليد:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

يعتمد Tobi على رمز [كوكو لـ Windows](https://github.com/louis-cfm/coucou) (MIT، © لويس رايلي، محفوظ في [NOTICE.md](NOTICE.md)). الشخصية والأيقونة والأصوات خاصة به. Golos Text وJetBrains Mono الموجودان في صور README موجودان ضمن ترخيص SIL Open Font License 1.1.

</details>
