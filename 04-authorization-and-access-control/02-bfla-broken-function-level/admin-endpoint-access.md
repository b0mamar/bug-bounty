> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/02-bfla-broken-function-level/README|📁 02-bfla-broken-function-level]]

---

# 🛡️ الوصول لنقاط الإدارة بتوكن مستخدم عادي (Admin Endpoint BFLA)

> **المرحلة**: 04.2 | **الخطورة**: Critical | **متوسط المكافأة**: $2,000 - $7,500

---

## ⚡ خطوات الاختبار في Burp Repeater
1. قم بطلب رابط إداري اكتشفته أثناء الاستطلاع أو في ملفات الجافاسكريبت:
```http
GET /api/v1/admin/users HTTP/1.1
Host: target.com
Authorization: Bearer NORMAL_USER_TOKEN
```
2. فحص الاستجابة:
   - هل أعاد السيرفر `200 OK` بقائمة المستخدمين؟
   - هل تم تنفيذ الأمر رغم أن التوكن لمستخدم عادي غير مسؤول؟

---

## 🎯 مسارات الإدارة الأكثر عرضة لـ BFLA:
- `/api/admin/export`
- `/api/v1/admin/system/logs`
- `/api/management/tenants`
- `/api/v2/config/settings`
- `/internal/admin/roles`
