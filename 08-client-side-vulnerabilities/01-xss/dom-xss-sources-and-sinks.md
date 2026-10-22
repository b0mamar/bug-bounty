> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[08-client-side-vulnerabilities/README|💻 ثغرات جانب العميل]] / [[08-client-side-vulnerabilities/01-xss/README|📁 01-xss]]

---

# 🔍 ثغرات DOM XSS ومصادر الإدخال ومصبات التنفيذ (DOM Sources & Sinks)

> **المرحلة**: 08.1 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $3,000

---

## ⚡ مصادر الإدخال (Sources):
- `location.search`
- `location.hash`
- `location.href`
- `document.referrer`
- `window.name`

---

## ⚡ مصبات التنفيذ الخطيرة (Sinks):
- `document.write(...)`
- `element.innerHTML = ...`
- `eval(...)`
- `setTimeout(...)` / `setInterval(...)`
- `location.href = ...`

---

## 🛠️ كيف تبحث عنها؟
افحص ملفات الجافاسكريبت للبحث عن كود يقرأ من الـ Hash وينقل المحتوى مباشرة إلى `innerHTML`:
```javascript
var hash = window.location.hash.substring(1);
document.getElementById("output").innerHTML = hash;
```
الاستغلال الفوري: افتح الرابط:
`https://target.com/page#<img src=x onerror=alert(1)>`
