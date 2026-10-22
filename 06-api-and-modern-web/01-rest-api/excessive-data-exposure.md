> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/01-rest-api/README|📁 01-rest-api]]

---

# 👁️ كشف البيانات الزائدة في الاستجابات (Excessive Data Exposure)

> **المرحلة**: 06.1 | **الخطورة**: Medium / High | **متوسط المكافأة**: $500 - $2,500

---

## ⚡ ما الذي تبحث عنه في استجابات الـ API؟
يقوم السيرفر بجلب كائن المستخدم بالكامل من قاعدة البيانات وإرساله للمتصفح، معتمداً على أن الواجهة الأمامية (React/Vue) ستعرض الاسم فقط وتخفي الباقي!
افحص الاستجابة الخام في **Burp HTTP History**:
```json
{
  "id": 105,
  "name": "John Doe",
  "password_hash": "$2a$12$e8F...",
  "ssn": "123-45-6789",
  "reset_password_token": "secret_abc",
  "internal_notes": "VIP customer",
  "two_factor_secret": "JBSWY3DPEHPK3PXP"
}
```
إذا كانت الاستجابة تحتوي على أي بيانات حساسة لا تظهر في شاشة الموقع، فهذه ثغرة **Excessive Data Exposure**.
