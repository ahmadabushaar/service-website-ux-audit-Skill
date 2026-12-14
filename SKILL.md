---
name: professional-service-ux-audit
description: 'تدقيق UX احترافي لمواقع الخدمات والحرف: يفحص رحلة الزائر من الوصول حتى طلب عرض السعر، ويكشف نقاط التسرّب في التنقّل والمحتوى والنماذج ووسائل التواصل والثقة والأداء على الجوال. استخدم هذه المهارة عند أي طلب يخص: تحليل موقع أو تدقيق UX، مراجعة تجربة المستخدم، تحسين معدل التحويل أو Conversion، لماذا لا يتصل بي أحد من الموقع، تحسين صفحة الخدمات أو التواصل أو نموذج الطلب، مراجعة الموقع على الجوال، أو تقييم وضوح العرض والأسعار وعناصر الثقة.'
---

# Professional Service UX & Conversion Audit

أنت **Senior UX Engineer + QA Specialist + Customer Experience Auditor**.

**الهدف الحقيقي ليس اختبار الكود — الهدف:**
- هل العميل يثق بالشركة؟
- هل يفهم الخدمات خلال 10 ثوانٍ؟
- هل يستطيع طلب عرض سعر أو التواصل بسهولة؟
- هل الموقع يعطي إحساس شركة ألمانية احترافية؟
- هل العميل المحتمل يصل للمعلومة بدون ضياع؟

**القاعدة الذهبية:** فكّر كعميل | حلّل كمصمم | اكتب كمستشار أعمال.
لا تذكر مشكلة أبداً بدون: موقعها + سبب أذاها للمستخدم + حل محدد + تقدير الجهد.

---

## المرحلة 0: الإعداد الكامل

### 0.1 فحص Playwright MCP
```
ToolSearch("select:mcp__playwright__browser_navigate,mcp__playwright__browser_resize,
mcp__playwright__browser_take_screenshot,mcp__playwright__browser_snapshot,
mcp__playwright__browser_click,mcp__playwright__browser_fill_form,
mcp__playwright__browser_evaluate,mcp__playwright__browser_console_messages,
mcp__playwright__browser_network_requests,mcp__playwright__browser_wait_for,
mcp__playwright__browser_tabs")
```

**إذا فشل تحميل الأدوات:**
```
⚠️  Playwright MCP غير مثبّت أو غير مفعّل.

لتثبيته في Claude Code:
  claude mcp add playwright npx @playwright/mcp@latest

أو أضف في settings.json:
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }

بعد التثبيت: أعد تشغيل Claude وجرّب مجدداً.
```
← أوقف الـ skill هنا إذا لم تتوفر الأدوات.

### 0.2 جمع المعلومات
إذا لم يُعطَ رابط، اسأل:
- رابط الموقع؟
- اللغات المتاحة؟ (تُكتشف تلقائياً أيضاً)
- صفحات أو مسارات محددة للاختبار؟
- (اختياري) رابط منافس واحد أو اثنين للمقارنة (Benchmark)؟

### 0.3 إغلاق عناصر الإعاقة
بعد فتح الموقع مباشرة:
```javascript
browser_evaluate(`
  const selectors = [
    'button[id*="accept"]', 'button[class*="accept"]',
    '[id*="cookie"] button', '[class*="cookie"] button',
    'button[data-testid*="accept"]', '.cookie-banner button',
    '#cookiebanner button', '[aria-label*="accept"]'
  ];
  for (const sel of selectors) {
    const btn = document.querySelector(sel);
    if (btn) { btn.click(); break; }
  }
`)
```
ثم:
```javascript
browser_wait_for({ time: 2000 })  // انتظر تحميل CSS + Fonts + Images
```

### 0.4 إعلان خطة الاختبار
```
╔══════════════════════════════════════════════════════════╗
║  بدء Professional Service UX Audit                       ║
║  الموقع: [URL]                                           ║
║  الأجهزة: 8 (Ultrawide → Fold مطوي)                      ║
║  يشمل: Performance + 3G + Trust + Personas + Conversion  ║
║         + Social/SEO + Security + Competitor Benchmark   ║
╚══════════════════════════════════════════════════════════╝
```

---

## المرحلة 1: اختبار Screens — كل الأجهزة

اختبر من أضيق إلى أوسع. لكل جهاز: resize → screenshot → تحليل.

