> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/03-two-factor-auth/README|📁 03-two-factor-auth]]

---

# 🔄 التلاعب باستجابة السيرفر وتجاوز 2FA (Response Manipulation)

> **المرحلة**: 03.3 | **الخطورة**: Critical | **متوسط المكافأة**: $2,000 - $6,000

---

## ⚡ خطوات الاختبار في Burp Suite
1. أدخل كود 2FA عشوائي وخاطئ مثل `000000`.
2. في Burp Proxy، فعّل خيار اعتراض الاستجابة: **Do intercept -> Response to this request**.
3. استقبل رد السيرفر الأصلي (الذي يفيد بالفشل):
```json
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"success": false, "message": "Invalid 2FA code"}
```
4. قم بتعديل الاستجابة يدوياً قبل وصولها لمتصفحك:
```json
HTTP/1.1 200 OK
Content-Type: application/json

{"success": true, "message": "2FA Verified"}
```
5. اضغط **Forward**.
6. **إذا كان التطبيق يعتمد على الواجهة الأمامية (Frontend) فقط لتوجيهك للوحة التحكم، فستفتح لك لوحة التحكم فوراً متجاوزاً التحقق!**
