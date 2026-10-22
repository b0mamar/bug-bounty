> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/03-websockets/README|📁 03-websockets]]

---

# 🎣 اختطاف جلسات الويب سوكيت عبر المواقع (CSWSH)

> **المرحلة**: 06.3 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ كيف تعمل ثغرة CSWSH؟
هي المقابل لثغرة CSRF ولكن في بروتوكول الويب سوكيت.
عندما يقوم المتصفح بطلب مصافحة الويب سوكيت:
```http
GET /chat/ws HTTP/1.1
Host: target.com
Upgrade: websocket
Connection: Upgrade
Origin: https://evil-attacker.com
Cookie: session=USER_SESSION
```
إذا قبل السيرفر المصافحة ولم يتحقق من رأس `Origin`:
- يستطيع المهاجم استضافة صفحة خبيثة تفتح اتصال ويب سوكيت بالهدف باستخدام كوكيز الضحية وتستمع لكل الرسائل الحية أو ترسل أوامر باسم الضحية!