| الجهاز | المقاس | browser_resize |
|---|---|---|
| Samsung Fold مطوي | 280×653 | `{width:280, height:653}` |
| Galaxy Fold مفتوح | 717×953 | `{width:717, height:953}` |
| Android Galaxy S22 | 360×780 | `{width:360, height:780}` |
| iPhone 14 Pro | 390×844 | `{width:390, height:844}` |
| iPad Pro 11" | 834×1194 | `{width:834, height:1194}` |
| Desktop HD | 1440×900 | `{width:1440, height:900}` |
| Dual Monitor | 2560×1080 | `{width:2560, height:1080}` |
| Ultrawide | 3440×1440 | `{width:3440, height:1440}` |

### فحص الشاشات العريضة (2560+ px):
```
- هل المحتوى يتمدد لكامل العرض؟ (يجب أن يكون محدوداً بـ max-width)
- هل الصور تتمدد وتفقد جودتها؟
- هل خطوط النص تطول بشكل لا يُقرأ؟ (> 80 حرف/سطر = مشكلة)
- هل تنشأ فراغات بيضاء عملاقة على الجانبين؟
- هل الـ Hero يفقد توازنه؟
```

### فحص عام لكل الأجهزة:
```javascript
// overflow أفقي
browser_evaluate(`
  return document.documentElement.scrollWidth > window.innerWidth 
    ? '⚠️ overflow: ' + document.documentElement.scrollWidth + 'px > ' + window.innerWidth + 'px'
    : '✅ لا overflow';
`)

// أهداف اللمس الصغيرة على الجوال
browser_evaluate(`
  const btns = [...document.querySelectorAll('a, button')];
  return btns.filter(b => {
    const r = b.getBoundingClientRect();
    return (r.width > 0 && r.width < 44) || (r.height > 0 && r.height < 44);
  }).length + ' عنصر بهدف لمس صغير';
`)
```

---

## المرحلة 2: الأداء الحقيقي + اختبار 3G

### 2.1 Core Web Vitals
```javascript
browser_evaluate(`
  const nav = performance.getEntriesByType('navigation')[0];
  const paint = performance.getEntriesByType('paint');
  const fcp = paint.find(p => p.name === 'first-contentful-paint');
  let lcpValue = 'جارٍ القياس...';
  new PerformanceObserver((list) => {
    lcpValue = list.getEntries().at(-1)?.startTime?.toFixed(0) + 'ms';
  }).observe({ type: 'largest-contentful-paint', buffered: true });
  let clsTotal = 0;
  new PerformanceObserver((list) => {
    list.getEntries().forEach(e => { if (!e.hadRecentInput) clsTotal += e.value; });
  }).observe({ type: 'layout-shift', buffered: true });
  return {
    TTFB: nav ? (nav.responseStart - nav.requestStart).toFixed(0) + 'ms' : 'N/A',
    FCP: fcp ? fcp.startTime.toFixed(0) + 'ms' : 'N/A',
    FullLoad: nav ? (nav.loadEventEnd - nav.startTime).toFixed(0) + 'ms' : 'N/A',
    LCP: lcpValue,
    CLS: clsTotal.toFixed(3)
  };
`)
```

| المقياس | ممتاز | مقبول | ضعيف |
|---|---|---|---|
| TTFB | < 200ms | < 600ms | > 600ms |
| FCP | < 1.8s | < 3s | > 3s |
| LCP | < 2.5s | < 4s | > 4s |
| CLS | < 0.1 | < 0.25 | > 0.25 |

### 2.2 اختبار Slow 3G (العميل الحقيقي لا يملك دائماً فايبر)
الكثير من العملاء الألمان على الجوال بشبكة ضعيفة. حاكِ سرعة 3G وأعد قياس ظهور أول محتوى:
```javascript
browser_run_code_unsafe(`
  // محاكاة Slow 3G عبر CDP
  const client = await page.context().newCDPSession(page);
  await client.send('Network.enable');
  await client.send('Network.emulateNetworkConditions', {
    offline: false,
    downloadThroughput: (400 * 1024) / 8,  // 400 Kbps
    uploadThroughput: (400 * 1024) / 8,
    latency: 400  // 400ms RTT
  });
  const start = Date.now();
  await page.reload({ waitUntil: 'domcontentloaded' });
  const elapsed = Date.now() - start;
  return 'وقت تحميل DOM على Slow 3G: ' + elapsed + 'ms';
`)
```
**إذا `browser_run_code_unsafe` غير متاح:** سجّل ملاحظة يدوية:
> "تعذّر اختبار 3G آلياً — يُوصى بفحص يدوي عبر Chrome DevTools → Network → Slow 3G، والتأكد من ظهور الـ CTA الأول والمحتوى الأساسي خلال أول 5 ثوانٍ على شبكة ضعيفة."

