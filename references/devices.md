# إعدادات الأجهزة — مرجع Professional Service UX Audit

## جدول الأجهزة الكامل (8 أجهزة)

| الجهاز | العرض | الارتفاع | الفئة | الأولوية |
|---|---|---|---|---|
| Samsung Fold مطوي | 280 | 653 | فولدابل مغلق | 1 — الحالة الأشد |
| Galaxy Z Fold 3 مفتوح | 717 | 953 | فولدابل مفتوح | 2 — منطقة الفجوة |
| Android Galaxy S22 | 360 | 780 | هاتف أندرويد | 3 — أندرويد |
| iPhone 14 Pro | 390 | 844 | هاتف حديث | 4 — الأكثر شيوعاً |
| iPad Pro 11" | 834 | 1194 | تابلت عمودي | 5 — تابلت |
| Desktop HD | 1440 | 900 | سطح المكتب | 6 — أساسي |
| Dual Monitor | 2560 | 1080 | شاشتان ملصوقتان | 7 — واسع |
| Ultrawide | 3440 | 1440 | شاشة فائقة العرض | 8 — أوسع حالة |

---

## استدعاء browser_resize

```javascript
// Samsung Fold مطوي — أضيق حالة
browser_resize({ width: 280, height: 653 })

// Galaxy Z Fold 3 مفتوح
browser_resize({ width: 717, height: 953 })

// Android Galaxy S22
browser_resize({ width: 360, height: 780 })

// iPhone 14 Pro
browser_resize({ width: 390, height: 844 })

// iPad Pro 11"
browser_resize({ width: 834, height: 1194 })

// Desktop HD
browser_resize({ width: 1440, height: 900 })

// Dual Monitor
browser_resize({ width: 2560, height: 1080 })

// Ultrawide
browser_resize({ width: 3440, height: 1440 })
```

---

## فحص خاص لكل جهاز

### Samsung Fold مطوي (280px) — الحالة الحرجة
**لماذا مهمة جداً:** أضيق viewport شائع في الأجهزة الحديثة. معظم المواقع لا تُختبر هنا.

**نقاط الفشل الشائعة:**
- نصوص تتداخل مع صور
- أزرار تتجاوز حدود الشاشة
- Navigation يكسر أو يختفي
- خطوط نصية ثابتة الحجم لا تنكمش
- عناصر fixed/absolute خارج الشاشة
- تمرير أفقي غير مقصود
- Padding/margin يختفي مسبباً ضغطاً على الحواف

**الحد الأدنى للقبول:** المحتوى الأساسي مرئي + لا overflow أفقي + يمكن الوصول للـ CTA.

---

### Galaxy Z Fold 3 مفتوح (717px) — منطقة الفجوة
**لماذا خاصة:** 717px يقع تحت Breakpoint الـ Tablet (768px) في معظم المواقع.

**تأثير الفجوة:** الموقع يُعرض كهاتف بعرض 717px بدلاً من تابلت — قد يبدو فارغاً أو ممتداً بشكل غريب.

**ما تفحصه:**
- هل layout الهاتف أم التابلت يُعرض؟
- هل المحتوى يستفيد من المساحة الإضافية؟
- هل الانتقال من 280 (مطوي) إلى 717 (مفتوح) طبيعي؟

---

### iPhone 14 Pro (390px) — الأكثر شيوعاً
**نقاط التركيز:**
- Hamburger menu يفتح/يغلق بشكل صحيح
- CTA الرئيسي فوق الطية (above the fold)
- النماذج واضحة — لوحة المفاتيح لا تخفي الحقل
- Sticky header لا يأخذ مساحة زائدة
- أهداف الضغط ≥ 44×44px

---

### Android Galaxy S22 (360px) — مقارنة الأندرويد
**ما يختلف عن iPhone:**
- Chrome browser vs Safari — عرض مختلف أحياناً
- عرض أضيق (360 vs 390)
- بعض CSS animations مختلفة الأداء

