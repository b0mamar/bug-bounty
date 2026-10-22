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

### 1. [01-ssrf/](01-ssrf/) (تزوير طلبات جانب الخادم)
- [استهداف بيانات السحابة التعريفية (AWS/GCP/Azure Metadata)](01-ssrf/cloud-metadata-169-254.md)
- [تشفير عناوين الـ IP وتجاوز الفلاتر و DNS Rebinding](01-ssrf/ip-encoding-and-dns-rebinding.md)
- [كشف واستغلال الـ Blind SSRF عبر Burp Collaborator](01-ssrf/blind-ssrf-collaborator.md)

### 2. [02-sql-and-nosql-injection/](02-sql-and-nosql-injection/) (حقن قواعد البيانات)
- [الحقن المباشر والقائم على الأخطاء (Union & Error-Based SQLi)](02-sql-and-nosql-injection/union-and-error-based-sqli.md)
- [الحقن الأعمى والزمني (Blind & Time-Based SQLi)](02-sql-and-nosql-injection/blind-and-time-based-sqli.md)
- [حقن قواعد NoSQL ومشغلات JSON في MongoDB](02-sql-and-nosql-injection/nosql-json-operator-injection.md)

### 3. [03-file-upload-and-traversal/](03-file-upload-and-traversal/) (رفع الملفات والمسارات)
- [تجاوز فلاتر الامتدادات ونوع المحتوى (MIME & Extensions)](03-file-upload-and-traversal/extension-and-mime-bypasses.md)
- [الملفات الهجينة (Polyglots) وحقن SVG XSS / XXE](03-file-upload-and-traversal/polyglot-and-svg-xss.md)
- [تخطي المسارات وقراءة الملفات الحساسة (Path Traversal & LFI)](03-file-upload-and-traversal/path-traversal-and-lfi.md)

### 4. [04-command-injection-and-ssti/](04-command-injection-and-ssti/) (حقن الأوامر والقوالب)
- [حقن أوامر نظام التشغيل (OS Command Injection)](04-command-injection-and-ssti/os-command-injection.md)
- [حقن محركات القوالب والوصول لـ RCE (SSTI Jinja2 / Twig)](04-command-injection-and-ssti/template-injection-jinja-twig.md)
