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

### 1. [[08-client-side-vulnerabilities/01-xss/README|01-xss/]] (Cross-Site Scripting)
- [[08-client-side-vulnerabilities/01-xss/all-characters-filtering-test|🧪 اختبار فحص وتصفية جميع الرموز بضربة واحدة (All Characters Filtering Test)]]
- [[08-client-side-vulnerabilities/01-xss/input-filtering-and-escaping-verification|🔬 فحص واكتشاف فلترة وتشفير وتفادي المدخلات (Input Filtering, Encoding & Escaping Verification)]]
- [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|منهجية اكتشاف XSS المنعكس (Reflected XSS)]]
- [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|منهجية اكتشاف XSS المخزن (Stored XSS)]]
- [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|ثغرات DOM XSS ومصادر الإدخال ومصبات التنفيذ (Sources & Sinks)]]
- [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads|تجاوز الجدران النارية وفلاتر WAF وأقوى الحمولات]]
- 📖 [[08-client-side-vulnerabilities/01-xss/xss-full-guide|الدليل الشامل الكامل لثغرات XSS (967 سطراً)]]
- 📖 [[08-client-side-vulnerabilities/01-xss/xss-payloads-full|ترسانة حمولات XSS الشاملة وتجاوزات WAF (1,036 سطراً)]]

### 2. [[08-client-side-vulnerabilities/02-csrf-and-cors/README|02-csrf-and-cors/]] (CSRF & CORS)
- [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|تجاوز قيود SameSite وهجمات CSRF الحديثة]]
- [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال إعدادات CORS الخاطئة وسرقة البيانات]]

### 3. [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/README|03-open-redirect-and-clickjacking/]] (Open Redirect & UI Redressing)
- [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|ثغرات إعادة التوجيه المفتوح ودمجها لسرقة توكنات OAuth]]
- [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|اختطاف النقرات (Clickjacking) وكتابة صفحة الـ PoC]]

### 4. [[08-client-side-vulnerabilities/04-postmessage-and-dom/README|04-postmessage-and-dom/]] (Web Messaging & PostMessage)
- [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|استغلال ثغرات window.postMessage لسرقة التوكنات وتنفيذ DOM XSS]]
