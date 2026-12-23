# sultan-history

تطبيق الدراسات الاجتماعية – الصف الثاني الإعدادي – الترم الأول.

## الملفات

- `index.html` — التطبيق نفسه (يُفتح من رابط GitHub Pages، وليس من صفحة عرض الكود).
- `summaries-data.js` — محتوى «ملخصات الدروس»: الدروس الأحد عشر بنقاطها ومصطلحاتها وأسئلتها المتوقعة.
- `images/` — صور الخرائط التي تشير إليها أسئلة الخريطة بمسارات نسبية.
- `social-studies-question-bank-with-maps.xlsx` — **ملف البنك الأساسي**: استيراد واحد يعطي 823 سؤالًا (339 اختيار من متعدد، 82 صح أو خطأ، 47 إكمال بكلمات الصندوق، 336 إجابة قصيرة، 19 خريطة).
- `social-studies-question-bank-535-with-maps.xlsx` — النسخة السابقة من البنك (535 سؤالًا) محفوظة كما هي للمقارنة والرجوع.
- `social-studies-question-bank-102-with-maps.xlsx` — نسخة أقدم (102 سؤال).
- `social-studies-question-bank-prep2-term1-c04ee470.xlsx` — البنك النصي القديم (96 سؤالًا).
- `maps-answer-sheet.xlsx` — أسئلة الخرائط وحدها (19 سؤالًا).

- كل درس فيه الآن **جداول تلخيصية ورسوم توضيحية** إلى جانب النقاط: جداول مقارنة (مثل نسب إنتاج المعادن، ومظاهر السطح، وأنظمة الغابات)، ورسوم بالأعمدة للنسب والأرقام، ومخططات تدفق للمراحل والأسباب والنتائج، ومخططات شجرية للعوامل والأهمية.
- الجداول والرسوم كلها من أرقام الدرس ومعلوماته نفسها، وتظهر في مكانها المناسب بين أقسام الدرس.
- **الخط أكبر** في القراءة والطباعة، وفيه زر «🔠 خط أكبر» أعلى صفحة الدرس ويتذكر الاختيار في المتصفح.
- على الموبايل يتحول الجدول إلى بطاقات: كل صف بطاقة، وكل خلية بعنوانها، فلا تمرير أفقي.
- في الطباعة: الجداول تُطبع كجداول A4، والرسوم تُطبع بألوانها، ولا يُقطع جدول أو رسم بين صفحتين.

## آخر نسخة من البنك (تلقائيًا)

- التطبيق يقرأ البنك من آخر نسخة منشورة عند فتحه: يطلب `bank-version.json` بلا تخزين مؤقت، ثم يتحقق من بصمة SHA-256 لملف `social-studies-question-bank-with-maps.xlsx` قبل الاستيراد.
- إذا لم يكن في المتصفح بنك، أو كان بنكًا منشورًا قديمًا، يُحمَّل تلقائيًا ويُسجَّل «آخر تحديث». وإذا استورد المعلم ملفه الخاص، لا يُستبدل تلقائيًا، بل يظهر زر «تحديث الآن».
- **عند تغيير ملف البنك، أعد توليد `bank-version.json`** وإلا بقي الطلاب على النسخة القديمة:

```bash
python3 - <<'PY'
import hashlib,json
f='social-studies-question-bank-with-maps.xlsx'
b=open(f,'rb').read()
json.dump({'app':'sultan-history','file':f,'sha256':hashlib.sha256(b).hexdigest(),'bytes':len(b),'updated':'2026-12-22'},open('bank-version.json','w'),ensure_ascii=False,indent=1)
PY
```

## ملخصات الدروس

- قسم جديد داخل التطبيق: من الرئيسية ← «ملخصات الدروس» ← الوحدة ← الدرس.
- 11 درسًا لكل الوحدات الأربع، مكتوبة من كتاب الطالب 2026/2027، ولكل درس نطاق صفحاته المطبوعة ظاهر أعلى صفحته.
- كل ملخص فيه: مقدمة قصيرة، وأقسام بنقاط أساسية، ومصطلحات ومفاهيم، وأسئلة متوقعة بإجاباتها.
- زر «طباعة الملخص» يعطي نسخة A4 نظيفة بلا أزرار أو قوائم، وفيها عنوان الدرس ووحدته وصفحاته.
- روابط مباشرة: `#summaries` لصفحة الوحدات، و`#summaries/u1l1` لدرس بعينه (من `u1l1` إلى `u4l2`).
- صفحة الملخصات تعرض الآن **الخرائط التسع عشرة** كلها: خمس عشرة خريطة من خرائط الكتاب بأرقامها، وأربع خرائط كانت في التطبيق قبل تدقيق الكتاب ولم تُضف إلى الملخصات: `map-asia-europe` و`map-straits` و`map-near-east` و`map-ecosystems` و`map-europe`. أُضيفت الخمس بنسخ `*-summary.png` من الصورة نفسها التي يعرضها سؤال الخريطة، مع أرقام العناصر بالخط العربي ١–٥ كما في السؤال، ووُضعت في دروسها: u1l1 (المضايق ومظاهر السطح)، u2l1 (الشرق الأدنى)، u3l1 (النظم البيئية)، u4l1 (أوروبا).
- أربع من الخمس المضافة صور من رسم التطبيق لا من صفحات الكتاب، فلا تحمل رقم «خريطة (n)» في عنوانها؛ عُنونت بوصف محتواها. والخامسة `map-asia-europe` هي نسخة التطبيق من خريطة الكتاب «خريطة (٢) بعض مظاهر السطح في قارتي آسيا وأوروبا» (ص ١١)، فحملت رقمها في الملخص.

