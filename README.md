# 🎯 ترسانة ومنهجية صيد الثغرات الاحترافية (Bug Bounty Operating System)

> **منهجية شاملة مستوحاة من أطر عمل Ars0n Security و ProjectDiscovery وممارسات كبار صائدي الثغرات.**
> منظمة بالكامل وفق **دورة حياة الهجوم الواقعية (01 إلى 09)** مع فهرس تفاعلي للوصول لأي ثغرة في أقل من 30 ثانية.

---

## ⚡ جدول البحث السريع في 30 ثانية (ماذا تفحص الآن في الموقع؟)

| ماذا ترى أمامك في الشاشة أو في Burp؟ | الثغرة المحتملة | اذهب فوراً إلى الملف المباشر | متوسط المكافأة |
|---|---|---|---|
| **صفحة تسجيل حساب جديد** | Mass Assignment / تجاوز التفعيل | [[03-authentication-workflow/01-registration/role-parameter-tampering|ثغرات التسجيل]] | \$1,500 - \$5,000 |
| **صفحة تسجيل الدخول** | Brute-force / قفل الحساب | [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|ثغرات الدخول وتجاوز الحظر]] | \$500 - \$2,500 |
| **شاشة إدخال رمز التحقق (OTP / 2FA)** | Response Manipulation / تخمين | [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|تجاوز التحقق بخطوتين]] | \$2,000 - \$6,000 |
| **رابط استعادة كلمة السر** | Host Header Poisoning / IDOR | [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم استعادة كلمة السر]] | \$1,500 - \$5,000 |
| **معرف رقمي أو UUID في الرابط (`/users/123`)** | BOLA / IDOR | [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|التلاعب بالمعرفات IDOR]] | \$1,000 - \$4,000 |
| **رابط لوحة تحكم أو إدارة (`/admin`)** | BFLA / تصعيد صلاحيات | [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|الوصول لروابط الإدارة]] | \$2,000 - \$7,500 |
| **تعديل الملف الشخصي (JSON Body)** | Mass Assignment / PrivEsc | [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|تصعيد الصلاحيات الرأسي]] | \$1,500 - \$5,000 |
| **سلة الشراء وصفحة الدفع (Checkout)** | تلاعب بالسعر / تخطي الدفع | [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|السعر السالب وتخطي الدفع]] | \$2,000 - \$8,000 |
| **خانة إدخال كود الخصم (Coupon)** | إعادة تطبيق الكوبون / سباق التزامن | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|إعادة استخدام الكوبون]] | \$750 - \$3,000 |
| **عملية سحب رصيد أو بطاقة هدية** | Single-Packet Race Condition | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|سباق التزامن والصرف المزدوج]] | \$2,000 - \$8,000 |
| **نقطة نهاية تقبل رابط خارجي (`url=`, `pdf=`)** | SSRF و Cloud Metadata | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|استهداف الميتاداتا 169.254]] | \$3,000 - \$15,000 |
| **معامل بحث أو فلترة يظهر خطأ SQL** | SQL Injection | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|حقن قواعد البيانات SQLi]] | \$2,500 - \$10,000 |
| **نموذج رفع صورة أو سيرة ذاتية (Upload)** | رفع شل RCE / SVG XSS | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|تجاوز فلاتر رفع الملفات]] | \$2,500 - \$10,000 |
| **نص ينعكس في الصفحة أو خانة تعليقات** | Reflected / Stored XSS | [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|منهجية اكتشاف XSS]] | \$500 - \$4,000 |
| **نقطة نهاية `/graphql`** | تسريب المخطط / Batching | [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|استخراج مخطط الـ GraphQL]] | \$500 - \$3,500 |
| **اتصال ويب سوكيت شات (`/ws`)** | CSWSH / حقن إطارات | [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|اختطاف جلسات الويب سوكيت]] | \$1,500 - \$5,000 |
| **استجابة كاش تحتوي على `X-Cache: HIT`** | Web Cache Poisoning | [[02-edge-and-infrastructure/02-web-cache-poisoning|تسميم وخداع الكاش]] | \$2,000 - \$7,500 |
| **معالجة XML أو استيراد ملف إكسل (.xlsx)** | XXE Injection و LFI | [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|ثغرات حقن الكيانات XXE]] | \$3,000 - \$12,000 |
| **توليد الفواتير PDF أو تصدير التقارير** | Headless Chrome SSRF & LFI | [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|سرقة الملفات عبر مولدات PDF]] | \$3,000 - \$15,000 |
| **توكنات Base64 تبدأ بـ rO0 أو Tzoy** | Insecure Deserialization RCE | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|فك التسلسل غير الآمن]] | \$3,000 - \$15,000 |
| **كائنات JSON متداخلة في NodeJS أو __proto__** | Prototype Pollution to RCE | [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|تلويث النموذج الأولي]] | \$2,000 - \$10,000 |
| **نطاق فرعي يظهر خطأ 404 أو NoSuchBucket** | Subdomain Takeover | [[02-edge-and-infrastructure/05-subdomain-takeover|الاستيلاء على النطاقات]] | \$1,000 - \$4,500 |
| **معامل رابط ينعكس في ترويسات الاستجابة** | CRLF Injection | [[02-edge-and-infrastructure/06-crlf-injection|حقن ترويسات الاستجابة]] | \$500 - \$3,000 |
| **برنامج بنطاق فردي محدد (Single Target / API)** | Single Target Deep Recon | [[01-reconnaissance/single-target-web-recon|استطلاع الهدف الفردي المتقدم]] | \$1,000 - \$10,000 |
| **استكشاف مسارات ومعاملات التطبيق أثناء التصفح** | Burp Suite Recon & Mapping | [[01-reconnaissance/burp-suite-recon-guide|استطلاع Burp Suite الشامل]] | الأساس لكل صيد |
| **فحص سريع من المتصفح وكشف محرك الموقع (`..;/`)** | Parser Logic & Engine LFI | [[01-reconnaissance/browser-engine-and-url-tricks|حيل المتصفح وخدعة ..;/ و LFI]] | \$1,500 - \$8,000 |
| **حائر من أين تبدأ أو كيف تستطلع لثغرة محددة؟** | Bug-First Recon & 4 Schools | [[01-reconnaissance/00-hunting-compass-and-approaches|بوصلة الصائد ومدارس الصيد الأربع]] | خارطة الطريق |

