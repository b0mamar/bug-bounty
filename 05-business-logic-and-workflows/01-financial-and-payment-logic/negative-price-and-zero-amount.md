> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/01-financial-and-payment-logic/README|📁 01-financial-and-payment-logic]]

---

# 🏷️ التلاعب بالسعر، السعر السالب، والمبلغ الصفري (Price & Quantity Tampering)

> **المرحلة**: 05.1 | **الخطورة**: Critical | **متوسط المكافأة**: $2,000 - $8,000

---

## ⚡ فحص سريع في 60 ثانية (Burp Suite)
1. أضف منتجاً لسلة الشراء واضغط **الدفع (Checkout)**.
2. اعترض الطلب في Burp Repeater قبل الانتقال لبوابة الدفع:
```http
POST /api/cart/checkout HTTP/1.1
Host: target.com
Content-Type: application/json

{
  "product_id": 994,
  "quantity": 1,
  "price": 100.00
}
```
3. جرب هذه التعديلات:
   - **تعديل السعر**: غير `price` إلى `0.01` أو `0.00`.
   - **السعر السالب**: غير `price` إلى `-50.00`.
   - **الكمية السالبة**: أضف منتجاً بقيمة $100 وبكمية `1`، ومنتجاً رخيصاً بقيمة $10 وبكمية `-10` لتصبح الفاتورة سالبة أو صفرية!
   - **الفيض الحسابي (Integer Overflow)**: جرب كمية هائلة مثل `quantity: 2147483648`.
4. إذا تم توجيهك لبوابة الدفع بمبلغ $0 أو تم تأكيد الطلب فوراً، فلديك ثغرة حرجة (Critical)!