## مصادر أسئلة البنك الأساسي

- 785 سؤالًا من كتاب الطالب (نسخة الوزارة) 2026/2027، ولكل سؤال رقم الصفحة المطبوعة، والدرس مذكور في عمود «ملاحظات المراجعة».
- 25 سؤالًا من أوراق امتحانات ومذكرات مطابقة للمنهج الحالي: نماذج اختبارات شهر نوفمبر 2026/2027 من سلاح التلميذ، ونماذج الامتحانات الشاملة 2026/2027 من الملتقي. اسم الورقة والسنة مكتوب في عمود «المصدر» لكل سؤال، وصفحة الكتاب التي وردت فيها المعلومة.
- أُسقطت الأسئلة التي تخص منهج «الوطن العربي» القديم أو لا ترد معلوماتها في كتاب الطالب الحالي.
- أسئلة الخريطة التسعة عشر تعتمد على صور مجلد `images` نفسها، وكلها من خرائط الدروس في كتاب الطالب.

## الدفعة المقالية (275 سؤالًا)

- 25 سؤالًا لكل درس من الدروس الأحد عشر، بصيغ ورقة الامتحان نفسها: «بم تفسر» 93، «دلل على» 55، «ما النتائج المترتبة على» 51، «ما العلاقة بين» 48، «قارن بين» 28.
- لكل سؤال إجابة نموذجية كاملة، ورقم صفحة الكتاب المطبوعة، والوحدة والدرس، والتفسير الذي يوضّح موضع المعلومة.
- رُفضت 19 سؤالًا مكررًا لأنها تعيد أسئلة موجودة في البنك نفسه بصيغة أخرى، فبقي 275 سؤالًا جديدًا.
- لا تحتوي الدفعة على أرقام أو إحصاءات أو تواريخ من خارج نص الكتاب.
- التصحيح: التطبيق لا يدّعي تصحيح المقال آليًا. يعرض الإجابة النموذجية كاملة، ثم يطلب من الطالب تقييم إجابته (صحيحة/غير صحيحة) بعد المقارنة، في التدريب وفي مراجعة ورقة الترم.

## توزيع البنك

- الأنواع: 339 اختيار من متعدد، 82 صح أو خطأ، 47 إكمال بكلمات الصندوق، 336 إجابة قصيرة، 8 خرائط.
- الوحدات: الأولى 148، الثانية 305، الثالثة 211، الرابعة 148.
- الصعوبة: 132 سهل، 534 متوسط، 146 صعب.
- المهارات: 422 تاريخ، 310 جغرافيا، 62 فهم واستنتاج، 18 خرائط ورسوم.

## التدريب على وزن الورقة

- الجلسة الافتراضية في «خصص تدريبك» 20 درجة: 6 درجات موضوعي (30%) و14 درجة مقالي (70%)، أي 19 سؤالًا (6 موضوعي + 7 مقالي). الخيارات الأخرى 40 و60 درجة بنفس النسبة، و«كل الأسئلة المتاحة» يعطي البنك كله بلا خلط.
- الدرجات: سؤال الاختيار من متعدد وصح/خطأ وإكمال الصندوق = درجة واحدة، والسؤال المقالي = درجتان، وسؤال الخريطة = عدد عناصره.
- تُحترم الفلاتر كلها: الوحدات، ونوع الأسئلة، والصعوبة، والمهارة، وتضمين الأسئلة المرتبطة بنص. وإذا كان الفلتر على نوع واحد (مثل اختيار من متعدد فقط) تُلغى نسبة الـ30/70 لأن الجلسة نوع واحد.
- شريط أعلى جلسة التدريب يعرض توزيع الدرجات الفعلي (موضوعي/مقالي) قبل الحل.
- النسبة محسوبة بالدرجات لا بعدد الأسئلة، لأن السؤال المقالي بدرجتين والموضوعي بدرجة.

