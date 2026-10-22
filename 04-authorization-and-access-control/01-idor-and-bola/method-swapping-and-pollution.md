> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/01-idor-and-bola/README|📁 01-idor-and-bola]]

---

# 🔀 التلاعب بطرق HTTP وتلويث المعاملات (Method Swapping & Parameter Pollution)

> **المرحلة**: 04.1 | **الخطورة**: High | **متوسط المكافأة**: $1,000 - $3,500

---

## ⚡ 1. تبديل طرق HTTP (Method Swapping)
أحياناً يضع المطور حماية IDOR على طلبات `GET` فقط، أو يمنع التعديل عبر `PUT`:
- إذا كان `GET /api/users/102` محظوراً، جرب:
  - `POST /api/users/102`
  - `PUT /api/users/102`
  - `PATCH /api/users/102`
  - `OPTIONS /api/users/102`
  - إضافة ترويسة التجاوز: `X-HTTP-Method-Override: GET`

---

## ⚡ 2. تلويث المعاملات (HTTP Parameter Pollution - HPP)
إذا كان التطبيق يتحقق من أول معامل فقط ويقوم الـ Backend بقراءة المعامل الثاني:
```http
GET /api/invoices?id=MY_ID&id=VICTIM_ID HTTP/1.1
```
أو إرسال المعرف كمصفوفة في JSON:
```json
{
  "id": [MY_ID, VICTIM_ID]
}
```
في بعض الأنظمة، يتجاوز الفحص المعرف الأول ويطبق العملية على الثاني!