---

## 🗺️ خريطة دورة حياة الصيد الكاملة (The 9-Phase Hunting Lifecycle)

```mermaid
flowchart TD
    P1["01. الاستطلاع واكتشاف الأصول (Reconnaissance)"] --> P2["02. فحص البنية والكاش والبروكسي (Edge & Infrastructure)"]
    P2 --> P3["03. مسار المصادقة والجلسات (Authentication & Sessions)"]
    P3 --> P4["04. التحكم بالوصول والصلاحيات (Access Control & PrivEsc)"]
    P4 --> P5["05. منطق الأعمال وتدفق العمليات (Business Logic & Race Conditions)"]
    P5 --> P6["06. واجهات الـ API والويب الحديث (APIs, GraphQL, WebSockets)"]
    P6 --> P7["07. ثغرات جانب الخادم (SSRF, SQLi, File Upload, RCE)"]
    P7 --> P8["08. ثغرات جانب العميل (XSS, CSRF, CORS, Open Redirect)"]
    P8 --> P9["09. التوثيق وكتابة التقارير (Reporting & CVSS)"]
```

---

## 🗂️ الفهرس الكامل للمستودع

### 🎯 [[0000x/README|0000x/]] — مسارات الصيد التنفيذية من الصفر حتى آخر ثغرة (End-to-End Hunting Playbooks)
- 🧠 [[0000x/save|🧠 save — الخلاصة الصافية: هذا فقط ما تحتاج حفظه في عقلك! (المشهد في الموقع ⬅️ الفكرة في سطر واحد ⬅️ رابط الملف)]]
- 🔍 [[0000x/save2|🔍 save2 — قاموس الثغرات الشامل: التعريف البرمجي، أين تجدها، وبصمات الـ Request والـ Response لجميع الـ 79 ثغرة]]
0. [[bugs0xs|🐞 bugs0x — الفهرس الشامل لأسماء وروابط جميع ثغرات المشروع (79 ثغرة ودليلاً للحفظ السريع)]]
- 🌐 [[0000x/browser-internals-and-storage|🌐 browser-internals-and-storage — تشريح المتصفح الشامل: رحلة التوكن في الرابط، LocalStorage، قاعدة البيانات المحلية IndexedDB، الـ Cache، وقانون SOP]]
- 📡 [[0000x/http-requests-responses-and-headers|📡 http-requests-responses-and-headers — المرجع الشامل للطلبات والاستجابات: كيف يعالج الـ Backend الترويسات المخصصة؟ وكل حالات Origin و CORS و Cache]]
- 🕵️‍♂️ [[0000x/ip-rotation-and-anti-ban-guide|🕵️‍♂️ ip-rotation-and-anti-ban-guide — دليل المحترفين لتدوير الـ IP وتجنب الحظر (AWS API Gateway IP Rotate، بروكسي SOCKS5 المعزول، وتجاوز بصمة TLS JA3/JA4)]]
- ⚡ [[0000x/recon-full-guide|🚀 recon-full-guide — الدليل الشامل للاستطلاع الهجين الخفيف (Ars0n + NahamSec) + سكربت حاسبة الـ ROI وترتيب الروابط]]
1. [[0000x/01-wildcard-hunting-playbook|🌐 01. مسار الصيد الكامل لنطاق مفتوح (*.target.com Wildcard Playbook)]]
2. [[0000x/02-single-domain-hunting-playbook|🏢 02. مسار الصيد الكامل لنطاق موقع واحد (target.com Single Domain Playbook)]]
3. [[0000x/03-single-url-feature-playbook|🔗 03. مسار الصيد الكامل لرابط محدد أو صفحة واحدة (Single URL Playbook)]]
4. [[0000x/04-api-url-hunting-playbook|⚡ 04. مسار الصيد الكامل لواجهات وروابط الـ API (API URL Playbook)]]