## اختبار الترم

وضع منفصل داخل «تخصيص اختبار» (وزر في الرئيسية) يبني ورقة واحدة كاملة على مواصفات آخر الترم، ولم يتغير:

- 30 درجة، أربعة أسئلة، وساعتان بمؤقّت ظاهر (والتسليم المبكر مسموح).
- السؤال الأول خريطة أو صورة أثرية بعناصر مرقّمة (4–5 درجات)، ثم أسئلة الاختيار من متعدد (30% من الدرجة)، ثم الإجابات القصيرة (بقية الدرجة).
- أوزان الوحدات 6 / 11 / 8 / 5 درجات، وتُطبَّق بأقرب توزيع ممكن لبنكك.
- لا تظهر أي إجابة أو تصحيح أو توضيح قبل التسليم، والتنقل بين الأسئلة حر مع إمكانية تغيير الإجابات.
- بعد التسليم: الدرجة من 30، وتوزيع الدرجات على الأسئلة والوحدات، والإجابة النموذجية لكل سؤال.
- إن لم يكفِ البنك لبناء ورقة كاملة، يوضّح التطبيق ما ينقصه ولا ينشئ ورقة ناقصة.

## الاستيراد

افتح رابط الموقع، ثم زر «تحديث بنك Excel»، واختر ملف البنك الأساسي `social-studies-question-bank-with-maps.xlsx`. الاستيراد يستبدل البنك الحالي بالكامل، لذا استورد الملف الذي تريده كاملًا.

## إضافة أسئلة جديدة

أضف الصفوف في آخر ورقة «بنك الأسئلة» بنفس الأعمدة ولا تغيّر ترتيبها، واحتفظ بالرموز فريدة (رمز مكرر واحد يرفض الاستيراد بالكامل). أرقام «ملخص» محسوبة من الورقة نفسها، فتظهر الزيادة تلقائيًا بعد الاستيراد.

## Exam shows nothing before submit (checked 2026-12-22)

- Verified in the live term exam: across all 18 questions there is no model answer, no explanation, no correction, no score, no teacher-only block and no listening script — only the timer, the answered count and the paper's own marks. The result, per-section marks and model answers appear only after Submit.
- Added `#exam .teacher-only,#exam .t-only{display:none!important}` as a guard, so a teacher-only block can never render inside a paper even for the teacher role.

## Map question removed after curriculum check (2026-12-22)

- Verified against the 2026/2027 ministry student book (`2026_2027/Prepratory/Prepratory2/Term1/StudentBook/Social_studies_prep2_t1.pdf`, 106 pages) that no lesson contains a map of Egypt and the Nile, and that the unit's own maps are of Asia, Europe, the Near East and their ecosystems.
- Removed `MAP-06` ("خريطة مصر والنيل" — delta, Aswan, Red Sea, Mediterranean, Sinai). That is Grade 7 Africa/Egypt content, not in this book, and its stated page range 26–30 holds the end of the Unit 1 assessment and the Unit 2 opening with a map of Asia. `images/map-nile.png` and its rows in `maps-answer-sheet.xlsx` went with it.
- The remaining five map questions were checked item by item against the maps in the book: Ural/Caspian/Tibet/Everest/Volga; Gibraltar/Bosphorus/Black Sea/Danube/Mediterranean; Nile/Tigris/Euphrates/Yemen/Red Sea; ecosystem belts; Balkans/Greece/Italy/Rhine/Aegean.

## Map question added for the energy map (2026-12-22)

- The 2026/2027 book carries 18 study maps; the bank had questions for five of them. Added `MAP-06` for the book's own energy map, printed p19 (PDF 20), خريطة (٤) توزيع بعض مصادر الطاقة في قارتي آسيا وأوروبا: five numbered symbols, answers taken from the map's own legend — طاقة شمسية، غاز طبيعي، فحم، طاقة الرياح، طاقة كهرومائية.
- `images/map-energy.png` is a crop of the book's map with five numbered badges. Each badge is joined by a short leader line to a thin red ring drawn around the exact symbol the number refers to, so a symbol of another type standing nearby cannot be mistaken for the answer (the energy map has coal circles, oil crosses, gas asterisks, solar dots, wind asterisks and hydro dots close together). The legend is kept in the crop because the answers come from it.
- The map keeps the book's printed region names; only the numbered symbols are added.

## Two more map questions added (2026-12-22)

