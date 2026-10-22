> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/03-websockets/README|📁 03-websockets]]

---

# 💬 حقن الإطارات غير المصرح بها (WebSocket Frame Injection)

> **المرحلة**: 06.3 | **الخطورة**: High | **متوسط المكافأة**: $1,000 - $4,000

---

## ⚡ اختبار الإطارات في Burp Suite
1. افتح تبويب **Proxy -> WebSockets history**.
2. اختر إطار محادثة أو طلب بيانات واضغط **Send to Repeater**.
3. جرب:
   - حقن أكواد XSS في محتوى الرسالة: `{"msg": "<img src=x onerror=alert(1)>"}`.
   - حقن SQLi في معاملات البحث: `{"search": "' OR 1=1--"}`.
   - تغيير معرف المرسل: تغيير `"sender_id": 105` إلى معرف الضحية لإرسال رسائل نيابة عنه.
