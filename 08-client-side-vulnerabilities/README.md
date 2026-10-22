# 💻 08 - مسار ثغرات جانب العميل (Client-Side Vulnerabilities)

> **المرحلة**: 08 في دورة حياة الـ Bug Bounty | **الهدف**: استهداف متصفح الضحية، تنفيذ أكواد جافاسكريبت خبيثة، اختطاف الجلسات، وسرقة البيانات عبر المتصفح.

---

## 🗺️ خارطة ثغرات جانب العميل

```mermaid
flowchart TD
    A["ثغرات جانب العميل (Client-Side)"] --> B["01. حقن النصوص البرمجية (XSS)"]
    A --> C["02. تزوير الطلبات وإعدادات CORS (CSRF & CORS)"]
    A --> D["03. إعادة التوجيه والواجهات (Open Redirect & Clickjacking)"]
```

---

## 📑 محتويات هذا المسار

### 1. [01-xss/](01-xss/) (Cross-Site Scripting)
- [منهجية اكتشاف XSS المنعكس (Reflected XSS)](01-xss/reflected-xss-methodology.md)
- [منهجية اكتشاف XSS المخزن (Stored XSS)](01-xss/stored-xss-methodology.md)
- [ثغرات DOM XSS ومصادر الإدخال ومصبات التنفيذ (Sources & Sinks)](01-xss/dom-xss-sources-and-sinks.md)
- [تجاوز الجدران النارية وفلاتر WAF وأقوى الحمولات](01-xss/waf-bypass-and-payloads.md)
- 📖 [الدليل الشامل الكامل لثغرات XSS (967 سطراً)](01-xss/xss-full-guide.md)
- 📖 [ترسانة حمولات XSS الشاملة وتجاوزات WAF (1,036 سطراً)](01-xss/xss-payloads-full.md)

### 2. [02-csrf-and-cors/](02-csrf-and-cors/) (CSRF & CORS)
- [تجاوز قيود SameSite وهجمات CSRF الحديثة](02-csrf-and-cors/samesite-and-csrf-bypasses.md)
- [استغلال إعدادات CORS الخاطئة وسرقة البيانات](02-csrf-and-cors/cors-null-and-subdomain-exploits.md)

### 3. [03-open-redirect-and-clickjacking/](03-open-redirect-and-clickjacking/) (Open Redirect & UI Redressing)
- [ثغرات إعادة التوجيه المفتوح ودمجها لسرقة توكنات OAuth](03-open-redirect-and-clickjacking/open-redirect-oauth-stealing.md)
- [اختطاف النقرات (Clickjacking) وكتابة صفحة الـ PoC](03-open-redirect-and-clickjacking/clickjacking-poc-framing.md)
