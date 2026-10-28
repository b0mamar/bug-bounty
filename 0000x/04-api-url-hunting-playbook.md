> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x مسارات الصيد]] / [[0000x/04-api-url-hunting-playbook|⚡ 04. مسار واجهات الـ API]]

---

# ⚡ 04 — مسار الصيد الكامل لواجهات وروابط الـ API (`API URL Playbook`)

> **متى تتبع هذا المسار؟**  
> عندما يكون هدفك هو نطاق API (مثل `https://api.target.com`) أو مسار API داخل موقع (مثل `https://target.com/api/v2/users` أو `/graphql`).  
> **كيف تعمل به؟** اتبع الخطوات من **الخطوة 1 إلى الخطوة 9** بالترتيب لتغطية جميع ثغرات **OWASP API Top 10** وثغرات الخادم بالكامل!

---

## 🗺️ خريطة هجوم الـ API بالتسلسل

```mermaid
flowchart TD
    A1["الخطوة 1: كشف وثائق ومسارات الـ API<br/>(Swagger / Kiterunner / /v1 vs /v3)"] --> A2["الخطوة 2: إذا وجدت GraphQL<br/>🔥 Introspection + Batching + DoS"]
    A2 --> A3["الخطوة 3: فحص التوكنات والمصادقة<br/>🔥 JWT + API Sessions + Rate Limit"]
    A3 --> A4["الخطوة 4: فحص الصلاحيات والمسارات الخلفية<br/>🔥 BOLA (IDOR) + BFLA + CSPT (../)"]
    A4 --> A5["الخطوة 5: فحص خصائص الـ JSON<br/>🔥 Mass Assignment + Excessive Data"]
    A5 --> A6["الخطوة 6: التلاعب بـ Content-Type والـ JSON<br/>🔥 XXE + NoSQLi + Prototype Pollution"]
    A6 --> A7["الخطوة 7: فحص الحقن و SSRF و Race Conditions و CORS"]
```

---

## 🟢 المرحلة الأولى: كشف المسارات المخفية والوثائق وإصدارات الـ API

### الخطوة 1: البحث عن خريطة الـ API المسربة والإصدارات القديمة (API9:2023)
عندما تعطى رابط API، فإن أول خطوة هي البحث عن التوثيق المنسي أو الإصدارات القديمة غير المحمية:
```bash
# 1. فحص ملفات التوثيق (Swagger / OpenAPI / Actuator)
ffuf -u "https://api.target.com/FUZZ" -w critical_files.txt -mc 200,301,302,401,403

# 2. فحص مسارات الـ API عبر Kiterunner
kr scan "https://api.target.com" -w routes-large.kite
```
- **حيلة تغيير الإصدار (Shadow APIs)**:
  - إذا كان الرابط `/api/v3/users/profile`، جرب فوراً:
    - `/api/v1/users/profile`
    - `/api/v2/users/profile`
    - `/api/beta/users/profile`
    - `/api/internal/users/profile`
  - وجرب خدعة كسر البروكسي: `/api/v3/..;/internal/users`!
- 🎯 **افحص من هنا**:
  - [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|المسارات المخفية وتغيير الإصدارات (/v1 vs /v2)]]
  - [[01-reconnaissance/browser-engine-and-url-tricks|🦊 خدعة ..;/ لتجاوز حماية مسارات الـ API]]

---

### الخطوة 2: إذا كان الرابط أو المسار هو `/graphql`
إذا استجاب مسار `/graphql` أو `/api/graphql`:
1. **أرسل استعلام Introspection لسحب كامل جداول وحقول قاعدة البيانات**:
   - 🎯 [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|استخراج مخطط الـ GraphQL بالكامل (Introspection)]]
2. **أرسل مصفوفة استعلامات مجمعة لتجاوز الـ Rate Limit وتخمين الأكواد أو المعرفات**:
   - 🎯 [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass|هجمات التجميع وتجاوز الصلاحيات (Batching Attacks)]]
3. **افحص العلاقات الدائرية المتداخلة**:
   - 🎯 [[06-api-and-modern-web/02-graphql/nested-query-dos|حجب الخدمة بالاستعلامات المتداخلة (Nested Query DoS)]]

---

## 🟡 المرحلة الثانية: كسر مصادقة الـ API والتوكنات (API2:2023)

### الخطوة 3: فحص ترويسة `Authorization` وملفات تعريف الجلسة
انظر كيف يتحقق الـ API من هويتك في Burp Repeater:
1. **إذا كان يستخدم `Authorization: Bearer eyJ...` (JWT)**:
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|إلغاء التوقيع (Alg: None) وتعديل user_id داخل الـ JWT]]
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|كسر سر JWT وتضارب RS256 مع HS256]]
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|استغلال دورة حياة Refresh Tokens]]
2. **إذا كان يستخدم توكنات جلسة خاصة أو API Keys**:
   - احذف ترويسة `Authorization` تماماً وأرسل الطلب؛ هل يقبل الـ API الطلب بدون توكن؟
   - 🎯 [[06-api-and-modern-web/01-rest-api/api-session-bugs|الدليل الشامل لثغرات جلسات الـ API (472 سطراً)]]
3. **افحص وجود حدود للطلبات (Rate Limiting)**:
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|تجاوز الـ Rate Limit على نقاط الـ API]]

---

## 🟠 المرحلة الثالثة: ثغرات الصلاحيات والـ JSON (الذهب الحقيقي في الـ APIs!)

