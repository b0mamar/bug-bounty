> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/04-password-reset/README|📁 04-password-reset]]

---

# 🔍 تسريب وتوقع توكنات استعادة كلمة السر (Reset Token Leakage & Prediction)

> **المرحلة**: 03.4 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $4,000

---

## ⚡ أين تبحث عن التوكن المسرب؟

1. **في استجابة الـ API مباشرة**:
عند إرسال طلب `POST /forgot-password`، افحص الرد في Burp: هل يرجع السيرفر كائن JSON يحتوي على التوكن أو رابط الاستعادة؟
```json
{"status": "success", "reset_token": "abc123xyz"}
```
(هذا يحدث كثيراً عندما ينسى المبرمج كود الاختبار في الـ Backend!)

2. **التسريب عبر ترويسة Referer**:
عند الضغط على رابط الاستعادة في الإيميل والانتقال لصفحة الموقع، إذا كانت الصفحة تحتوي على روابط خارجية أو سكربتات تتبع (Google Analytics / Facebook Pixel)، فإن المتصفح يرسل الرابط كاملاً بما فيه التوكن داخل رأس `Referer` للجهات الخارجية!
