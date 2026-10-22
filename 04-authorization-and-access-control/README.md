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

### 1. [01-idor-and-bola/](01-idor-and-bola/) (معرفات الكائنات غير الآمنة)
- [التلاعب بالمعرفات الرقمية والمسارات](01-idor-and-bola/path-and-numeric-id-tampering.md)
- [استخراج واستغلال معرّفات UUID / GUID](01-idor-and-bola/uuid-and-guid-leak-exploits.md)
- [التلاعب بطرق HTTP وتلويث المعاملات](01-idor-and-bola/method-swapping-and-pollution.md)
- 📖 [الدليل الشامل العملي لثغرات BOLA (387 سطراً)](01-idor-and-bola/bola-full-guide.md)

### 2. [02-bfla-broken-function-level/](02-bfla-broken-function-level/) (صلاحيات الدوال ومسارات الإدارة)
- [الوصول لنقاط الإدارة بتوكن مستخدم عادي](02-bfla-broken-function-level/admin-endpoint-access.md)
- [تجاوز الصلاحيات عبر تبديل الـ Verbs وترويسات التجاوز](02-bfla-broken-function-level/http-verb-and-header-override.md)
- 📖 [الدليل الشامل العملي لثغرات BFLA (362 سطراً)](02-bfla-broken-function-level/bfla-full-guide.md)

### 3. [03-privilege-escalation/](03-privilege-escalation/) (تصعيد الصلاحيات الكامل)
- [تصعيد الصلاحيات الرأسي (Vertical PrivEsc)](03-privilege-escalation/vertical-privilege-escalation.md)
- [تصعيد الصلاحيات الأفقي (Horizontal PrivEsc)](03-privilege-escalation/horizontal-privilege-escalation.md)
- [تصعيد الصلاحيات المؤسسي والسحابي (Cross-Tenant)](03-privilege-escalation/cross-tenant-cloud-privesc.md)
- 📖 [الدليل الشامل لسيناريوهات تصعيد الصلاحيات (568 سطراً)](03-privilege-escalation/prevesc-full-guide.md)
