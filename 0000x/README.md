> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[00-BUGS-MEMORIZATION-SHEET|🧠 ورقة الحفظ الذهنية]] / [[00-MASTER-CHECKLIST|⚡ قائمة 60 ثانية]]

---

# 🎯 0000x — مسارات الصيد التنفيذية من الصفر حتى آخر ثغرة (End-to-End Hunting Playbooks)

> **ما هو مجلد `0000x`؟**  
> بعد أن تدرس الثغرات وتحفظ أماكنها من [[00-BUGS-MEMORIZATION-SHEET|ورقة الحفظ الذهنية]]، هذا المجلد هو **نقطة انطلاقك الفعلية عند بدء الصيد الحقيقي**.  
> بدلاً من الحيرة "بماذا أبدأ؟ وماذا أفعل بعد ذلك؟"، اختر **نوع الهدف الذي أعطاك إياه البرنامج** من المسارات الأربعة في الأسفل، وامشِ معه خطوة بخطوة (**الخطوة 1 ⬅️ ثم الخطوة 2 ⬅️ إذا وجدت كذا افحص الثغرة الفلانية**) من لحظة إدخال الهدف حتى فحص آخر ثغرة في مشروعك!

---

## 🗺️ اختر نوع هدفك الآن وابدأ السير خطوة بخطوة:

```mermaid
flowchart TD
    Start["🚀 استلمت هدفاً جديداً في برنامج Bug Bounty"] --> Q{"ما هو شكل النطاق (Scope) المسموح؟"}
    
    Q -- "1️⃣ نطاق مفتوح بنجمة\n(*.target.com)" --> W["🌐 [[0000x/01-wildcard-hunting-playbook|01. مسار النطاق المفتوح (Wildcard Playbook)]]"]
    Q -- "2️⃣ موقع ويب كامل بنطاق واحد\n(target.com أو app.target.com)" --> D["🏢 [[0000x/02-single-domain-hunting-playbook|02. مسار النطاق الواحد (Single Domain Playbook)]]"]
    Q -- "3️⃣ رابط محدد أو وظيفة معينة\n(https://target.com/checkout)" --> U["🔗 [[0000x/03-single-url-feature-playbook|03. مسار الرابط المحدد (Single URL Playbook)]]"]
    Q -- "4️⃣ واجهة برمجية أو رابط API\n(api.target.com أو /api/v1/)" --> A["⚡ [[0000x/04-api-url-hunting-playbook|04. مسار واجهات الـ API (API URL Playbook)]]"]
```

---

## 📂 الملفات الأربعة داخل `0000x`

| المسار التنفيذي | متى تفتحه؟ | ماذا يغطي بالتسلسل؟ |
|---|---|---|
| **1. [[0000x/01-wildcard-hunting-playbook\|01-wildcard-hunting-playbook.md]]** | عندما يعطيك البرنامج `*.target.com` | من جمع النطاقات الفرعية وفحص المنافذ والـ Takeover، مروراً بفرز المواقع الحية، حتى فحص كل ثغرة في المشروع على النطاقات المكتشفة. |
| **2. [[0000x/02-single-domain-hunting-playbook\|02-single-domain-hunting-playbook.md]]** | عندما يعطيك البرنامج موقعاً واحداً مثل `app.target.com` | من الدقيقة الأولى في Firefox (`..;/` وكشف المحرك)، ثم الأرشيف والـ JS، ثم الدخول بـ Burp وفحص التسجيل والدخول والـ IDOR والمنطق والـ SSRF حتى آخر ثغرة. |
| **3. [[0000x/03-single-url-feature-playbook\|03-single-url-feature-playbook.md]]** | عندما تكون أمام رابط واحد محدد `https://target.com/page?id=1` | كيف تفكك هذا الرابط الواحد (المسار، المعاملات، الترويسات، الكاش، الـ DOM، وحقول الإدخال) وتختبر عليه كل ثغرات المشروع بالترتيب. |
| **4. [[0000x/04-api-url-hunting-playbook\|04-api-url-hunting-playbook.md]]** | عندما يكون الهدف `api.target.com` أو `/api/v1/*` أو `/graphql` | من اكتشاف المسارات المخفية والـ Swagger والـ Introspection، ثم فحص التوكنات و BOLA و BFLA و Mass Assignment و CSPT وحقن قواعد البيانات و XXE. |