**فحص إضافي:**
```javascript
// فحص scroll behavior
browser_evaluate(`document.documentElement.style.scrollBehavior`)

// فحص position: fixed
browser_evaluate(`
  [...document.querySelectorAll('*')].filter(el => 
    getComputedStyle(el).position === 'fixed'
  ).length + ' عنصر fixed'
`)
```

---

### iPad Pro (834px)
**نقاط التركيز:**
- Grid layouts تتكيف (3 أعمدة → 2 أعمدة)
- Hamburger menu أو Full nav؟
- أهداف اللمس كافية
- الصور responsive بدون stretch

---

### Desktop HD (1440px) — المرجع الأساسي
**اختبر هنا أولاً كمرجع بصري:**
- الانطباع الأول والتسلسل البصري
- Hover states على الأزرار والروابط
- Footer كامل مع جميع الروابط
- Navigation bar كامل
- Trust signals وشهادات العملاء

---

### Dual Monitor (2560×1080) — شاشتان ملصوقتان

**ما يُفحص بشكل خاص:**

**مشاكل التصميم الشائعة:**
- المحتوى يتمدد للعرض الكامل (2560px) بدون `max-width`
- صور تتمدد وتفقد جودتها أو نسبة ضبطها
- خطوط النص تطول بشكل لا يُقرأ (> 80 حرف/سطر)
- فراغات بيضاء عملاقة على الجانبين بدون محتوى
- Hero section يفقد توازنه — نص في منتصف شاشة فارغة

**ما يجب التحقق منه:**
```javascript
// فحص max-width للـ container الرئيسي
browser_evaluate(`
  const main = document.querySelector('main, .container, [class*="wrapper"], [class*="content"]');
  if (!main) return 'لا يوجد container';
  const style = getComputedStyle(main);
  return 'max-width: ' + style.maxWidth + ' | width: ' + main.offsetWidth + 'px';
`)
```

**المعيار:** يجب أن يكون `max-width` محدداً (عادةً 1200-1400px) لمنع التمدد المفرط.

**هل الموقع يبدو محترفاً على الشاشات الواسعة؟**
- [ ] نعم — المحتوى محدود بـ max-width واضح
- [ ] لا — المحتوى يتمدد بشكل قبيح

---

### Ultrawide (3440×1440) — أقصى عرض

**تحدٍّ إضافي:** الارتفاع أيضاً أكبر — hero sections قد تبدو صغيرة جداً.

**نقاط الفشل المحتملة:**
```
- background-image: cover على Hero — هل تتمدد بجودة؟
- SVG illustrations — هل تبقى واضحة؟
- Fixed elements — هل تبقى في موضعها الصحيح؟
- Parallax effects — هل تبقى ضمن الحدود؟
- Video backgrounds — هل تُغطي الشاشة؟
```

**السؤال النهائي للشاشات الواسعة:**
"هل موقعي يبدو كموقع شركة ألمانية احترافية على شاشة مكتب كبيرة؟"

---

## نقاط التوقف (Breakpoints) المعيارية

```css
/* للمرجع عند تشخيص مشاكل التكيف */
Fold مطوي:  < 320px  (280px)
Mobile:     320px - 767px  (360, 375, 390)
Fold مفتوح: 717px  ← يقع هنا! تحت Tablet breakpoint
Tablet:     768px - 1023px  (834)
Desktop:    1024px - 1439px
HD Desktop: 1440px+
Wide:       1920px+
Ultrawide:  2560px+  (2560, 3440)
```

---

## ترتيب الاختبار الموصى به

```
1. Fold مطوي (280)  → الضغط الأقصى — تحدد الأخطاء الكبيرة
2. Fold مفتوح (717) → منطقة الفجوة
3. Android (360)     → هاتف صغير
4. iPhone (390)      → الهاتف الأكثر شيوعاً
5. iPad (834)        → التابلت
6. Desktop (1440)    → المرجع الكامل
7. Dual (2560)       → الشاشة العريضة
8. Ultrawide (3440)  → أقصى حالة
```
