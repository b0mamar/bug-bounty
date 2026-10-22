# 🛡️ 04 - مسار التحكم بالوصول والصلاحيات (Authorization & Access Control)

> **المرحلة**: 04 في دورة حياة الـ Bug Bounty | **الهدف**: فحص حدود الصلاحيات، الوصول لبيانات المستخدمين الآخرين، وكسر العزل بين الأدوار والمؤسسات.

ثغرات التحكم بالوصول (Broken Access Control) تتصدر حالياً المركز الأول عالمياً في قائمة **OWASP Top 10** لأنها لا تحتاج لتقنيات معقدة بل تعتمد على فشل المطور في التحقق من هوية صاحب المورد قبل عرضه أو تعديله.

---

## 🗺️ شجرة قرار فحص الصلاحيات (Access Control Decision Tree)

```mermaid
flowchart TD
    A["الهدف: هل يحتوي الطلب على معرّف أو رابط إداري؟"] --> B{"نوع الطلب"}
    B -->|يحتوي على معرف ID / UUID| C["01. فحص BOLA / IDOR (الوصول الأفقي)"]
    B -->|رابط وظيفة إدارية /admin| D["02. فحص BFLA (الوصول الرأسي للوظائف)"]
    B -->|طلب تعديل ملف أو صلاحيات| E["03. فحص تصعيد الصلاحيات (Privilege Escalation)"]
```

---

## 📑 محتويات هذا المسار

### 1. [[04-authorization-and-access-control/01-idor-and-bola/README|01-idor-and-bola/]] (معرفات الكائنات غير الآمنة)
- [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|التلاعب بالمعرفات الرقمية والمسارات]]
- [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|استخراج واستغلال معرّفات UUID / GUID]]
- [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|التلاعب بطرق HTTP وتلويث المعاملات]]
- 📖 [[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide|الدليل الشامل العملي لثغرات BOLA (387 سطراً)]]

### 2. [[04-authorization-and-access-control/02-bfla-broken-function-level/README|02-bfla-broken-function-level/]] (صلاحيات الدوال ومسارات الإدارة)
- [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|الوصول لنقاط الإدارة بتوكن مستخدم عادي]]
- [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|تجاوز الصلاحيات عبر تبديل الـ Verbs وترويسات التجاوز]]
- 📖 [[04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide|الدليل الشامل العملي لثغرات BFLA (362 سطراً)]]

### 3. [[04-authorization-and-access-control/03-privilege-escalation/README|03-privilege-escalation/]] (تصعيد الصلاحيات الكامل)
- [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|تصعيد الصلاحيات الرأسي (Vertical PrivEsc)]]
- [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation|تصعيد الصلاحيات الأفقي (Horizontal PrivEsc)]]
- [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc|تصعيد الصلاحيات المؤسسي والسحابي (Cross-Tenant)]]
- 📖 [[04-authorization-and-access-control/03-privilege-escalation/prevesc-full-guide|الدليل الشامل لسيناريوهات تصعيد الصلاحيات (568 سطراً)]]