---

### 🧠 [[00-BUGS-MEMORIZATION-SHEET|00-BUGS-MEMORIZATION-SHEET.md]] (ورقة الحفظ والمذاكرة الذهنية الشاملة)
> بطاقات الحفظ الذهنية لجميع الثغرات وأماكن تواجدها + مطابقة 100% لـ **OWASP Web Top 10** و **OWASP API Top 10**.

### 📋 [[00-MASTER-CHECKLIST|00-MASTER-CHECKLIST.md]]
> قائمة الفحص السريعة الموحدة لجميع الثغرات لاستخدامها مباشرة أثناء الفحص في Burp Suite.

---

### 🔭 [[01-reconnaissance/README|01-reconnaissance/]]
0. [[01-reconnaissance/00-hunting-compass-and-approaches|🧭 بوصلة الصائد الشاملة: من أين تبدأ؟ ومدارس الصيد الأربع + الاستطلاع الموجه بالثغرة]]
1. [[01-reconnaissance/ars0n|🔥 الدليل الشامل لأداة ومنصة Ars0n Framework v2 (التثبيت، الـ 50+ أداة، ومخرجات الـ ROI)]]
2. [[01-reconnaissance/browser-engine-and-url-tricks|🦊 كورس الصيد السريع من المتصفح: كشف محرك الموقع، خدعة ..;/، واكتشاف LFI بدون أدوات]]
2. [[01-reconnaissance/01-scope-and-asset-discovery|01. اكتشاف النطاق والأصول المؤسسية]]
3. [[01-reconnaissance/02-subdomain-enumeration|02. استخراج وتصفية النطاقات الفرعية]]
4. [[01-reconnaissance/03-port-scanning-and-probing|03. فحص المنافذ والخدمات الحية]]
5. [[01-reconnaissance/04-crawling-and-endpoint-discovery|04. الزحف واستخراج الروابط والمسارات]]
6. [[01-reconnaissance/05-javascript-secrets-and-apis|05. تحليل ملفات JavaScript واكتشاف الأسرار]]
7. [[01-reconnaissance/06-parameter-and-content-fuzzing|06. استخراج وتخمين الباراميترات المخفية]]
8. [[01-reconnaissance/nahamsec-recon|⚡ سير عمل NahamSec و ProjectDiscovery من الفيديو]]
9. [[01-reconnaissance/nahamsec-best-practice|🚀 منهجية الاستطلاع المتكاملة وفق أفضل الممارسات الدائمة]]
10. [[01-reconnaissance/nahamsec-recon-to-modules|🧭 خارطة ربط مخرجات الاستطلاع بالأقسام التسعة والأدوات المتقدمة]]
11. [[01-reconnaissance/single-target-web-recon|🎯 منهجية استطلاع الهدف الفردي ونطاق الويب المحدود (Single Target Web Recon)]]
12. [[01-reconnaissance/burp-suite-recon-guide|🛡️ منهجية الاستطلاع الشامل داخل Burp Suite (Burp Recon Master)]]

---

