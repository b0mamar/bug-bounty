> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/01-idor-and-bola/README|📁 01-idor-and-bola]]

---

# 🔢 التلاعب بالمعرفات الرقمية والمسارات (Numeric ID & Path Tampering)

> **المرحلة**: 04.1 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,000 - $4,000

---

## ⚡ فحص سريع في 60 ثانية (Burp Suite)
1. سجل دخولك بحسابين: **الحساب A (المهاجم)** و **الحساب B (الضحية)**.
2. بالحساب B، اطلب فاتورتك أو ملفك الشخصي:
```http
GET /api/v1/invoices/10052 HTTP/1.1
Authorization: Bearer TOKEN_B
```
3. الآن، استبدل التوكن بتوكن **الحساب A** (المهاجم) واترك نفس رقم الفاتورة `10052`:
```http
GET /api/v1/invoices/10052 HTTP/1.1
Authorization: Bearer TOKEN_A
```
4. **المؤشر القاطع**: إذا حصلت على استجابة `200 OK` ورأيت بيانات فاتورة الحساب B، فالثغرة مؤكدة (IDOR/BOLA)!

---

## 🛠️ ماذا تفعل إذا كان المعرف في الـ Body؟
في طلبات `POST` أو `PUT` أو `DELETE`:
```json
{
  "order_id": 10052,
  "action": "cancel"
}
```
قم بتغيير `order_id` إلى رقم طلب مستخدم آخر لإلغاء طلباته أو تعديل بياناته!
