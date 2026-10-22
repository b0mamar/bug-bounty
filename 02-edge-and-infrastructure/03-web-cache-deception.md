> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[02-edge-and-infrastructure/README|🌐 البنية التحتية والبروكسي]]

---

# 🎭 03 - خداع الكاش (Web Cache Deception)

> **المرحلة**: 02.3 | **الخطورة**: High / Critical | **متوسط المكافأة**: \$1,500 - \$6,000

---

## ⚡ فحص سريع في 60 ثانية
1. سجل دخولك وافتح حسابك الشخصي: `https://target.com/account/settings`
2. أضف امتداد ملف ثابت (Static Extension) غير موجود إلى نهاية الرابط:
```http
GET /account/settings/test.css HTTP/1.1
Host: target.com
Cookie: session=ACTUAL_USER_COOKIE
```
3. افحص رد السيرفر:
   - هل السيرفر تجاهل `/test.css` وعرض بيانات حسابك الشخصية الحساسة؟
   - هل ترويسة الرد تحتوي على `Cache-Control: public, max-age=...` أو `X-Cache: HIT`؟
4. **الاستغلال**: أرسل هذا الرابط إلى الضحية. بمجرد أن يفتحه، يقوم الكاش بتخزين محتوى صفحة الضحية تحت رابط الـ CSS العام. يمكنك فتح نفس الرابط من متصفح بدون كوكيز وسرقة بيانات الضحية!