### 🌐 [[02-edge-and-infrastructure/README|02-edge-and-infrastructure/]]
1. [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01. ترويسات Hop-by-Hop والتلاعب بالبروكسي العكسي]]
2. [[02-edge-and-infrastructure/02-web-cache-poisoning|02. تسميم الكاش (Web Cache Poisoning)]]
3. [[02-edge-and-infrastructure/03-web-cache-deception|03. خداع الكاش (Web Cache Deception)]]
4. [[02-edge-and-infrastructure/04-http-request-smuggling|04. تهريب طلبات HTTP (HTTP Request Smuggling)]]
5. [[02-edge-and-infrastructure/05-subdomain-takeover|05. الاستيلاء على النطاقات الفرعية (Subdomain Takeover)]]
6. [[02-edge-and-infrastructure/06-crlf-injection|06. حقن سطر جديد وتسميم الاستجابة (CRLF Injection / HTTP Response Splitting)]]

---

### 🔐 [[03-authentication-workflow/README|03-authentication-workflow/]]
- **ثغرات التسجيل**: [[03-authentication-workflow/01-registration/role-parameter-tampering|تلاعب المعاملات]] | [[03-authentication-workflow/01-registration/email-verification-bypass|تجاوز التفعيل]] | [[03-authentication-workflow/01-registration/duplicate-account-tricks|الحسابات المكررة]] | [[03-authentication-workflow/01-registration/unicode-and-mass-assignment|اليونيكود]] | [[03-authentication-workflow/01-registration/registration-full-guide|الدليل الشامل للتسجيل]]
- **الدخول والجلسات**: [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|تخمين كلمة السر]] | [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation|أمان الكوكيز وتثبيت الجلسة]] | [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation|انتهاء الجلسة]] | [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|تجاوز Rate Limit]]
- **التحقق بخطوتين (2FA)**: [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce|تخمين الكود]] | [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|التلاعب بالاستجابة]] | [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass|الانتقال المباشر]] | [[03-authentication-workflow/03-two-factor-auth/2fa-full-guide|الدليل الشامل]]
- **استعادة كلمة المرور**: [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم Host]] | [[03-authentication-workflow/04-password-reset/idor-on-reset-flow|IDOR في الاستعادة]] | [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|تسريب التوكن]] | [[03-authentication-workflow/04-password-reset/change-password-flaws|تغيير كلمة المرور]]
- **الهوية الموحدة والتوكنات**: [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|OAuth و State]] | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|JWT Alg None]] | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|كسر JWT والتضارب]] | [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|Refresh Tokens]]

---

### 🛡️ [[04-authorization-and-access-control/README|04-authorization-and-access-control/]]
- **IDOR / BOLA**: [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|المعرفات الرقمية والمسارات]] | [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|استغلال معرّفات UUID]] | [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|تبديل الطرق والتلويث]] | [[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide|الدليل العملي لـ BOLA]]
- **BFLA**: [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|الوصول لروابط الإدارة]] | [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|تبديل الـ Verbs وترويسات التجاوز]] | [[04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide|الدليل العملي لـ BFLA]]
- **تصعيد الصلاحيات**: [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|تصعيد الصلاحيات الرأسي]] | [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation|تصعيد الصلاحيات الأفقي]] | [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc|تصعيد الصلاحيات السحابي والمؤسسي]] | [[04-authorization-and-access-control/03-privilege-escalation/prevesc-full-guide|الدليل الكامل (568 سطراً)]]

---

### 🧠 [[05-business-logic-and-workflows/README|05-business-logic-and-workflows/]]
- **المالية والأسعار**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|السعر السالب والمبلغ الصفري]] | [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding|اختلاف العملات والتقريب]] | [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse|استرداد الأموال وتضخيم الرصيد]]
- **تسلسل المراحل والحالات**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping|تخطي خطوات الدفع]] | [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering|التلاعب بحالة الطلب]] | [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws|إعادة التنفيذ والتراجع]]
- **الكوبونات والمكافآت**: [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|إعادة استخدام الكوبون]] | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points|الإحالة الذاتية ونقاط لا نهائية]] | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass|حدود برامج الولاء]]
- **سباق التزامن**: [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|هجوم الحزمة الواحدة HTTP/2]] | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend|الصرف المزدوج لبطاقات الهدايا]] | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/concurrent-rate-limit-bypass|تجاوز Rate Limit بالتوازي]]
- **المراجع الكاملة المحفوظة**: [[05-business-logic-and-workflows/reference/status-checks-full-guide|دليل حالات الطلبات الشامل (1,137 سطراً)]] | [[05-business-logic-and-workflows/reference/price-bugs-full-guide|دليل فحص الأسعار الشامل (973 سطراً)]] | [[05-business-logic-and-workflows/reference/other-cases-full-guide|الحالات الإضافية (718 سطراً)]]

---

