# RateNest — تقرير حادثة الاكتشاف والفهرسة
**التاريخ:** 2026-12-05  
**الحالة:** تشخيص أولي موثق؛ السبب الجذري لم يُحسم بعد.  
**النطاق:** `Fadhel-docom/RateNest` فقط؛ الخاصية الأساسية `https://ratenest.pages.dev/`.

## ملخص تنفيذي
لا توجد حتى هذا التاريخ صفحة مؤكدة في فهرس Google من الصفحات الثلاث التي فُحصت. أداة Google Search Console أعادت `URL is unknown to Google` للرئيسية و`/per-word-rate-calculator` و`/project-pricing`. Sitemap المرسلة في 2026-10-28 لا تزال `isPending=true` مع صفر أخطاء وصفر تحذيرات. هذا يثبت تعثر اكتشاف/معالجة Google للروابط، لكنه لا يثبت وحده وجود حظر أو عقوبة أو خطأ HTTP.

## أدلة Google Search Console — 2026-12-05
- الخاصية الصحيحة موجودة في الحساب المتصل، وصلاحيتها `siteOwner`: `https://ratenest.pages.dev/`.
- `https://ratenest.pages.dev/sitemap.xml`: `isPending=true`، `errors=0`، `warnings=0`، آخر إرسال 2026-10-28T06:15:44Z.
- فحص الفهرس للرئيسية و`/per-word-rate-calculator` و`/project-pricing`: `coverageState=URL is unknown to Google`، مع حقول الزحف/الروبوتات غير محددة.
- تقرير Search Analytics من 2026-11-01 إلى 2026-12-02 لم يُرجع صفوفًا. لا نترجم غياب الصفوف إلى أرقام أداء مؤكدة أو إلى حكم مستقل على الفهرسة.
- واجهة API المستخدمة لا توفر Live Test؛ يلزم فحص Live URL في واجهة Search Console لتأكيد `Page fetch` و`Crawl allowed` و`Indexing allowed`.

## أدلة Bing Webmaster — 2026-12-05
- الخاصية `https://ratenest.pages.dev/` موثقة/Verified.
- Sitemap: `Success`، أربعة روابط، آخر crawl مسجل 2026-11-02T07:50:21Z.
- URL inspection: الرئيسية اكتُشفت 2026-10-27 وآخر زحف 2026-11-07؛ `/project-pricing` اكتُشفت 2026-11-02 وآخر زحف 2026-11-30؛ `/per-word-rate-calculator` لا يملك تاريخ اكتشاف/زحف في نتيجة الفحص.
- إحصاءات Bing التجميعية أظهرت `in_index=2` في الأيام المعروضة من 2026-10-30 إلى 2026-12-03، لكن `LIST_CHILD_URLS` أعاد قائمة فارغة و`top_pages` بلا صفوف. لذلك لا ننسب هذين الرابطين إلى صفحات بعينها ولا نعلن ظهورًا أو نقرات.
- تقرير أخطاء الزحف أعاد قائمة فارغة؛ لا يثبت ذلك عدم وجود كل أنواع مشاكل الزحف.

## مراجعة ملفات المصدر على main
- `robots.txt` يسمح للزواحف، ويشير إلى Sitemap الصحيحة على `ratenest.pages.dev`.
- `sitemap.xml` يحتوي خمسة عناوين canonical على النطاق الأساسي.
- الصفحات الخمس في المصدر تحمل canonical صحيحًا ولا تحتوي meta robots noindex.
- الرئيسية تربط داخليًا بالأدوات والأدلة؛ والصفحات الأخرى تحتوي روابط داخلية.
- لا يظهر في فحص المصدر سبب واضح من نوع منع robots أو noindex أو canonical خاطئ.
- هذا فحص ملفات GitHub، وليس تحققًا من استجابة HTTP/HTML الحية التي يراها Googlebot.

