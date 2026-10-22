# 🖥️ 07 - مسار ثغرات جانب الخادم (Server-Side Vulnerabilities)

> **المرحلة**: 07 في دورة حياة الـ Bug Bounty | **الهدف**: تنفيذ أوامر على الخادم (RCE)، سرقة مفاتيح السحابة (Cloud Metadata)، واختراق قواعد البيانات.

هذه الفئة تحتوي على أثقل الثغرات وزناً وأعلاها عائداً مادياً (Critical Severity).

---

## 🗺️ خارطة ثغرات جانب الخادم

```mermaid
flowchart TD
    A["ثغرات جانب الخادم (Server-Side)"] --> B["01. تزوير طلبات الخادم (SSRF)"]
    A --> C["02. حقن قواعد البيانات (SQLi & NoSQLi)"]
    A --> D["03. رفع الملفات والتخطي (File Upload & LFI)"]
    A --> E["04. حقن الأوامر والقوالب (Command Injection & SSTI)"]
```

---

## 📑 محتويات هذا المسار

### 1. [[07-server-side-vulnerabilities/01-ssrf/README|01-ssrf/]] (تزوير طلبات جانب الخادم)
- [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|استهداف بيانات السحابة التعريفية (AWS/GCP/Azure Metadata)]]
- [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|تشفير عناوين الـ IP وتجاوز الفلاتر و DNS Rebinding]]
- [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|كشف واستغلال الـ Blind SSRF عبر Burp Collaborator]]
- [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|ثغرات SSRF وسرقة الملفات عبر مولدات PDF والمتصفحات الخفية (Headless Chrome)]]

### 2. [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/README|02-sql-and-nosql-injection/]] (حقن قواعد البيانات)
- [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|الحقن المباشر والقائم على الأخطاء (Union & Error-Based SQLi)]]
- [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|الحقن الأعمى والزمني (Blind & Time-Based SQLi)]]
- [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|حقن قواعد NoSQL ومشغلات JSON في MongoDB]]

### 3. [[07-server-side-vulnerabilities/03-file-upload-and-traversal/README|03-file-upload-and-traversal/]] (رفع الملفات والمسارات)
- [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|تجاوز فلاتر الامتدادات ونوع المحتوى (MIME & Extensions)]]
- [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss|الملفات الهجينة (Polyglots) وحقن SVG XSS / XXE]]
- [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|تخطي المسارات وقراءة الملفات الحساسة (Path Traversal & LFI)]]

### 4. [[07-server-side-vulnerabilities/04-command-injection-and-ssti/README|04-command-injection-and-ssti/]] (حقن الأوامر والقوالب وتفكيك الكائنات)
- [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|حقن أوامر نظام التشغيل (OS Command Injection)]]
- [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|حقن محركات القوالب والوصول لـ RCE (SSTI Jinja2 / Twig)]]
- [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|ثغرة فك التسلسل غير الآمن (Insecure Deserialization to RCE)]]

### 5. [[07-server-side-vulnerabilities/05-xxe-injection/README|05-xxe-injection/]] (حقن الكيانات الخارجية)
- [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|الدليل الشامل لثغرة XXE في معالجات XML وملفات الأوفيس لسرقة الملفات والـ SSRF]]
