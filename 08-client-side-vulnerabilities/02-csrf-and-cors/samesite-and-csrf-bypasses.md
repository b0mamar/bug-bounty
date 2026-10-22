# 🎯 تجاوز قيود SameSite وهجمات CSRF الحديثة

> **المرحلة**: 08.2 | **الخطورة**: Medium / High | **متوسط المكافأة**: $500 - $3,000

---

## ⚡ فحص سريع في 60 ثانية
1. افحص طلبات تغيير كلمة السر، البريد الإلكتروني، أو تحويل الأموال:
```http
POST /api/user/email HTTP/1.1
Host: target.com
Cookie: session=xyz

email=hacker@test.com
```
2. **هل يوجد توكن CSRF في الطلب؟**
   - إذا لم يكن هناك توكن `csrf_token`، فهل الكوكي تحتوي على `SameSite=Strict`؟
   - إذا كانت الكوكي بدون SameSite، فإن المتصفحات الحديثة تطبق `SameSite=Lax` تلقائياً.
3. **تجاوز Lax**: يسمح Lax بإرسال الكوكيز في طلبات الروابط العادية `GET`. إذا كان السيرفر يقبل تغيير الإيميل عبر طلب `GET /api/user/email?email=hacker@test.com`، فإن الـ CSRF تنجح بنسبة 100%!
