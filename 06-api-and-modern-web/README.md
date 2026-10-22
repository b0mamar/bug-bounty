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

### 1. [01-rest-api/](01-rest-api/) (واجهات REST وحقن البيانات)
- [المسارات المخفية وتغيير الإصدارات (/v1 vs /v2)](01-rest-api/hidden-routes-and-versioning.md)
- [حقن المعاملات والخصائص (Mass Assignment)](01-rest-api/mass-assignment-json-injection.md)
- [كشف البيانات الزائدة في الاستجابات (Excessive Data Exposure)](01-rest-api/excessive-data-exposure.md)
- [هجوم BOPLA المتكامل (الدمج بين حقن المعاملات وكشف البيانات)](01-rest-api/bopla-combined-testing.md)
- 📖 [الدليل الشامل الكامل لثغرات Mass Assignment و Data Exposure (569 سطراً)](01-rest-api/mass-assignment-full-guide.md)
- 📖 [ثغرات جلسات الـ API وإدارتها (472 سطراً)](01-rest-api/api-session-bugs.md)

### 2. [02-graphql/](02-graphql/) (أمان واستغلال GraphQL)
- [استخراج مخطط الـ GraphQL بالكامل (Introspection Query Leaks)](02-graphql/introspection-and-schema-leaks.md)
- [هجمات التجميع وتجاوز الصلاحيات (Batching Attacks)](02-graphql/batch-queries-auth-bypass.md)
- [حجب الخدمة بالاستعلامات المتداخلة (Circular Nested Query DoS)](02-graphql/nested-query-dos.md)

### 3. [03-websockets/](03-websockets/) (أمان قنوات الويب سوكيت)
- [اختطاف جلسات الويب سوكيت عبر المواقع (CSWSH)](03-websockets/cross-site-websocket-hijacking.md)
- [حقن الإطارات غير المصرح بها (Unauthenticated Frames Injection)](03-websockets/unauthenticated-frames-and-injection.md)
- 📖 [دليل ثغرات الويب سوكيت الكامل (247 سطراً)](03-websockets/websocket-bugs-full-guide.md)

### 4. [reference/](reference/) (شروحات المحادثات التأسيسية)
- [شرح تأسيس BOLA وطلبات HTTP (553 سطراً)](reference/chat-bola.md)
- [شرح تأسيس BFLA والصلاحيات الوظيفية (447 سطراً)](reference/chat-bfla.md)
- [شرح تأسيس Mass Assignment وطريقة التفكير (396 سطراً)](reference/chat-mass-assignment.md)
