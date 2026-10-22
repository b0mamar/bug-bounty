> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/README|📁 03-coupons-referrals-and-rewards]]

---

# 🎁 الإحالة الذاتية وتوليد نقاط لا نهائية (Self-Referral & Unlimited Rewards)

> **المرحلة**: 05.3 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $3,000

---

## ⚡ خطوات الاختبار
1. انسخ كود الإحالة الخاص بحسابك `USER_REF_102`.
2. في صفحة التسجيل أو استلام المكافأة، استخدم نفس الكود لحسابك أنت (`referral_code = YOUR_OWN_CODE`). هل تحصل على رصيد مكافأة لدعوة نفسك؟
3. **توليد حسابات وهمية آلية**:
   - إرسال 100 طلب تسجيل باستخدام Intruder مع نفس كود الإحالة وبدون بريد حقيقي مفعل.
   - هل يضاف لرصيد حسابك الأصلي $10 عن كل حساب وهمي؟
