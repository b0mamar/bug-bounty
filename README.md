# 🎯 ترسانة ومنهجية صيد الثغرات الاحترافية (Bug Bounty Operating System)

> **منهجية شاملة مستوحاة من أطر عمل Ars0n Security و ProjectDiscovery وممارسات كبار صائدي الثغرات.**
> منظمة بالكامل وفق **دورة حياة الهجوم الواقعية (01 إلى 09)** مع فهرس تفاعلي للوصول لأي ثغرة في أقل من 30 ثانية.

---

## ⚡ جدول البحث السريع في 30 ثانية (ماذا تفحص الآن في الموقع؟)

| ماذا ترى أمامك في الشاشة أو في Burp؟ | الثغرة المحتملة | اذهب فوراً إلى الملف المباشر | متوسط المكافأة |
|---|---|---|---|
| **صفحة تسجيل حساب جديد** | Mass Assignment / تجاوز التفعيل | [ثغرات التسجيل](03-authentication-workflow/01-registration/role-parameter-tampering.md) | \$1,500 - \$5,000 |
| **صفحة تسجيل الدخول** | Brute-force / قفل الحساب | [ثغرات الدخول وتجاوز الحظر](03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout.md) | \$500 - \$2,500 |
| **شاشة إدخال رمز التحقق (OTP / 2FA)** | Response Manipulation / تخمين | [تجاوز التحقق بخطوتين](03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation.md) | \$2,000 - \$6,000 |
| **رابط استعادة كلمة السر** | Host Header Poisoning / IDOR | [تسميم استعادة كلمة السر](03-authentication-workflow/04-password-reset/host-header-poisoning-reset.md) | \$1,500 - \$5,000 |
| **معرف رقمي أو UUID في الرابط (`/users/123`)** | BOLA / IDOR | [التلاعب بالمعرفات IDOR](04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering.md) | \$1,000 - \$4,000 |
| **رابط لوحة تحكم أو إدارة (`/admin`)** | BFLA / تصعيد صلاحيات | [الوصول لروابط الإدارة](04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access.md) | \$2,000 - \$7,500 |
| **تعديل الملف الشخصي (JSON Body)** | Mass Assignment / PrivEsc | [تصعيد الصلاحيات الرأسي](04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation.md) | \$1,500 - \$5,000 |
| **سلة الشراء وصفحة الدفع (Checkout)** | تلاعب بالسعر / تخطي الدفع | [السعر السالب وتخطي الدفع](05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount.md) | \$2,000 - \$8,000 |
| **خانة إدخال كود الخصم (Coupon)** | إعادة تطبيق الكوبون / سباق التزامن | [إعادة استخدام الكوبون](05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking.md) | \$750 - \$3,000 |
| **عملية سحب رصيد أو بطاقة هدية** | Single-Packet Race Condition | [سباق التزامن والصرف المزدوج](05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race.md) | \$2,000 - \$8,000 |
| **نقطة نهاية تقبل رابط خارجي (`url=`, `pdf=`)** | SSRF و Cloud Metadata | [استهداف الميتاداتا 169.254](07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254.md) | \$3,000 - \$15,000 |
| **معامل بحث أو فلترة يظهر خطأ SQL** | SQL Injection | [حقن قواعد البيانات SQLi](07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli.md) | \$2,500 - \$10,000 |
| **نموذج رفع صورة أو سيرة ذاتية (Upload)** | رفع شل RCE / SVG XSS | [تجاوز فلاتر رفع الملفات](07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses.md) | \$2,500 - \$10,000 |
| **نص ينعكس في الصفحة أو خانة تعليقات** | Reflected / Stored XSS | [منهجية اكتشاف XSS](08-client-side-vulnerabilities/01-xss/reflected-xss-methodology.md) | \$500 - \$4,000 |
| **نقطة نهاية `/graphql`** | تسريب المخطط / Batching | [استخراج مخطط الـ GraphQL](06-api-and-modern-web/02-graphql/introspection-and-schema-leaks.md) | \$500 - \$3,500 |
| **اتصال ويب سوكيت شات (`/ws`)** | CSWSH / حقن إطارات | [اختطاف جلسات الويب سوكيت](06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking.md) | \$1,500 - \$5,000 |
| **استجابة كاش تحتوي على `X-Cache: HIT`** | Web Cache Poisoning | [تسميم وخداع الكاش](02-edge-and-infrastructure/02-web-cache-poisoning.md) | \$2,000 - \$7,500 |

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

### 📋 [00-MASTER-CHECKLIST.md](00-MASTER-CHECKLIST.md)
> قائمة الفحص السريعة الموحدة لجميع الثغرات لاستخدامها مباشرة أثناء الفحص في Burp Suite.

---