- `MAP-07` — the book's forests map, printed p58 (PDF 59), خريطة (١) توزيع نظم الغابات. Five numbered belts answered from the map's own legend: الصنوبرية، النفضية، غابات البحر المتوسط، الموسمية، المدارية المطيرة.
- `MAP-08` — the book's grasslands and deserts map, printed p64 (PDF 65), خريطة (٢) توزيع نظم الحشائش ونظم الصحاري. Five belts: حشائش التندرا، الإستبس، السافانا، الصحاري المعتدلة، الصحاري الحارة.
- Both use the same convention as `MAP-06`: the book's own map and legend, a red ring around the exact region each number refers to, and a short leader line to the numbered badge. Region colours were read from the map itself and matched to the legend swatches before the key was written.
- The pale `نظام الصحاري الباردة` belt was left out of `MAP-08` on purpose: it is nearly white on a white page, so a student could not fairly be asked to find it.

## Water ecosystems map added (2026-12-22)

- `MAP-09` — the book's water ecosystems map, printed p70 (PDF 71), خريطة (٣) توزيع النظم البيئية المائية في قارتي آسيا وأوروبا. The legend carries four classes — أنهار، مسطحات مائية، أراضٍ رطبة، غابات المنجروف — and the five numbered items are بحر قزوين، البحر الأسود، الأراضي الرطبة في سيبيريا الغربية، غابات المنجروف على ساحل بحر العرب، وغابات المنجروف في جنوب شرق آسيا (إندونيسيا).
- `images/map-water.png` keeps the book's legend inside the crop because the answers come from it. Each number sits in a thin red ring on the exact feature with a leader line to its badge, the same convention as `MAP-06` to `MAP-08`. Every point was checked against the map's own colours and the legend swatches, and the Black Sea and Caspian were confirmed by their shapes in a zoomed crop before the key was written.
- Correction to the earlier map census: this edition has no separate deserts map. خريطة (٢) on p64 already carries the grasslands and both desert belts (`MAP-08`), and خريطة (٣) is the water map on p70. Printed p66, p67 and p68 hold text only, plus the book's own numbered activity map on p68 that asks students to write what each of its five numbers means.

## Islamic state extent map added (2026-12-22)

- `MAP-10` — the book's map of the Islamic state in the different eras, printed p48 (PDF 49), خريطة (٦) امتداد الدولة الإسلامية في العصور المختلفة. Five shaded areas answered from the map's own key: الحجاز (العصر النبوي)، العراق (عصر الخلفاء الراشدين)، المغرب العربي (العصر الأموي)، بلاد ما وراء النهر (العصر الأموي)، بلاد الهند (فتحت على أيدي غير العباسيين).
- `images/map-islamic.png` keeps the book's legend box below the map because the answers come from it. Each number sits in a thin red ring inside its shaded area with a leader line to its badge.
- The map's pink shade (العصر العباسي) is not used in the question: on this map it covers بلاد غرب إفريقيا والسودان والصومال and a band across northern Asia, which is not a fair area to ask a student about. The four shades used were matched to the legend swatches by pixel colour and agree with the history in the lesson.

## الحسابات (وضع السحابة)

التطبيق بيتبعت بـ `FB_CFG=null`، وده بيخليه في الوضع المحلي: مفيش دخول، وكل حاجة محفوظة في المتصفح.
لتشغيل الحسابات، حط الخمس قيم بتوع مشروع Firebase في `FB_CFG` في سكربت الموديول في آخر `index.html`:

```js
const FB_CFG={apiKey:"…",authDomain:"….firebaseapp.com",projectId:"…",storageBucket:"….appspot.com",messagingSenderId:"…",appId:"…"};
```

المشروع محتاج، مرة واحدة:

1. Authentication ← Sign-in method ← Email/Password ← Enable.
2. Firestore Database ← إنشاء قاعدة البيانات.
3. Firestore Database ← Rules ← الصق `firestore.rules` من الريبو ← Publish.
4. افتح الموقع. مفيش حد داخل والمشروع لسه مفيهوش حسابات، فأول شاشة بتكون «أول تشغيل: أنشئ حساب المعلم».
   الحساب ده بيبقى المعلم وبيتسجل في `meta/setup`. بعد كده نفس الشاشة بتبقى دخول عادي.

مشروع واحد بيخدم تطبيق الإنجليزي وتطبيق الدراسات. `APP_NS` هنا `ss` وهناك `en`، فالبنوك والتقدم بيتحفظوا في
`banks_ss`/`progress_ss` و`banks_en`/`progress_en`. مجموعة `users` مشتركة، وإيميل الدخول `username@sultan.app`
في التطبيقين — لازم `MAIL_DOMAIN` يبقى نفسه في الاتنين، وإلا نفس اسم المستخدم يبقى حسابين مختلفين.

شاشة «الطلاب» عند المعلم بتنشئ حسابات الطلاب (كل سطر: `الاسم , اسم المستخدم , كلمة السر`) وبتوضح لكل طالب
عدد اختباراته ومتوسطه. وشاشة «إتاحة الأسئلة» بتحدد الطالب يشوف أنهي وحدات.
