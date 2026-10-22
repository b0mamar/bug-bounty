> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/01-rest-api/README|📁 01-rest-api]]

---

# 🎯 هجوم BOPLA المتكامل (الدمج بين الكشف والحقن)

> **المرحلة**: 06.1 | **الخطورة**: Critical | **متوسط المكافأة**: $2,500 - $7,000

---

## ⚡ سيناريو الهجوم خطوة بخطوة
1. **الخطوة 1 (Excessive Data)**: اطلب جلب بيانات المستخدم `GET /api/user/105`.
   - السيرفر يكشف حقلاً حساساً مثل `"is_verified": false, "organization_role": "member"`.
2. **الخطوة 2 (Mass Assignment)**: استخدم نفس أسماء الحقول التي اكتشفتها في الخطوة الأولى داخل طلب التحديث `PUT /api/user/105`:
```json
{
  "is_verified": true,
  "organization_role": "owner"
}
```
3. هذا الدمج يحول ثغرة معلومات متوسطة وثغرة حقن غير مؤكدة إلى ثغرة تحكم كامل حرجة (Critical)!
