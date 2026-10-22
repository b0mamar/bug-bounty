> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/README|📁 03-coupons-referrals-and-rewards]]

---

# 🎫 إعادة استخدام وتطبيق الكوبون عدة مرات (Coupon Reapplication & Stacking)

> **المرحلة**: 05.3 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $3,000

---

## ⚡ تكنيكات اختبار الكوبونات

### 1. تطبيق الكوبون أكثر من مرة على نفس الطلب
أرسل طلب تطبيق الكوبون في Burp Repeater 5 مرات متتالية:
```http
POST /api/cart/apply-coupon HTTP/1.1
{"code": "SAVE20"}
```
إذا كان الكوبون يخصم 20%، هل أصبح الخصم 40% ثم 60% ثم 100%؟ (فشل في التحقق هل الكوبون مطبق مسبقاً في السلة).

### 2. دمج الكوبونات المتعارضة (Coupon Stacking)
- تطبيق كوبون مخصص للمستخدمين الجدد + كوبون تخفيض عام + كود ترويجي خاص بالموظفين في سلة واحدة، وتجاوز شرط منع الجمع بين العروض.