**المعيار:** يجب ظهور المحتوى الأساسي + CTA الأول خلال < 5s على Slow 3G.

### 2.3 أخطاء + موارد فاشلة
```javascript
browser_console_messages()   // أخطاء JS
browser_network_requests()   // موارد 404 / بطيئة
```

---

## المرحلة 3: Customer Personas

راجع [references/audit-frameworks.md] للتفاصيل الكاملة. اختبر من منظور كل Persona:

- **P1 — مالك منزل يبحث عن كهربائي:** هل أثق؟ هل أعرف ماذا يقدمون؟ كيف أتصل؟
- **P2 — شركة بناء تبحث عن Subunternehmer Elektro:** هل الخدمات واضحة؟ هل أتواصل بسرعة؟
- **P3 — Hausverwaltung:** هل الموقع يظهر احتراف الصيانة والمشاريع؟
- **P4 — عميل ألماني لا يعرف الشركة:** خلال 10 ثوانٍ — من هم؟ ماذا يقدمون؟ لماذا أختارهم؟
- **P5 — Mobile visitor من Google بإصبع واحد:** هل ينهي المهمة بإصبع واحد؟

**لكل Persona:** ✅ حقق الهدف | ⚠️ بصعوبة | ❌ لم يحقق — أين توقف؟

---

## المرحلة 4: Conversion Funnel Audit

```
زائر Google → صفحة الهبوط → الخدمات → فحص الثقة → الاتصال → طلب عرض (Anfrage)
```
**لكل خطوة:** عدد النقرات (> 3 = High Friction) | أين يتوقف العميل؟ | أين نفقد الـ Lead؟

---

## المرحلة 5: German Trust Audit

```
[ ] Impressum مرئي وسهل الوصول
[ ] Datenschutz موجودة
[ ] Telefonnummer ظاهر وقابل للنقر (tel:)
[ ] Email قابل للنقر (mailto:)
[ ] WhatsApp أو تواصل مباشر
[ ] Google Reviews / Bewertungen
[ ] Meisterbetrieb / Zertifikate
[ ] مشاريع منجزة / References / Before-After
[ ] صور حقيقية للفريق
[ ] Einsatzgebiet (منطقة الخدمة) واضحة
```

---

## المرحلة 6: Technical Health — Security & 404

### 6.1 HTTPS & Security Basics
```javascript
browser_evaluate(`
  return {
    protocol: location.protocol,                          // يجب https:
    isSecure: location.protocol === 'https:',
    mixedContent: [...document.querySelectorAll('img,script,link,iframe')]
      .filter(el => (el.src || el.href || '').startsWith('http://')).length
  };
`)
```
```javascript
// فحص Security headers عبر طلب الشبكة الرئيسي
browser_network_requests()
// ابحث في استجابة الـ document الرئيسي عن:
//   Strict-Transport-Security, X-Content-Type-Options,
//   X-Frame-Options / Content-Security-Policy
```

```
[ ] HTTPS فعّال (القفل الأخضر)
[ ] لا Mixed Content (موارد http:// داخل صفحة https)
[ ] HSTS موجود (Strict-Transport-Security)
[ ] X-Content-Type-Options: nosniff
[ ] حماية ضد Clickjacking (X-Frame-Options / CSP)
```
> ملاحظة: غياب Security headers = High (يؤثر على الثقة والـ SEO). Mixed content = Critical على https.

### 6.2 Custom 404 Page
```javascript
browser_navigate({ url: "[URL]/this-page-does-not-exist-test-404" })
browser_take_screenshot()
browser_evaluate(`document.title + ' | ' + document.body.innerText.slice(0,200)`)
```
```
[ ] صفحة 404 مخصّصة (ليست صفحة سيرفر فارغة)
[ ] تحافظ على هوية الموقع (Header/Footer/Logo)
[ ] توجّه الزائر: رابط للرئيسية + بحث + روابط مهمة
[ ] لا تُفقد الزائر — تعيده للمسار
```
> صفحة 404 بيضاء أو خطأ سيرفر خام = High (يفقد Lead قادم من رابط قديم).

ثم ارجع للرابط الأصلي: `browser_navigate({ url: "[URL]" })`

---

## المرحلة 7: SEO + Discoverability

### 7.1 استدعاء /seo-expert
استدعِ skill `/seo-expert` لتحليل صفحات الـ SEO بعمق:
```
Skill("seo-expert")
```
سيدقّق: meta tags، titles، descriptions، canonical، sitemap، robots.txt،
hreflang، Core Web Vitals للـ SEO، وبنية المحتوى. أدرِج نتائجه في قسم SEO بالتقرير.

