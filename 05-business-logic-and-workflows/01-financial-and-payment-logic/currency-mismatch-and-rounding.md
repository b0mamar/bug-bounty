> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/01-financial-and-payment-logic/README|📁 01-financial-and-payment-logic]]

---

# 💱 اختلاف العملات وكسور التقريب (Currency Mismatch & Rounding Flaws)

> **المرحلة**: 05.1 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ 1. تبديل العملة في الطلب (Currency Switching)
- إذا كان سعر المنتج $100 دولار أمريكي (`USD`).
- اعترض طلب الدفع وغير العملة إلى عملة ذات قيمة منخفضة مثل الين الياباني أو الليرة:
```json
{
  "amount": 100,
  "currency": "JPY"
}
```
- إذا دفع السيرفر 100 ين (ما يعادل أقل من دولار واحد) وقبل العملية كشراء كامل، فقد نجح الهجوم!

---

## ⚡ 2. كسور التقريب (Rounding Errors)
- شراء كميات ضئيلة جداً مثل `quantity: 0.00001` أو تقسيم المبلغ بحيث يقرب الـ Backend الناتج إلى `0.00` ويعتبر المعاملة مجانية!