## حالة النشر والاستضافة
- Cloudflare Pages project `ratenest` مرتبط بالمستودع الصحيح، والفرع الإنتاجي `main`، ولا توجد أوامر build أو مجلد إخراج مخصص.
- آخر نشر إنتاجي ظاهر في API: نجاح في 2026-12-02 على commit `a397fd842d6d795c6559477f78fbe3420ceacfcd`.
- النطاق المرتبط الوحيد هو `ratenest.pages.dev`؛ لا يوجد custom domain في إعداد المشروع.
- محاولة الجلب المباشر من بيئة الفحص هنا لم تصل إلى DNS، لذلك لا نملك تحققًا مستقلًا من HTTP status أو headers أو HTML الحي.

## الاستنتاج الحالي
1. **ليس لدينا دليل على منع صريح في ملفات المصدر**: robots وcanonical وnoindex وsitemap تبدو سليمة في GitHub.
2. **العائق المؤكد في Google هو الاكتشاف/المعالجة**: الروابط الثلاثة غير معروفة لـGoogle وSitemap لا تزال Pending بعد أكثر من شهر.
3. **Bing أكثر تقدمًا من Google في الزحف**: قرأ Sitemap وزحف صفحتين على الأقل بحسب بيانات URL inspection، لكن الظهور غير مثبت.
4. **عامل الاستضافة المشتركة `.pages.dev` احتمال يستحق الاختبار، لا حقيقة مثبتة**. توجد إجابات حديثة في منتدى Google Search Central تشير إلى أن بعض النطاقات الفرعية المشتركة قد تواجه قيودًا ديناميكية في حصص طلبات الفهرسة/الزحف؛ لا تثبت أن هذا هو سبب RateNest.
5. لا نعلن وجود عقوبة، أو حظر، أو خلل Cloudflare، أو رفض جودة من Google قبل فحص Live URL ومراجعة التفاصيل.

## خطة الإنقاذ — بالترتيب
### P0 — إثبات قابلية الوصول الحية
- إجراء Live URL Test للرئيسية وSitemap وصفحة واحدة عميقة من Search Console، وتسجيل Page fetch وCrawl allowed وIndexing allowed وHTML المعروض.
- جلب HTTP status وredirect chain وresponse headers وHTML الفعلي من شبكة مستقلة، ومقارنة نسخة الإنتاج مع commit `a397fd8`.
- فحص robots وsitemap من منظور Googlebot Smartphone، لا من ملف GitHub فقط.

### P1 — إصلاح ما يظهره الدليل
- إذا كان Live Test يفشل: إصلاح السبب المحدد (HTTP/redirect/robots/header/content negotiation) عبر فرع وPR واختبار حي بعد النشر.
- إذا كان Live Test ناجحًا: لا نعيد تسمية Sitemap أو إرسالها مرارًا؛ نركز على اكتشاف الروابط والإشارات الداخلية والخارجية الحقيقية وجودة الصفحات، ثم نراقب.
- إضافة روابط سياقية بين الصفحات الخمس عند وجود سياق مفيد، لا تكرار روابط آليًا.

### P2 — تجربة النطاق الخاص
- تقييم نطاق مستقل منخفض التكلفة كاختبار تحكم لتقليل الاعتماد على نطاق استضافة مشترك، مع تقدير تكلفة التجديد والهجرة و301 وcanonical وSearch Console/Bing.
- **لا شراء ولا نقل canonical ولا تغيير DNS دون موافقة المالك**. لا ضمان أن النطاق الخاص سيؤدي إلى الفهرسة.

### P3 — إثبات النتيجة
- إعادة فحص URL Inspection بعد تغيّر حقيقي ومرور وقت معقول.
- فصل: اكتشاف URL، الزحف، أهلية الفهرسة، الفهرسة، الظهور، النقرات.
- لا نعتبر نجاح deployment أو Sitemap Success في Bing دليلًا على فهرسة Google.

## ما لم يحدث
لم نطلب فهرسة URLs، ولم نعد إرسال Sitemap، ولم نغير robots.txt أو headers أو canonical أو إعدادات Cloudflare، ولم نشترِ نطاقًا، ولم نطلق تتبعًا أو تواصلًا خارجيًا.
