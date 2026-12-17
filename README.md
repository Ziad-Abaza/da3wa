<div align="center">

# ي ✿ ي — Da3wa | دعوات زفاف يوسف ويمنى

**مجموعة تصاميم تفاعلية متكاملة لدعوات الزفاف بالعربية (HTML + FigCraft)**  
تجمع بين 7 ثيمات فنية متميزة مع بوابات افتتاحية متحركة، معرض صور وفيديو، عدّاد تنازلي، خريطة القاعة، ونموذج تأكيد الحضور (RSVP) عبر واتساب.

[![Designs](https://img.shields.io/badge/Designs-7%20Themes-C6A15B?style=flat-square)]()
[![Language](https://img.shields.io/badge/Language-Arabic%20RTL-10302D?style=flat-square)]()
[![Source](https://img.shields.io/badge/FigCraft-da3wa.figcraft-23403B?style=flat-square)]()

</div>

---

## هيكل المشروع (Project Structure)

```text
da3wa/
├── index.html                           # صفحة العرض الرئيسية لجميع التصاميم
├── README.md                            # توثيق المشروع
├── .gitignore
├── design/
│   └── da3wa.figcraft                   # ملف التصميم الرئيسي (10 صفحات + 7 شاشات كاملة بالصور والفيديو)
├── templates/
│   ├── 01-parchment-scroll.html         # لفافة الرق العتيق + الختم الشمعي
│   ├── 02-ivory-night-arch.html         # العاجي والأخضر الليلي + معرض الصور
│   ├── 03-ivory-curtain-reveal.html     # العاجي والأخضر الليلي + الستارة المتحركة
│   ├── 04-rose-lace-cards.html          # بطاقات الدانتيل الوردي
│   ├── 05-gate-envelope-lace.html       # البوابة والستارة والظرف التفاعلي
│   ├── 06-vintage-torn-paper.html       # الورق العتيق والأطراف المقطوعة
│   ├── 07-royal-night-gold.html         # الأخضر الليلي والذهبي الملكي
│   └── edges-preview.html               # معاينة الزخارف والحواف المقطوعة
└── assets/
    ├── images/
    │   ├── photo-1.jpg                  # الصورة الرئيسية
    │   ├── photo-2.jpg                  # لحظة الدبلة
    │   ├── photo-3.jpg                  # بداية جديدة
    │   └── photo-4.jpg                  # ليلة لا تُنسى
    └── video/
        └── couple-moments.mp4           # فيديو اللحظات المميزة
```

---

## التصاميم المتوفرة (Invitation Themes)

| # | التصميم | الملف | الطابع البصري ومعالجة الصور في FigCraft |
| :-: | :--- | :--- | :--- |
| 01 | **لفافة الرق العتيق** | [`01-parchment-scroll.html`](templates/01-parchment-scroll.html) | ورق رق كلاسيكي، صور بولارويد مائلة بفلتر `Warm Antique Sepia` + فيديو بولارويد |
| 02 | **العاجي والأخضر الليلي** | [`02-ivory-night-arch.html`](templates/02-ivory-night-arch.html) | قوس رئيسي + شبكة 3 أقواس ليلية بفلتر `Emerald & Gold Soft-Light` + قسم فيديو |
| 03 | **الأخضر الليلي والستارة** | [`03-ivory-curtain-reveal.html`](templates/03-ivory-curtain-reveal.html) | ستارة وبوابة افتتاحية، شبكة `2×2` عاجية بفلتر `Soft Ivory Film` + قوس فيديو |
| 04 | **الدانتيل الوردي** | [`04-rose-lace-cards.html`](templates/04-rose-lace-cards.html) | براويز بيضاوية (`Cameo Portraits`) بفلتر `Soft Dreamy Rose` + بطاقة فيديو مستديرة |
| 05 | **البوابة والستارة والظرف** | [`05-gate-envelope-lace.html`](templates/05-gate-envelope-lace.html) | تجربة فتح ظرف، 4 صور بولارويد تذكارية مائلة بفلتر `Warm Romantic Film` + فيديو |
| 06 | **الورق العتيق** | [`06-vintage-torn-paper.html`](templates/06-vintage-torn-paper.html) | ألبوم قصاصات (`Scrapbook`) وطوابع بريدية بفلتر `Classic Aged Sepia` + إطار فيديو |
| 07 | **الأخضر الليلي والذهبي** | [`07-royal-night-gold.html`](templates/07-royal-night-gold.html) | شبكة ملكية بإطارات ذهبية مزدوجة بفلتر `Moody Emerald & Gold` + إطار فيديو |

---

## المميزات (Features)

- **تصميم عربي متجاوب بالكامل (RTL):** خطوط عربية كلاسيكية (`Aref Ruqaa` و `Tajawal`) متوافقة مع الهواتف وسطح المكتب.
- **تجارب افتتاحية تفاعلية:** بوابات مقوّسة، أختام شمعية، ستائر متحركة، وظرف تفاعلي.
- **معرض صور وفيديو مخصص:** عارض صور مكبّر (`Lightbox`) في قوالب المعرض، ومعالجة لونية متناغمة لكل ثيم في `design/da3wa.figcraft`.
- **تأكيد الحضور (RSVP):** نموذج حضور متكامل مع إرسال فوري عبر واتساب أو نسخ الرسالة.

---

## طريقة التشغيل (Quick Start)

1. **معاينة القوالب عبر المتصفح:** افتح الملف [`index.html`](index.html) مباشرة في المتصفح للتنقل بين جميع التصاميم.
2. **تعديل التصميم المصدري:** افتح [`design/da3wa.figcraft`](design/da3wa.figcraft) في **FigCraft** لاستعراض الصفحات العشر (الأغلفة، المقدمات، الآيات، العد التنازلي، المعاد والمكان، المعرض، الزخارف، وشاشات التصاميم الكاملة).