### 🚀 [[06-api-and-modern-web/README|06-api-and-modern-web/]]
- **REST APIs**: [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|المسارات المخفية وتغيير الإصدارات]] | [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|حقن المعاملات Mass Assignment]] | [[06-api-and-modern-web/01-rest-api/excessive-data-exposure|كشف البيانات الزائدة Excessive Data]] | [[06-api-and-modern-web/01-rest-api/bopla-combined-testing|هجوم BOPLA المتكامل]] | [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|تخطي مسارات الـ API و CSPT (API10)]] | [[06-api-and-modern-web/01-rest-api/mass-assignment-full-guide|الدليل الكامل (569 سطراً)]]
- **GraphQL**: [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|استخراج المخطط Introspection]] | [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass|هجمات التجميع Batching]] | [[06-api-and-modern-web/02-graphql/nested-query-dos|الاستعلامات الدائرية DoS]]
- **WebSockets**: [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|اختطاف جلسات CSWSH]] | [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|حقن الإطارات غير المصرح بها]] | [[06-api-and-modern-web/03-websockets/websocket-bugs-full-guide|دليل الويب سوكيت الكامل]]
- **تسميم النماذج الأولية**: [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|تلويث الـ Prototype والتصعيد لـ RCE (Prototype Pollution)]]

---

### 🖥️ [[07-server-side-vulnerabilities/README|07-server-side-vulnerabilities/]]
- **SSRF**: [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|استهداف ميتاداتا السحابة 169.254]] | [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|تشفير الـ IP وتجاوز الفلاتر]] | [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|Blind SSRF عبر Collaborator]] | [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|استهداف مولدات PDF ومتصفح Headless Chrome]]
- **SQLi & NoSQLi**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|الحقن المباشر والقائم على الأخطاء]] | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|الحقن الأعمى والزمني]] | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|حقن مشغلات MongoDB NoSQL]]
- **رفع الملفات وتخطي المسارات**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|تجاوز فلاتر الامتدادات و MIME]] | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss|الملفات الهجينة و SVG XSS / XXE]] | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|تخطي المسارات LFI]]
- **حقن الأوامر والقوالب وإلغاء التسلسل**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|حقن أوامر النظام OS Command Injection]] | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|حقن محركات القوالب SSTI للوصول لـ RCE]] | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|إلغاء التسلسل غير الآمن (Insecure Deserialization)]]
- **حقن الكيانات الخارجية XXE**: [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|حقن كيانات XML وقراءة الملفات الحساسة (XXE Injection)]]

---

### 💻 [[08-client-side-vulnerabilities/README|08-client-side-vulnerabilities/]]
- **XSS**: [[08-client-side-vulnerabilities/01-xss/all-characters-filtering-test|فحص جميع الرموز بضربة واحدة]] | [[08-client-side-vulnerabilities/01-xss/input-filtering-and-escaping-verification|فحص الفلترة والتشفير]] | [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|Reflected XSS]] | [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|Stored XSS]] | [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|DOM XSS Sources & Sinks]] | [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads|تجاوز الجدران النارية WAF]] | [[08-client-side-vulnerabilities/01-xss/xss-full-guide|الدليل الشامل لـ XSS (967 سطراً)]] | [[08-client-side-vulnerabilities/01-xss/xss-payloads-full|ترسانة الحمولات (1,036 سطراً)]]
- **CSRF & CORS**: [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|تجاوز SameSite وهجمات CSRF]] | [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال CORS وسرقة البيانات]]
- **Open Redirect & UI**: [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|إعادة التوجيه وسرقة توكنات OAuth]] | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|اختطاف النقرات Clickjacking]]
- **Web Messaging & DOM**: [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|ثغرات window.postMessage وسرقة التوكنات]]

---

### 📝 [[09-reporting-and-templates/README|09-reporting-and-templates/]]
1. [[09-reporting-and-templates/01-hackerone-bugcrowd-templates|نماذج تقارير HackerOne و Bugcrowd الجاهزة]]
2. [[09-reporting-and-templates/02-cvss-scoring-and-severity-guide|دليل تقييم درجات الـ CVSS والتفاوض على المكافأة]]
3. [[09-reporting-and-templates/03-new-bug-template|القالب الموحد لإضافة ثغرة جديدة للمستودع]]

---

## 🔒 سلامة البيانات (Data Preservation Guarantee)
تم حفظ جميع أبحاثك وملاحظاتك الأصلية (أكثر من 17,000 سطر) بنسبة 100%:
- نسخة احتياطية كاملة ومطابقة محفوظة في مجلد `_raw_notes_archive/`.
- جميع الأدلة الكاملة الأصلية موجودة داخل المجلدات المخصصة ومجلدات `reference/`.
