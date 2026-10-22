> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/02-login-and-sessions/README|📁 02-login-and-sessions]]

---

# ⏳ عدم انتهاء الجلسة وتسجيل الخروج الناقص (Session Expiration Flaws)

> **المرحلة**: 03.2 | **الخطورة**: Medium | **متوسط المكافأة**: $300 - $1,500

---

## ⚡ خطوات الاختبار العملية
1. سجل دخولك وانسخ التوكن أو الكوكي الخاصة بك إلى Burp Repeater.
2. اضغط **تسجيل الخروج (Log Out)** من الموقع.
3. في Burp Repeater، أرسل طلباً لقراءة الملف الشخصي بالتوكن القديم:
```http
GET /api/user/profile HTTP/1.1
Authorization: Bearer OLD_TOKEN_HERE
```
4. **النتيجة الخطيرة**: إذا أعاد السيرفر `200 OK` وبيانات الحساب، فالسيرفر يقوم بحذف الكوكي من المتصفح فقط ولا يلغي صلاحيتها في قاعدة البيانات أو الكاش (Incomplete Logout)!