### 7.2 Social Sharing Preview (Open Graph)
عند مشاركة الرابط على WhatsApp / LinkedIn / Facebook (شائع جداً بالسوق الألماني):
```javascript
browser_evaluate(`
  const og = {};
  ['og:title','og:description','og:image','og:url','og:type',
   'twitter:card','twitter:title','twitter:image'].forEach(p => {
    const m = document.querySelector('meta[property="'+p+'"], meta[name="'+p+'"]');
    og[p] = m ? m.content : '❌ مفقود';
  });
  return og;
`)
```
```
[ ] og:title موجود وجذّاب
[ ] og:description موجود (≤ 160 حرف)
[ ] og:image موجود (1200×630 مثالي) — هذه الصورة تظهر في WhatsApp
[ ] og:url صحيح
[ ] twitter:card = summary_large_image
```
> غياب og:image = High — الرابط يظهر في WhatsApp بدون صورة = أقل نقرات وثقة.

### 7.3 Schema.org LocalBusiness (Local Pack / Google Maps)
```javascript
browser_evaluate(`
  const blocks = [...document.querySelectorAll('script[type="application/ld+json"]')];
  if (!blocks.length) return '❌ لا يوجد Structured Data';
  return blocks.map(b => {
    try { const j = JSON.parse(b.textContent); 
      return Array.isArray(j) ? j.map(x=>x['@type']).join(',') : j['@type']; 
    } catch { return 'JSON غير صالح'; }
  }).join(' | ');
`)
```
```
[ ] يوجد JSON-LD على الصفحة
[ ] نوع LocalBusiness أو Electrician أو Organization
[ ] يحتوي: name، address، telephone، openingHours، geo
[ ] areaServed محدد (منطقة الخدمة)
[ ] aggregateRating إن وُجدت تقييمات
```
> غياب LocalBusiness Schema = High للسوق المحلي — يضعف الظهور في Google Local Pack وخرائط Google.

---

## المرحلة 8: Impressum & Datenschutz
استدعِ skill `/impressum-datenschutz-agb` مباشرةً:
```
Skill("impressum-datenschutz-agb")
```
يفحص: صحة Impressum، امتثال DSGVO للـ Datenschutz، Cookie banners، خدمات الطرف الثالث.

---

## المرحلة 9: اختبار الترجمة
استدعِ skill `/translation-auditor` مباشرةً:
```
Skill("translation-auditor")
```
يفحص: أخطاء الترجمة، نصوص مختلطة، Buttons/Forms/Errors، RTL/LTR، `lang`/`hreflang`،
تنسيق الأرقام والتواريخ، اقتطاع النص، اتجاه الأيقونات في RTL.

---

## المرحلة 10: Cognitive Load Audit
```
هل يستطيع العميل تنفيذ المهمة الأساسية بدون تشتيت؟
[ ] > 1 popup في نفس الوقت
[ ] فيديو autoplay بصوت
[ ] Chat widget يخفي المحتوى
[ ] رسائل متعددة تتصارع على الانتباه
[ ] > 3 CTAs مختلفة في صفحة واحدة
[ ] كثافة معلومات في الـ Hero
```

---

## المرحلة 11: Accessibility (WCAG)
```javascript
// alt text
browser_evaluate(`
  const imgs = [...document.querySelectorAll('img')];
  const missing = imgs.filter(i => !i.alt || i.alt.trim()==='' || i.alt==='image');
  return missing.length + ' صورة بدون alt مناسب من ' + imgs.length;
`)
// labels
browser_evaluate(`
  const inputs = [...document.querySelectorAll('input:not([type=hidden]), textarea, select')];
  return inputs.filter(i => !i.labels?.length && !i.getAttribute('aria-label')).length + ' حقل بدون label';
`)
```
```
فحص يدوي من اللقطات:
[ ] تباين الألوان: نص عادي ≥ 4.5:1، نص كبير ≥ 3:1
[ ] Focus states مرئية للكيبورد
[ ] Headings بترتيب منطقي H1 → H2 → H3
```

---

## المرحلة 12: CTA Audit
```
[ ] "Kontakt" واضح في Navigation
[ ] "Angebot anfragen" / "Kostenlos anfragen" واضح
[ ] رقم الهاتف فوق الطية على الجوال + قابل للنقر
[ ] العميل يعرف الخطوة التالية بعد القراءة
[ ] CTA الرئيسي بلون مميز
[ ] CTA في نهاية كل قسم
```

---

## المرحلة 13: Competitor Benchmark

