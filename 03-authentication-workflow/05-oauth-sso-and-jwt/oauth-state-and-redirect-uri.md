> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/05-oauth-sso-and-jwt/README|📁 05-oauth-sso-and-jwt]]

---

# 🌐 ثغرات OAuth والتلاعب بـ State و Redirect URI

> **المرحلة**: 03.5 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $6,000

---

## ⚡ أهم الثغرات

### 1. فقدان أو عدم التحقق من معامل `state` (OAuth CSRF)
- إذا كان رابط تسجيل الدخول عبر Google/Github لا يحتوي على `state=` أو كان المعامل ثابتاً:
  - يستطيع المهاجم بدء عملية تسجيل الدخول، اعتراض كود المصادقة `code=`، ثم إرسال الرابط للضحية لربط حساب الضحية بحساب المهاجم (Account Hijacking).

### 2. التلاعب بعنوان إعادة التوجيه (`redirect_uri` Poisoning)
في الطلب الموجه لمزود الخدمة:
```http
GET /oauth/authorize?client_id=123&redirect_uri=https://target.com/callback&response_type=code
```
- جرب تغيير `redirect_uri` إلى نطاقك الخارجي أو استخدام Open Redirect:
  `redirect_uri=https://target.com/callback@evil.com`
  `redirect_uri=https://target.com/oauth/redirect?url=https://evil.com`
- إذا تم قبول العنوان، فسيتم إرسال كود تسجيل الدخول السري للضحية مباشرة إلى سيرفر المهاجم!
