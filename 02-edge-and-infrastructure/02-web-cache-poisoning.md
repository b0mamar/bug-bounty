> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[02-edge-and-infrastructure/README|🌐 البنية التحتية والبروكسي]]

---

# 🧪 02 - تسميم الكاش (Web Cache Poisoning)

> **المرحلة**: 02.2 | **الخطورة**: High / Critical | **متوسط المكافأة**: \$2,000 - \$7,500

---

## ⚡ فحص سريع في 60 ثانية (Burp Repeater)
1. أضف ترويسة غير معتمدة في مفتاح الكاش (Unkeyed Header):
```http
GET /?cb=12345 HTTP/1.1
Host: target.com
X-Forwarded-Host: evil-attacker.com
```
2. تحقق هل الاستجابة تحتوي على `evil-attacker.com`؟ (مثلاً في رابط استدعاء سكربت جافاسكريبت).
3. تحقق من ترويسة الكاش في الاستجابة:
```http
X-Cache: hit
Age: 45
```
4. إذا تم تخزين الاستجابة، فإن أي زائر يطلب `/?cb=12345` سيتم تنفيذ كود الـ XSS عليه أو توجيهه لموقعك!

---

## 🎯 أشهر الترويسات غير المفتاحية (Unkeyed Inputs)
جرب إضافة هذه الترويسات مع قيمة من Burp Collaborator:
- `X-Forwarded-Host`
- `X-Host`
- `X-Original-URL`
- `X-Rewrite-URL`
- `X-Forwarded-Scheme: http` (لإجبار السيرفر على إعادة التوجيه لـ HTTPS مع كاش خبيث)
