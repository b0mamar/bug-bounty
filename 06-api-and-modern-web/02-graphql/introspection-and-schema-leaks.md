> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/02-graphql/README|📁 02-graphql]]

---

# 🗺️ استخراج مخطط الـ GraphQL بالكامل (GraphQL Introspection Leak)

> **المرحلة**: 06.2 | **الخطورة**: Medium / Information | **متوسط المكافأة**: $500 - $1,500

---

## ⚡ استعلام الفحص الذاتي السريع (Introspection Query)
أرسل هذا الطلب إلى نقطة `/graphql`:
```http
POST /graphql HTTP/1.1
Host: target.com
Content-Type: application/json

{"query": "{__schema{types{name,fields{name,args{name,type{name}}}}}}"}
```
- إذا عاد السيرفر بقائمة الجداول والحقول والاستعلامات، فقد حصلت على المخطط الكامل!
- قم بتحميل المخطط إلى إضافة **InQL** في Burp Suite أو موقع **GraphQL Voyager** لتوليد كل طلبات الـ Queries والـ Mutations المتاحة لاختبارها بحثاً عن BOLA و SQLi.
