> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/02-login-and-sessions/README|📁 02-login-and-sessions]]

---

# 🍪 أمان الكوكيز وتثبيت الجلسة (Cookie Security & Session Fixation)

> **المرحلة**: 03.2 | **الخطورة**: Medium / High | **متوسط المكافأة**: $500 - $2,000

---

## ⚡ فحص خصائص الكوكي في ثوانٍ
في طلب تسجيل الدخول، افحص رأس `Set-Cookie`:
```http
Set-Cookie: session=xyz123; Secure; HttpOnly; SameSite=Strict
```
- إذا كان `HttpOnly` مفقوداً -> أي ثغرة XSS تسمح بسرقة الجلسة فوراً عبر `document.cookie`.
- إذا كان `Secure` مفقوداً -> الكوكي تنتقل عبر اتصالات غير مشفرة (HTTP).
- إذا كان `SameSite=None` بدون قيود -> التطبيق معرض لهجمات CSRF.

---

## 🎯 تثبيت الجلسة (Session Fixation)
1. افتح الموقع قبل تسجيل الدخول، وانسخ قيمة الكوكي الحالية `session=abc`.
2. سجل الدخول بحسابك.
3. افحص هل تغيرت قيمة `session`؟
4. إذا ظلت كما هي `session=abc`، فهذه ثغرة **Session Fixation**: يستطيع المهاجم إعطاء هذا المعرف للضحية ثم الانتظار حتى تسجل الضحية دخولها ليدخل وراءها بنفس المعرف!