### 🔭 [01-reconnaissance/](01-reconnaissance/)
1. [01. اكتشاف النطاق والأصول المؤسسية](01-reconnaissance/01-scope-and-asset-discovery.md)
2. [02. استخراج وتصفية النطاقات الفرعية](01-reconnaissance/02-subdomain-enumeration.md)
3. [03. فحص المنافذ والخدمات الحية](01-reconnaissance/03-port-scanning-and-probing.md)
4. [04. الزحف واستخراج الروابط والمسارات](01-reconnaissance/04-crawling-and-endpoint-discovery.md)
5. [05. تحليل ملفات JavaScript واكتشاف الأسرار](01-reconnaissance/05-javascript-secrets-and-apis.md)
6. [06. استخراج وتخمين الباراميترات المخفية](01-reconnaissance/06-parameter-and-content-fuzzing.md)
7. [⚡ سير عمل NahamSec و ProjectDiscovery من الفيديو](01-reconnaissance/nahamsec-recon.md)
8. [🚀 منهجية الاستطلاع المتكاملة وفق أفضل الممارسات الدائمة](01-reconnaissance/nahamsec-best-practice.md)
9. [🧭 خارطة ربط مخرجات الاستطلاع بالأقسام التسعة والأدوات المتقدمة](01-reconnaissance/nahamsec-recon-to-modules.md)

---

### 🌐 [02-edge-and-infrastructure/](02-edge-and-infrastructure/)
1. [01. ترويسات Hop-by-Hop والتلاعب بالبروكسي العكسي](02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers.md)
2. [02. تسميم الكاش (Web Cache Poisoning)](02-edge-and-infrastructure/02-web-cache-poisoning.md)
3. [03. خداع الكاش (Web Cache Deception)](02-edge-and-infrastructure/03-web-cache-deception.md)
4. [04. تهريب طلبات HTTP (HTTP Request Smuggling)](02-edge-and-infrastructure/04-http-request-smuggling.md)

---

### 🔐 [03-authentication-workflow/](03-authentication-workflow/)
- **ثغرات التسجيل**: [تلاعب المعاملات](03-authentication-workflow/01-registration/role-parameter-tampering.md) | [تجاوز التفعيل](03-authentication-workflow/01-registration/email-verification-bypass.md) | [الحسابات المكررة](03-authentication-workflow/01-registration/duplicate-account-tricks.md) | [اليونيكود](03-authentication-workflow/01-registration/unicode-and-mass-assignment.md) | [الدليل الشامل للتسجيل](03-authentication-workflow/01-registration/registration-full-guide.md)
- **الدخول والجلسات**: [تخمين كلمة السر](03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout.md) | [أمان الكوكيز وتثبيت الجلسة](03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation.md) | [انتهاء الجلسة](03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation.md) | [تجاوز Rate Limit](03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses.md)
- **التحقق بخطوتين (2FA)**: [تخمين الكود](03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce.md) | [التلاعب بالاستجابة](03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation.md) | [الانتقال المباشر](03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass.md) | [الدليل الشامل](03-authentication-workflow/03-two-factor-auth/2fa-full-guide.md)
- **استعادة كلمة المرور**: [تسميم Host](03-authentication-workflow/04-password-reset/host-header-poisoning-reset.md) | [IDOR في الاستعادة](03-authentication-workflow/04-password-reset/idor-on-reset-flow.md) | [تسريب التوكن](03-authentication-workflow/04-password-reset/token-leakage-and-prediction.md) | [تغيير كلمة المرور](03-authentication-workflow/04-password-reset/change-password-flaws.md)
- **الهوية الموحدة والتوكنات**: [OAuth و State](03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri.md) | [JWT Alg None](03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature.md) | [كسر JWT والتضارب](03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking.md) | [Refresh Tokens](03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs.md)

---

### 🛡️ [04-authorization-and-access-control/](04-authorization-and-access-control/)
- **IDOR / BOLA**: [المعرفات الرقمية والمسارات](04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering.md) | [استغلال معرّفات UUID](04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits.md) | [تبديل الطرق والتلويث](04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution.md) | [الدليل العملي لـ BOLA](04-authorization-and-access-control/01-idor-and-bola/bola-full-guide.md)
- **BFLA**: [الوصول لروابط الإدارة](04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access.md) | [تبديل الـ Verbs وترويسات التجاوز](04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override.md) | [الدليل العملي لـ BFLA](04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide.md)
- **تصعيد الصلاحيات**: [تصعيد الصلاحيات الرأسي](04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation.md) | [تصعيد الصلاحيات الأفقي](04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation.md) | [تصعيد الصلاحيات السحابي والمؤسسي](04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc.md) | [الدليل الكامل (568 سطراً)](04-authorization-and-access-control/03-privilege-escalation/prevesc-full-guide.md)

---