### الخطوة 4: فحص BOLA (IDOR) و BFLA و Secondary-Context Path Traversal (API1 & API5 & API10)
هذه هي **أكثر الثغرات وجوداً في الـ APIs على الإطلاق**:
1. **BOLA / IDOR (تغيير المعرف في الرابط أو داخل الـ JSON)**:
   - غير `/api/v1/users/105/orders` إلى `106`، أو أضف `"user_id": 106` داخل جسم الـ JSON حتى لو لم يكن موجوداً أصلاً!
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|IDOR في المسارات والمعرفات]] | [[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide|الدليل الكامل لـ BOLA (392 سطراً)]]
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|استغلال معرّفات UUID]] | [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|تبديل الطرق وتلويث المعاملات]]
2. **Secondary-Context Path Traversal (حقن `../` داخل معرفات الـ API - API10:2023)**:
   - جرب تغيير المعرف من `105` إلى `105/../105` (أو `105%2f..%2f105`)؛ إذا عاد بنفس النتيجة، احقن `..%2f..%2finternal%2fadmin` للوصول للميكروسيرفس الخلفية!
   - 🎯 [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|تخطي المسارات في سياق الـ API الخلفي والعميل (CSPT & API10)]]
3. **BFLA (Broken Function Level Authorization - API5:2023)**:
   - غير طريقة الطلب على نفس المسار من `GET` (قراءة) إلى `PUT` (تعديل) أو `DELETE` (حذف) أو `POST` (إنشاء).
   - استبدل كلمة `/user/` أو `/me/` في المسار بكلمة `/admin/` أو `/manage/`، وأضف ترويسة `X-Original-URL`:
   - 🎯 [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|الوصول لروابط الإدارة]] | [[04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide|الدليل العملي الكامل لـ BFLA (367 سطراً)]]

---

### الخطوة 5: فحص BOPLA — كشف البيانات الزائدة وحقن الخصائص (API3:2023)
1. **اقرأ رد الـ JSON الخام في Burp Suite بعناية شديدة (Excessive Data Exposure)**:
   - كثيراً ما تخفي واجهة الموقع بعض الحقول، بينما يرجع الـ API في الخلفية كامل بيانات الجدول (مثل `password_hash`, `reset_token`, `ssn`, `email` الخاص بصاحب المنشور):
   - 🎯 [[06-api-and-modern-web/01-rest-api/excessive-data-exposure|كشف البيانات الزائدة في ردود الـ API]]
2. **انسخ الحقول الحساسة التي رأيتها في طلب `GET` وأرسلها داخل طلب `PUT / PATCH / POST` (Mass Assignment)**:
   - أضف في جسم الـ JSON: `"role": "admin", "is_admin": true, "balance": 99999, "verified": true`:
   - 🎯 [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|حقن خصائص JSON (Mass Assignment)]]
   - 🎯 [[06-api-and-modern-web/01-rest-api/bopla-combined-testing|هجوم BOPLA المدمج (قراءة الحقول ثم حقنها)]]
   - 📖 [[06-api-and-modern-web/01-rest-api/mass-assignment-full-guide|الدليل الكامل لـ Mass Assignment (569 سطراً)]]

---

## 🔴 المرحلة الرابعة: التلاعب بصيغة البيانات وحقن الخادم (Content-Type & Injections)

### الخطوة 6: ثلاث ضربات قاضية في جسم طلب الـ API (XML / NoSQL / Prototype Pollution)
في أي طلب API يرسل `Content-Type: application/json`:

1. **الضربة الأولى — حول الـ JSON إلى XML لاختبار XXE Injection**:
   - غير الترويسة إلى `Content-Type: application/xml` وأرسل كياناً خارجياً يقرأ `/etc/passwd`:
   - 🎯 [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|حقن الكيانات الخارجية XXE في واجهات الـ API]]
2. **الضربة الثانية — احقن مشغلات MongoDB داخل قيم الـ JSON لاختبار NoSQLi**:
   - استبدل `"password": "123"` بـ `"password": {"$ne": null}` أو `"$regex": "^a.*"`:
   - 🎯 [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|حقن مشغلات NoSQL و JSON في MongoDB]]
3. **الضربة الثالثة — احقن `__proto__` داخل الـ JSON لاختبار Prototype Pollution**:
   - أضف `"__proto__": {"isAdmin": true, "json spaces": 10}`:
   - 🎯 [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|تسميم النموذج الأولي (Prototype Pollution to RCE)]]

---

### الخطوة 7: فحص حقول الـ API بحثاً عن SQLi و SSRF و Command Injection و SSTI
- **في حقول البحث والترتيب والفلترة (`sort`, `order`, `filter`, `q`)**:
  - 🎯 [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|Union & Error SQLi]] | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|Blind & Time SQLi]]
- **في حقول الروابط والـ Webhooks وتوليد الـ PDF (`url`, `webhook_url`, `callback`, `avatar_url`)**:
  - 🎯 [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|Cloud Metadata SSRF 169.254]] | [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|PDF Generators SSRF]]
- **في حقول تنفيذ المهام أو القوالب أو البيانات المسلسلة**:
  - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|OS Command Injection]] | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|SSTI]] | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|Insecure Deserialization]]

---

### الخطوة 8: فحص CORS و Race Conditions و WebSockets ومنطق الأعمال على الـ API
1. **أضف ترويسة `Origin: https://evil.com` على طلبات `GET` للـ API**:
   - 🎯 [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال إعدادات CORS الخاطئة]]
2. **افحص معاملات التقسيم (`?limit=100000`) وسباق التزامن (Race Condition) والأسعار**:
   - 🎯 [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|Single-Packet Race Condition]]
   - 🎯 [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|التلاعب بالقيم المالية والسالبة في الـ API]]
3. **إذا كان الـ API يفتح اتصال WebSockets (`wss://api.target.com/ws`)**:
   - 🎯 [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|CSWSH]] | [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|حقن إطارات WebSocket]]

