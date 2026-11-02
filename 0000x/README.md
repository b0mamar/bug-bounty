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

## 📂 الملفات داخل `0000x`

| المسار التنفيذي | متى تفتحه؟ | ماذا يغطي بالتسلسل؟ |
|---|---|---|
| **🧠 [[0000x/save\|🧠 save.md — الخلاصة الصافية: هذا فقط ما تحتاج حفظه في عقلك!]]** | **عندما تريد حفظ فكرة كل ثغرة وإشارتها البصرية بدون أي تعقيد أو Payloads!** | 8 جداول بصرية فقط: (ماذا ترى في الموقع؟ ⬅️ ما الفكرة في سطر واحد؟ ⬅️ أي ملف تفتحه لتنسخ الـ Payloads؟). |
| **🔍 [[0000x/save2\|🔍 save2.md — قاموس الثغرات الشامل: التعريف، أين تجدها، وبصمات الـ Request والـ Response!]]** | **عندما ترى طلباً في Burp Suite وتريد معرفة كل الثغرات الممكنة عليه حتى لا تفوتك أي ثغرة!** | يغطي جميع الـ 79 ثغرة بالترتيب: التعريف البرمجي الدقيق + أين تجدها + ماذا ترى في الـ Request والـ Response + مصفوفة مسح الطلبات. |
| **0. [[bugs0xs\|🐞 bugs0x.md — الفهرس الشامل لأسماء جميع الثغرات (79 ثغرة)]]** | عندما تريد حفظ أسماء كل الثغرات أو الوصول لأي ثغرة فوراً | جميع ثغرات المشروع (79 ثغرة ودليلاً) مقسمة حسب الفئات مع أسمائها بالإنجليزية والعربية وروابطها المباشرة. |
| **🌐 [[0000x/browser-internals-and-storage\|🌐 browser-internals-and-storage.md — تشريح المتصفح، التوكنات، الـ Local DB والـ Cache]]** | **عندما تريد فهم كيف يعمل المتصفح وأين يخزن التوكنات والبيانات المحلية!** | الفرق بين `?token=` و `#access_token=`، وأين تجد `Cookies` و `localStorage` و `sessionStorage` وقاعدة البيانات المحلية `IndexedDB` و `Cache Storage` في `F12`، وقانون `SOP` و `SameSite`. |
| **📡 [[0000x/http-requests-responses-and-headers\|📡 http-requests-responses-and-headers.md — المرجع الشامل للطلبات والاستجابات والترويسات]]** | **عندما تريد فهم كيف يعالج الـ Backend الترويسات المخصصة وكل حالات `Origin` و `Request/Response`!** | كيف يقرأ الـ Proxy والـ Backend الترويسات المخصصة (`X-Forwarded-*`, `X-Original-URL`, `Connection`)، وكل حالات ترويسات `Origin` و `Referer` و `Sec-Fetch-*` و `CORS` و `Cache` و `Content-Type`. |
| **🕵️‍♂️ [[0000x/ip-rotation-and-anti-ban-guide\|🕵️‍♂️ ip-rotation-and-anti-ban-guide.md — دليل المحترفين لتدوير الـ IP وتجنب الحظر]]** | **عندما يحظرك الـ API أو الـ WAF وتريد تغيير الـ IP مع كل طلب بدون قطع شبكتك!** | تدوير الـ IP تلقائياً عبر **AWS API Gateway (`IP Rotate` / `FireProx`)**، وعزل البروكسي بـ **Cloudflare WARP SOCKS5 (`127.0.0.1:40000`)**، وتجاوز بصمة **TLS JA3/JA4** (`-tlsi` / `curl_cffi`). |
| **⚡ [[0000x/recon-full-guide\|🚀 recon-full-guide.md — الاستطلاع الهجين الخفيف (Ars0n + NahamSec) وحاسبة الـ ROI]]** | **عندما تريد نتائج منصة Ars0n و NahamSec بدون Docker ثقيل يتعب جهازك!** | سكربت الـ Terminal الهجين الخفيف + سكربت Python (`roi_ranker.py`) الذي يحسب نقاط الـ ROI لأفضل النطاقات وأخطر الروابط ويخرج ملف JSON جاهز لتطبيق React. |
| **1. [[0000x/01-wildcard-hunting-playbook\|01-wildcard-hunting-playbook.md]]** | عندما يعطيك البرنامج `*.target.com` | من جمع النطاقات الفرعية وفحص المنافذ والـ Takeover، مروراً بفرز المواقع الحية، حتى فحص كل ثغرة في المشروع على النطاقات المكتشفة. |
| **2. [[0000x/02-single-domain-hunting-playbook\|02-single-domain-hunting-playbook.md]]** | عندما يعطيك البرنامج موقعاً واحداً مثل `app.target.com` | من الدقيقة الأولى في Firefox (`..;/` وكشف المحرك)، ثم الأرشيف والـ JS، ثم الدخول بـ Burp وفحص التسجيل والدخول والـ IDOR والمنطق والـ SSRF حتى آخر ثغرة. |
| **3. [[0000x/03-single-url-feature-playbook\|03-single-url-feature-playbook.md]]** | عندما تكون أمام رابط واحد محدد `https://target.com/page?id=1` | كيف تفكك هذا الرابط الواحد (المسار، المعاملات، الترويسات، الكاش، الـ DOM، وحقول الإدخال) وتختبر عليه كل ثغرات المشروع بالترتيب. |
| **4. [[0000x/04-api-url-hunting-playbook\|04-api-url-hunting-playbook.md]]** | عندما يكون الهدف `api.target.com` أو `/api/v1/*` أو `/graphql` | من اكتشاف المسارات المخفية والـ Swagger والـ Introspection، ثم فحص التوكنات و BOLA و BFLA و Mass Assignment و CSPT وحقن قواعد البيانات و XXE. |
| **5. [[01-reconnaissance/ars0n\|🔥 ars0n.md — الدليل الشامل لأداة Ars0n Framework v2]]** | عندما تريد قراءة مرجع أداة Ars0n الكاملة (50+ أداة + واجهة رسومية) | طريقة تثبيتها عبر Docker، ماذا تحتوي من أدوات، كيف ترتب لك الأهداف حسب الـ ROI Score، وماذا تفعل بمخرجاتها. |

