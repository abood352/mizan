<div align="center">

# ميزان · Mizan

**Accounting system: invoicing, expenses, VAT return and customer statements**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/mizan) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Mizan screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**محاسبة وفوترة إلكترونية** · 2026

نموذج واجهة لنظام محاسبة وفوترة للمنشآت الصغيرة: تحرير الفاتورة بجانب معاينة ورقية حية، وملخص للتدفق النقدي، وحساب ضريبي ربعي من بيانات تجريبية يمكن مسحها والبدء بدفتر فارغ.

**المشكلة:** تتفرق الفواتير والمصروفات بين الجداول والأوراق، فيصعب معرفة المبالغ المتأخرة وتقدير الضريبة المستحقة في نهاية الربع.

**الحل:** دفتر واحد تُشتق منه كل الأرقام: إصدار الفاتورة يقفلها ويحدّث الملخص وأعمار الذمم والإقرار وكشف العميل مباشرة.

### أبرز المزايا

- محرر بنود مع معاينة حية بحجم A4 وتبديل بين الأسعار الشاملة وغير الشاملة للضريبة، وطباعة أو حفظ PDF
- إقفال الفاتورة بعد إصدارها وتصحيحها بإشعار دائن فقط
- جدول أعمار الذمم المدينة حسب العميل وجدول التدفق النقدي الشهري
- إقرار ضريبي ربعي محسوب من الفواتير والمصروفات
- كشف حساب لكل عميل برصيد متراكم وتسجيل للدفعات ونسخ نص تذكير

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
