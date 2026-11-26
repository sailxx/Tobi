[English](README.md) · **العربية** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# تتابع الارتباط Tobi

عامل Cloudflare صغير بدون مفتاح يتيح لك *Tobi لـ Android* ومزامنة سطح المكتب Tobi عبر الإنترنت، من
شبكات مختلفة، بدون VPN ولا Wi-Fi مشترك. **إنه منفصل عن لويس `relay/`** (الذي يحمل مفتاح APNs و
يقوم فقط بأنشطة iPhone المباشرة) ويتم نشره بواسطتك على حساب Cloudflare الخاص بك.

السلك محدد في `docs/RELAY_LINK.md`; المنطق في `android/RELAY_PLAN.md`; تم إجراء النشر خطوة بخطوة واختبار بيانات الهاتف على الهاتف المحمول `docs/RELAY_DEPLOY.md`.

## ماذا يفعل، وماذا لا يستطيع أن يفعل

- كل من الكمبيوتر والهاتف مفتوحان **الصادرة** WebSockets لذلك. يقوم بإعادة توجيه كل إطار ثنائي إلى النظير الآخر من الملف
  الغرفة، كما هي. يتم تشفير كل شيء بالداخل من خلال التطبيقين; **لا يرى التتابع أبدًا مفتاح المحتوى**.
- لا يخزن أي شيء (لا يوجد KV، ولا R2، ولا قاعدة بيانات، ولا استدعاء تخزين)، ولا يسجل أي شيء (إمكانية المراقبة معطلة)، وليس لديه حسابات، و
  لا يقوم أبدًا بتخزين إطار مؤقتًا: يتم إسقاط إطار النظير الغائب.
- يحمل بالضبط **سر واحد**, مفتاح الوصول، الذي يسمح فقط للطلب بإنشاء غرفة أو الانضمام إليها. بدونها التتابع
  يرفض كل شيء (فشل مغلق).
- يمكن للمشغل وCloudflare رؤية عناوين IP، التي يوجد بها اقتران، عندما يكون كل جانب متصلاً بالإنترنت، وأحجام الإطارات المبطنة و
  توقيت. لا يمكنهم قراءة الجلسات أو الأوامر أو المسارات أو الموافقات أو الدردشة.

## نشر (مرة واحدة)

أنت بحاجة إلى حساب Cloudflare مجاني وNode 22 أو أحدث.

```
cd android/relay
npm install
npx wrangler login
# 1. Make a random access key (43 characters) and keep it for the next step and for the computer's setting:
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
# 2. Store it as a secret (it prompts for the value; it is never written to a file or to git):
npx wrangler secret put ACCESS_KEY
# 3. Deploy:
npx wrangler deploy
```

`deploy` يطبع URL ، مثل `https://tobi-link.<you>.workers.dev`. التحقق من ذلك: `curl https://tobi-link.<you>.workers.dev/`
إجابات `Tobi link relay`. استخدم `wss://` شكل ذلك URL ومفتاح الوصول في إعدادات الكمبيوتر (مرحلة لاحقة).

قد تقوم Wrangler نفسها (أداة Cloudflare، وليس هذا التتابع أو التطبيقات) بإرسال إحصائيات استخدام مجهولة المصدر؛ إيقاف ذلك مع
`export WRANGLER_SEND_METRICS=false` إذا كنت تفضل ذلك.

لا شيء في `wrangler.toml` سر. لا تضيف `ACCESS_KEY` إليها، ل `.dev.vars` في git، أو إلى أي ملف تلتزم به.

## تدوير مفتاح الوصول

1. قم بإنشاء مفتاح جديد (الأمر أعلاه) وقم بتشغيله `npx wrangler secret put ACCESS_KEY` معها.
2. الصق نفس القيمة في إعدادات الكمبيوتر. يتم رفض الاتصالات الجديدة بالمفتاح القديم مرة واحدة؛ المآخذ التي هي
   المفتوحة بالفعل يتم إغلاقها في الإطار التالي. يقوم الكمبيوتر بعد ذلك بإرسال المفتاح الجديد إلى هواتفك المقترنة داخل
   قناة مشفرة، حتى لا يضطروا إلى المسح مرة أخرى.
3. إذا تسرب المفتاح، قم بتدويره. إنه يحمي حصتك المجانية، وليس بياناتك (المحمية بواسطة مفتاح الاقتران).

## حدود الطبقة المجانية وماذا يحدث عند نفادها

مكتوب من ذاكرة حدود Cloudflare المنشورة؛ تحقق من صفحاتهم: يسمح كل من العمال والأشياء المعمرة بحوالي 100000
طلبات يوم على الخطة المجانية، وتحسب رسائل WebSocket الواردة بحوالي 1/20 من الطلب، وتكلف الغرفة الخاملة تقريبًا
لا شيء لأنه السبات. يستخدم إعداد جهاز كمبيوتر واحد وهاتف واحد بضع مئات من "الطلبات" يوميًا. إذا كانت الحصص
مرهقًا، يرفض Cloudflare الطلبات حتى تتم إعادة التعيين اليومي: يقول التطبيق "الترحيل غير متاح" ويستمر في العمل في المنزل
شبكة؛ لا شيء يضيع لأنه لا شيء يتم تخزينه. تعمل خطة العمال المدفوعة (حوالي 5 دولارات شهريًا) على إزالة الحد الأقصى.

## استضافة ذاتية

`tools/dev-relay.ts` هو نفس التتابع في العقدة العادية (يشارك `src/protocol.ts` مع العامل ويتم فحصه بنفس الطريقة
اختبارات السلوك). يتحدث `ws://`, لذا ضع فاصل TLS أمامه على الإنترنت.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

بدون `ACCESS_KEY` يرفض كل طلب غرفة.

## تطوير واختبار

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` يدير العامل محليا؛ تعيين `ACCESS_KEY` لذلك مع أ `.dev.vars` ملف (تم تجاهله بواسطة git).
