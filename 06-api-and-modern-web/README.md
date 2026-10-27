# 🚀 06 - مسار أمان واجهات الـ API والويب الحديث (API & Modern Web)

> **المرحلة**: 06 في دورة حياة الـ Bug Bounty | **الهدف**: استكشاف واستغلال واجهات الـ REST، شبكات GraphQL، وقنوات WebSockets الحية.

في تطبيقات الويب الحديثة، تعمل الواجهة الأمامية كقشرة خفيفة بينما تُدار كل الأسرار والصلاحيات عبر واجهات الـ API.

---

## 🗺️ خارطة استهداف واجهات الـ API

```mermaid
flowchart LR
    A["فحص واجهات الـ API"] --> B["01. واجهات REST (Mass Assignment & Leaks)"]
    A --> C["02. شبكات GraphQL (Introspection & Batching)"]
    A --> D["03. قنوات WebSockets (CSWSH & Frame Hijack)"]
```

---

## 📑 محتويات هذا المسار

### 1. [[06-api-and-modern-web/01-rest-api/README|01-rest-api/]] (واجهات REST وحقن البيانات)
- [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|المسارات المخفية وتغيير الإصدارات (/v1 vs /v2)]]
- [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|حقن المعاملات والخصائص (Mass Assignment)]]
- [[06-api-and-modern-web/01-rest-api/excessive-data-exposure|كشف البيانات الزائدة في الاستجابات (Excessive Data Exposure)]]
- [[06-api-and-modern-web/01-rest-api/bopla-combined-testing|هجوم BOPLA المتكامل (الدمج بين حقن المعاملات وكشف البيانات)]]
- [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|تخطي المسارات في سياق الـ API الخلفي والعميل (Secondary-Context Path Traversal & CSPT - API10)]]
- 📖 [[06-api-and-modern-web/01-rest-api/mass-assignment-full-guide|الدليل الشامل الكامل لثغرات Mass Assignment و Data Exposure (569 سطراً)]]
- 📖 [[06-api-and-modern-web/01-rest-api/api-session-bugs|ثغرات جلسات الـ API وإدارتها (472 سطراً)]]

### 2. [[06-api-and-modern-web/02-graphql/README|02-graphql/]] (أمان واستغلال GraphQL)
- [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|استخراج مخطط الـ GraphQL بالكامل (Introspection Query Leaks)]]
- [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass|هجمات التجميع وتجاوز الصلاحيات (Batching Attacks)]]
- [[06-api-and-modern-web/02-graphql/nested-query-dos|حجب الخدمة بالاستعلامات المتداخلة (Circular Nested Query DoS)]]

### 3. [[06-api-and-modern-web/03-websockets/README|03-websockets/]] (أمان قنوات الويب سوكيت)
- [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|اختطاف جلسات الويب سوكيت عبر المواقع (CSWSH)]]
- [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|حقن الإطارات غير المصرح بها (Unauthenticated Frames Injection)]]
- 📖 [[06-api-and-modern-web/03-websockets/websocket-bugs-full-guide|دليل ثغرات الويب سوكيت الكامل (247 سطراً)]]

### 4. [[06-api-and-modern-web/04-prototype-pollution/README|04-prototype-pollution/]] (تلويث النموذج الأولي)
- [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|الدليل الشامل لـ Prototype Pollution من DOM XSS حتى تنفيذ الأوامر RCE]]

### 5. [[06-api-and-modern-web/reference/README|reference/]] (شروحات المحادثات التأسيسية)
- [[06-api-and-modern-web/reference/chat-bola|شرح تأسيس BOLA وطلبات HTTP (553 سطراً)]]
- [[06-api-and-modern-web/reference/chat-bfla|شرح تأسيس BFLA والصلاحيات الوظيفية (447 سطراً)]]
- [[06-api-and-modern-web/reference/chat-mass-assignment|شرح تأسيس Mass Assignment وطريقة التفكير (396 سطراً)]]
