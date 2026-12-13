<div dir="rtl" align="center">

# تعريب لعنة ريستهافن — Curse of Resthaven

تعريب عربي كامل لِـ Curse of Resthaven: 15,233 سطر حوار وقصة و4,430 نص واجهة، مع 63 خطًا عربيًا داخل الحزم ليظهر النص متصلًا وباتجاه صحيح من أول تشغيل.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Curse-of-Resthaven-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![المحرك](https://img.shields.io/badge/engine-Unity-6e40c9?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.3**](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## المحتويات

- [عن التعريب](#عن-التعريب)
- [ما الذي يشمله](#ما-الذي-يشمله)
- [قبل التثبيت](#قبل-التثبيت)
- [التثبيت](#التثبيت)
- [إذا لم تعمل اللعبة بعد التثبيت](#إذا-لم-تعمل-اللعبة-بعد-التثبيت)
- [التحقق من الحزمة](#التحقق-من-الحزمة)
- [لقطات من اللعبة](#لقطات-من-اللعبة)
- [الإزالة والاستعادة](#الإزالة-والاستعادة)
- [أسئلة شائعة](#أسئلة-شائعة)
- [حدود التعريب](#حدود-التعريب)
- [سجل التغييرات](#سجل-التغييرات)
- [الاعتمادات والحقوق](#الاعتمادات-والحقوق)

## عن التعريب

التعريب يغطي الحوارات والقصة (15,233 سطرًا) والواجهة بكل تفاصيلها (4,430 نصًا: القوائم والبطاقات والأوصاف والتلميحات والعناوين)، مع 63 خطًا عربيًا (Amiri) مضمّنة داخل الحزم لتظهر الحروف متصلة وباتجاه صحيح. الحزمة مبنية على بناء Steam المحدد (buildid 27034599) وترفض التثبيت على أي بناء آخر بدل أن تخلط نسختين من ملفات اللعبة.

| | |
|---|---|
| **اللعبة** | Curse of Resthaven — لعنة ريستهافن |
| **المعرّف على Steam** | [3796150](https://store.steampowered.com/app/3796150) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity (Addressables) |
| **الإصدار** | v1.3 — 2026-12-13 |
| **حجم التعريب** | 1.33 غ.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

**القصة والحوارات**

- 15,233 سطر حوار وقصة، بترجمة بالمعنى لا حرفيًا.
- أسماء الشخصيات وأماكن الأحداث ونصوص اليوميات.

**الواجهة**

- 4,430 نص واجهة: القوائم والبطاقات والأوصاف والتلميحات والعناوين.
- شاشات الإعدادات والمخزون وشجرة المهارات.

**الخطوط**

- 63 خطًا عربيًا (Amiri) داخل الحزم.
- تشكيل الحروف واتجاه RTL داخل المحرك.

## قبل التثبيت

- نسخة أصلية من **Curse of Resthaven** على Steam (رقم اللعبة 3796150) — Windows 10 أو 11.
- أن تكون اللعبة على البناء المدعوم: **buildid 27034599** (Steam ← خصائص اللعبة ← Updates).
- إغلاق اللعبة تمامًا قبل التثبيت.
- مساحة فارغة نحو 1.5 غ.ب للنسخة الاحتياطية داخل `%LOCALAPPDATA%\UglaResthavenArabic`.
- لا تحتاج Python ولا أي برنامج إضافي، ولا اتصال بالإنترنت.

> [!IMPORTANT]
> التعريب مُختبَر على نسخة Steam · Windows من اللعبة. إذا حدّثت اللعبة تحديثًا كبيرًا فقد يتوقف التعريب عن العمل؛
> في هذه الحالة ارفع بلاغًا بدل تعديل ملفات اللعبة يدويًا.

## التثبيت

1. أغلق اللعبة تمامًا.
2. أبقِ مجلد الحزمة كاملًا: البرنامج و`manifest.json` ومجلد `payload` بجانب بعضها.
3. شغّل `CurseOfResthavenArabicPatch.exe`، ودعه يجد اللعبة تلقائيًا من مكتبات Steam (أو اضغط «استعراض…»).
4. اضغط «تثبيت التعريب». يتحقق البرنامج أولًا من أن ملفات اللعبة أصلية، ثم ينسخ 49 ملفًا معربًا (نحو 1.3 غ.ب) ويأخذ نسخة احتياطية متحقَّقًا من بصماتها.
5. شغّل اللعبة من Steam وستجدها بالعربية.

> النسخة الاحتياطية تُحفظ في `%LOCALAPPDATA%\UglaResthavenArabic` لا داخل مجلد اللعبة، فلا تُحذف مع تحديث Steam.

> إن لم يطابق buildid لعبتك، يرفض البرنامج التثبيت ويطلب انتظار تحديث الحزمة — هذا مقصود لكي لا تختلط نسختان من ملفات اللعبة.

> لا تُلمس ملفات الحفظ، والتعريب يعمل دون اتصال بالإنترنت.

## إذا لم تعمل اللعبة بعد التثبيت

إن أُغلقت اللعبة فورًا، أو بقيت على شاشة سوداء بعد شعار الاستوديو، أو تجمّدت في شاشة التحميل، فالمشكلة عندنا لا عندك. الترتيب الصحيح:

1. أغلق اللعبة، ثم شغّل `CurseOfResthavenArabicPatch.exe` واضغط «إزالة التعريب» للعودة إلى نسخة سليمة.
2. من Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.
3. جرّب اللعبة بالإنجليزية: إن عملت فالمشكلة في التعريب وحده، ونستطيع إصلاحها في تحديث.
4. افتح [بلاغ عطل](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/issues/new?template=01-game-broken.yml) وأرفق buildid ونظام التشغيل وآخر 40 سطرًا من `Player.log` (تجده في `%USERPROFILE%\AppData\LocalLow`).

> [!WARNING]
> لا تحذف مجلد اللعبة لحل المشكلة. الإزالة أو التحقق من ملفات Steam يعيدان كل شيء، وملفات الحفظ لا تُلمس في الحالتين.

## التحقق من الحزمة

قد يصل التحميل ناقصًا إذا انقطع الاتصال، والحزمة كبيرة. قارن البصمة قبل التشغيل:

```bat
certutil -hashfile Curse_of_Resthaven_Arabic_v1.3.zip SHA256
```

البصمة الصحيحة لهذا الإصدار:

```text
ae859fad7adccd95f58ae4900b5105c66657eb656e7101f2e9c777b4d43b8bd9
```

أو استخدم السكربت المرفق ليتحقق من كل ملف في `SHA256SUMS.txt`:

```bat
python tools\verify_sha256.py "المسار\إلى\مجلد\الحزمة" --zip Curse_of_Resthaven_Arabic_v1.3.zip
```

## لقطات من اللعبة

الصور من داخل اللعبة بعد التعريب. اضغط على أي صورة لعرضها بالحجم الكامل.

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-main-menu.webp"><img src="docs/screenshots/01-main-menu.webp" width="420"></a><br><sub>القائمة الرئيسية</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-dialogue-market.webp"><img src="docs/screenshots/02-dialogue-market.webp" width="420"></a><br><sub>الحوارات وأسماء المتكلمين</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-food-market.webp"><img src="docs/screenshots/03-food-market.webp" width="420"></a><br><sub>سوق الغذاء والتجارة</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-dialogue-port.webp"><img src="docs/screenshots/04-dialogue-port.webp" width="420"></a><br><sub>حوارات الميناء</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-map.webp"><img src="docs/screenshots/05-map.webp" width="420"></a><br><sub>خريطة مخبأ هاستينغز</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/06-dialogue-governor.webp"><img src="docs/screenshots/06-dialogue-governor.webp" width="420"></a><br><sub>حوارات الحاكم في الحانة</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/07-narration.webp"><img src="docs/screenshots/07-narration.webp" width="420"></a><br><sub>سرد القصة وبطاقات الاختيار</sub></td>
<td align="center" width="50%"></td>
</tr>
</table>

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `CurseOfResthavenArabicPatch.exe` واضغط «إزالة التعريب»، أو شغّل `إزالة_التعريب.cmd`.
3. يعيد البرنامج الملفات الأصلية بعد التحقق من بصماتها.

> بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة** يعيد اللعبة إلى الإنجليزية في دقيقة تقريبًا.

> ملفات الحفظ خارج نطاق التعريب تمامًا.

## أسئلة شائعة

| السؤال | الجواب |
|---|---|
| لماذا يرفض البرنامج التثبيت ويذكر buildid؟ | لأن الحزمة مبنية على البناء 27034599. بعد أي تحديث من Steam تتغيّر ملفات الحزم، وتثبيت تعريب قديم فوقها يُفسدها. انتظر تحديث الحزمة أو استخدم التحقق من ملفات اللعبة للعودة للأصل. |
| هل أحتاج مساحة إضافية؟ | نعم، نحو 1.5 غ.ب للنسخة الاحتياطية في `%LOCALAPPDATA%\UglaResthavenArabic`، تُحذف مع الإزالة. |
| هل تتأثر ملفات الحفظ؟ | لا. التعريب يستبدل حزم الأصول النصية فقط، ولا يقترب من ملفات الحفظ. |
| المثبّت كبير، هل يمكنني حذف مجلد payload بعده؟ | يمكنك حذف الحزمة بعد نجاح التثبيت، لكنك ستحتاجها للإزالة الآمنة من داخل اللعبة؛ وإلا فاستخدم التحقق من ملفات Steam. |
| لماذا يظهر تنبيه من برنامج الحماية؟ | مثبّتات PyInstaller تُنبّه عليها بعض البرامج زورًا. البصمة في `SHA256SUMS.txt` تتيح لك التحقق من كل ملف. |

## حدود التعريب

نذكرها صراحةً بدل أن تكتشفها في منتصف اللعبة:

- أسماء الأعلام وبعض علامات الاستوديو تبقى لاتينية عن قصد.
- الصور التي تحتوي نصًا مرسومًا داخل اللعبة تبقى كما هي لأنها ليست نصًا قابلًا للترجمة.
- الترجمة غير رسمية، أُعدّت لهذا البناء من اللعبة؛ وأي تحديث كبير من المطوّر يحتاج حزمة جديدة.
- الحزمة كبيرة (1.36 غ.ب) لأنها تشمل حزم الأصول والخطوط، لا نصوصًا فقط.

## سجل التغييرات

### v1.3 — 2026-12-13

- بناء جديد للحزمة والمثبّت، وبصمات محدَّثة في `SHA256SUMS.txt`.

### v1.2 — 2026-12-04

- أُصلح ظهور وسم الصوت `[vo="…"]` كنص اسم متكلم في بعض أسطر السرد.
- الوسم يبقى الآن في آخر السطر كما في الأصل، وأسطر السرد بلا اسم متكلم تبدأ بنقطتين فارغتين حتى لا يلتقط Yarn نصف الجملة كاسم.

### v1.1 — 2026-12-04

- أُصلح توقف اللعبة على شاشة سوداء بعد المشهد السنمائي الأول: كان ترتيب الحوار بالاتجاه المرئي يُفسد تعريف اسم المتكلم في Yarn، فيتوقف محرك الحوار. الحوار الآن كامل ولا يتوقف.

### v1.0 — 2026-12-04

- الإصدار الأول: 15,233 سطر حوار وقصة مترجم بالمعنى.
- 4,430 نص واجهة: القوائم والبطاقات والأوصاف والتلميحات.
- 63 خطًا عربيًا (Amiri) مضمّنة مع ضبط RTL وتشكيل الحروف.
- مثبّت يتحقق من buildid وبصمات الملفات، ونسخة احتياطية في `%LOCALAPPDATA%`.

## الاعتمادات والحقوق

- **اللعبة:** Curse of Resthaven — تطوير ونشر Hilltop Studios (نشر Digital Bandidos)
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة، ولا يتجاوز أي حماية تقنية. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

A full Arabic localization for Curse of Resthaven: 15,233 dialogue and story lines, 4,430 UI strings, and bundled Arabic fonts with correct shaping and RTL.

Install: close the game, keep the pack folder intact (exe + `manifest.json` + `payload`), run `CurseOfResthavenArabicPatch.exe`, press install. Uninstall with the same tool or `إزالة_التعريب.cmd`.

Download the latest pack from [Releases](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/releases). Remove the added files to uninstall.
- **If the game stops working:** uninstall the patch first, then verify the game files in Steam. Do not delete the game folder.
- **Integrity:** compare the archive with `SHA256SUMS.txt`, or run `python tools/verify_sha256.py <folder> --zip Curse_of_Resthaven_Arabic_v1.3.zip`.
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
Broken text or a black screen? Open an [issue](https://github.com/yumorgan34-netizen/Curse-of-Resthaven-Arabic/issues/new/choose) and we will fix it.