### 🧠 [05-business-logic-and-workflows/](05-business-logic-and-workflows/)
- **المالية والأسعار**: [السعر السالب والمبلغ الصفري](05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount.md) | [اختلاف العملات والتقريب](05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding.md) | [استرداد الأموال وتضخيم الرصيد](05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse.md)
- **تسلسل المراحل والحالات**: [تخطي خطوات الدفع](05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping.md) | [التلاعب بحالة الطلب](05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering.md) | [إعادة التنفيذ والتراجع](05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws.md)
- **الكوبونات والمكافآت**: [إعادة استخدام الكوبون](05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking.md) | [الإحالة الذاتية ونقاط لا نهائية](05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points.md) | [حدود برامج الولاء](05-business-logic-and-workflows/03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass.md)
- **سباق التزامن**: [هجوم الحزمة الواحدة HTTP/2](05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race.md) | [الصرف المزدوج لبطاقات الهدايا](05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend.md) | [تجاوز Rate Limit بالتوازي](05-business-logic-and-workflows/04-race-conditions-and-concurrency/concurrent-rate-limit-bypass.md)
- **المراجع الكاملة المحفوظة**: [دليل حالات الطلبات الشامل (1,137 سطراً)](05-business-logic-and-workflows/reference/status-checks-full-guide.md) | [دليل فحص الأسعار الشامل (973 سطراً)](05-business-logic-and-workflows/reference/price-bugs-full-guide.md) | [الحالات الإضافية (718 سطراً)](05-business-logic-and-workflows/reference/other-cases-full-guide.md)

---

### 🚀 [06-api-and-modern-web/](06-api-and-modern-web/)
- **REST APIs**: [المسارات المخفية وتغيير الإصدارات](06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning.md) | [حقن المعاملات Mass Assignment](06-api-and-modern-web/01-rest-api/mass-assignment-json-injection.md) | [كشف البيانات الزائدة Excessive Data](06-api-and-modern-web/01-rest-api/excessive-data-exposure.md) | [هجوم BOPLA المتكامل](06-api-and-modern-web/01-rest-api/bopla-combined-testing.md) | [الدليل الكامل (569 سطراً)](06-api-and-modern-web/01-rest-api/mass-assignment-full-guide.md)
- **GraphQL**: [استخراج المخطط Introspection](06-api-and-modern-web/02-graphql/introspection-and-schema-leaks.md) | [هجمات التجميع Batching](06-api-and-modern-web/02-graphql/batch-queries-auth-bypass.md) | [الاستعلامات الدائرية DoS](06-api-and-modern-web/02-graphql/nested-query-dos.md)
- **WebSockets**: [اختطاف جلسات CSWSH](06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking.md) | [حقن الإطارات غير المصرح بها](06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection.md) | [دليل الويب سوكيت الكامل](06-api-and-modern-web/03-websockets/websocket-bugs-full-guide.md)

---

### 🖥️ [07-server-side-vulnerabilities/](07-server-side-vulnerabilities/)
- **SSRF**: [استهداف ميتاداتا السحابة 169.254](07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254.md) | [تشفير الـ IP وتجاوز الفلاتر](07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding.md) | [Blind SSRF عبر Collaborator](07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator.md)
- **SQLi & NoSQLi**: [الحقن المباشر والقائم على الأخطاء](07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli.md) | [الحقن الأعمى والزمني](07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli.md) | [حقن مشغلات MongoDB NoSQL](07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection.md)
- **رفع الملفات وتخطي المسارات**: [تجاوز فلاتر الامتدادات و MIME](07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses.md) | [الملفات الهجينة و SVG XSS / XXE](07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss.md) | [تخطي المسارات LFI](07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi.md)
- **حقن الأوامر والقوالب**: [حقن أوامر النظام OS Command Injection](07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection.md) | [حقن محركات القوالب SSTI للوصول لـ RCE](07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig.md)

---

### 💻 [08-client-side-vulnerabilities/](08-client-side-vulnerabilities/)
- **XSS**: [Reflected XSS](08-client-side-vulnerabilities/01-xss/reflected-xss-methodology.md) | [Stored XSS](08-client-side-vulnerabilities/01-xss/stored-xss-methodology.md) | [DOM XSS Sources & Sinks](08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks.md) | [تجاوز الجدران النارية WAF](08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads.md) | [الدليل الشامل لـ XSS (967 سطراً)](08-client-side-vulnerabilities/01-xss/xss-full-guide.md) | [ترسانة الحمولات (1,036 سطراً)](08-client-side-vulnerabilities/01-xss/xss-payloads-full.md)
- **CSRF & CORS**: [تجاوز SameSite وهجمات CSRF](08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses.md) | [استغلال CORS وسرقة البيانات](08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits.md)
- **Open Redirect & UI**: [إعادة التوجيه وسرقة توكنات OAuth](08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing.md) | [اختطاف النقرات Clickjacking](08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing.md)

---

### 📝 [09-reporting-and-templates/](09-reporting-and-templates/)
1. [نماذج تقارير HackerOne و Bugcrowd الجاهزة](09-reporting-and-templates/01-hackerone-bugcrowd-templates.md)
2. [دليل تقييم درجات الـ CVSS والتفاوض على المكافأة](09-reporting-and-templates/02-cvss-scoring-and-severity-guide.md)
3. [القالب الموحد لإضافة ثغرة جديدة للمستودع](09-reporting-and-templates/03-new-bug-template.md)

---

## 🔒 سلامة البيانات (Data Preservation Guarantee)
تم حفظ جميع أبحاثك وملاحظاتك الأصلية (أكثر من 17,000 سطر) بنسبة 100%:
- نسخة احتياطية كاملة ومطابقة محفوظة في مجلد `_raw_notes_archive/`.
- جميع الأدلة الكاملة الأصلية موجودة داخل المجلدات المخصصة ومجلدات `reference/`.