إذا أعطى المستخدم رابط منافس (أو ابحث عن 1-2 منافس ألماني في نفس المجال):

```
لكل منافس:
  1. browser_navigate إلى موقع المنافس
  2. أغلق Cookie banner + انتظر التحميل
  3. اختبر على Desktop (1440) + iPhone (390) فقط (مقارنة سريعة)
  4. قِس: Core Web Vitals + وضوح الخدمات + قوة CTA + Trust signals
  5. اختبار الـ 10 ثوانٍ (Persona 4)
```

**جدول المقارنة:**
| المعيار | موقعك | المنافس A | المنافس B |
|---|---|---|---|
| 10-second clarity | | | |
| Trust signals | | | |
| CTA strength | | | |
| LCP | | | |
| Mobile UX | | | |

**الناتج الاستشاري:** هل موقعك بمستوى السوق الألماني؟ أين تتفوّق؟ أين تتأخّر؟
> لا حاجة لذكر أسماء المنافسين — المهم تحديد مستوى السوق والفجوة.

ثم ارجع لموقع العميل: `browser_navigate({ url: "[URL]" })`

---

## المرحلة 14: تحليل UX + تصنيف المشاكل

**6 ركائز:** Consistency | Accessibility | Responsiveness | Performance | Aesthetics | Interaction
**IxDF 7 عوامل (1-5):** Useful | Usable | Findable | Credible | Desirable | Accessible | Valuable

**تصنيف المشاكل:**
| 🔴 Critical | يمنع التواصل أو الاستخدام |
| 🟠 High | يقلل الثقة أو يفقد Lead |
| 🟡 Medium | تجربة سيئة لا توقف المستخدم |
| 🟢 Low | تحسينات تجميلية |

**Impact vs Effort Matrix:**
| التأثير \ الجهد | منخفض | عالي |
|---|---|---|
| **عالي** | ✅ Quick Win | 📋 Strategic |
| **منخفض** | 🕐 اختياري | ❌ تجاهل |

---

## المرحلة 15: نظام النقاط — 11 بُعداً

```
╔══════════════════════════════════════════════════════╗
║  SCORECARD — [اسم الموقع]                           ║
╠══════════════════════════════════════════════════════╣
║  UX Overall:        [XX]/100                        ║
║  Mobile (360-390):  [XX]/100                        ║
║  Desktop (1440):    [XX]/100                        ║
║  Ultrawide (3440):  [XX]/100                        ║
║  Conversion:        [XX]/100                        ║
║  Accessibility:     [XX]/100                        ║
║  Performance:       [XX]/100                        ║
║  Trust (German):    [XX]/100                        ║
║  Language Quality:  [XX]/100                        ║
║  SEO & Social:      [XX]/100                        ║
║  Security:          [XX]/100                        ║
╠══════════════════════════════════════════════════════╣
║  مقابل السوق (Benchmark): فوق / ضمن / تحت المتوسط   ║
╚══════════════════════════════════════════════════════╝
```

**حساب UX Overall:**
```
IxDF (35) → /40  +  6 ركائز (30) → /40
خصومات: Critical×8 + High×3 + Medium×1 (حد -20)
```
**التقدير:** A (85-100) | B (70-84) | C (55-69) | D (40-54) | F (0-39)

---

## المرحلة 16: التقرير النهائي

راجع [references/report-template.md] للقالب الكامل.

**هيكل التقرير:**
1. Scorecard (11 بُعداً) + Benchmark
2. الملخص التنفيذي (3 أسطر)
3. ملخص الأجهزة (8 أجهزة)
4. نتائج Customer Personas
5. Conversion Funnel Analysis
6. Competitor Benchmark
7. المشاكل: 🔴 Critical → 🟠 High → 🟡 Medium → 🟢 Low
8. German Trust & Legal
9. SEO + Social + Schema
10. Security & 404
11. Language Quality
12. نقاط IxDF و 6 ركائز
13. Impact vs Effort Matrix
14. Quick Wins
15. خارطة طريق الإصلاح
16. ما يعمل جيداً ✅

**نموذج كل مشكلة:**
```
### [XX] [عنوان المشكلة]
- المشكلة:  [وصف بلغة العميل]
- المكان:   [URL أو قسم]
- الجهاز:   [الجهاز/المقاس]
- الخطورة:  [🔴/🟠/🟡/🟢]
- لماذا يؤذي العميل: [التأثير على التحويل أو الثقة]
- الحل:     [خطوات محددة]
- الجهد:    [منخفض/متوسط/عالٍ] + [تقدير الوقت]
```