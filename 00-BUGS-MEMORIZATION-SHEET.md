> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[00-MASTER-CHECKLIST|⚡ قائمة الفحص 60 ثانية]] / [[01-reconnaissance/00-hunting-compass-and-approaches|🧭 بوصلة الصائد]]

---

# 🧠 ورقة الحفظ والمراجعة الذهنية الشاملة للثغرات (The Bug Hunter's Memorization Master Sheet)

> **كيف تستخدم هذا الملف؟**  
> صُمم هذا الملف خصيصاً لكي **تحفظ جميع الثغرات وأماكن تواجدها في عقلِك** دون الحاجة لقراءة عشرات الملفات الطويلة في كل مرة.  
> اقرأ هذا الملف لمدة **10 دقائق قبل كل جلسة صيد**؛ ستجد أن عقلك يربط تلقائياً بين كل ميزة تراها في الموقع وبين الثغرة المناسبة لها!

---

## 🏆 أولاً: مطابقة مشروعك مع معايير OWASP العالمية (100% Coverage)

### 1. تغطية OWASP API Security Top 10 (أهم ثغرات الـ APIs الحديثة)

| الترتيب العالمي | اسم الثغرة في OWASP API | الفكرة باختصار شديد | أين تدرسها في مشروعك؟ |
|---|---|---|---|
| **API1:2023** | **BOLA (Broken Object Level Auth)** | تغيير رقم المعرف `id=101` إلى `102` لقراءة أو تعديل بيانات مستخدم آخر. | [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering\|🆔 دليل BOLA / IDOR]] |
| **API2:2023** | **Broken Authentication** | عيوب تسجيل الدخول، التوكنات، JWT، كود 2FA، واستعادة كلمة المرور. | [[03-authentication-workflow/README\|🔐 قسم المصادقة الكامل]] |
| **API3:2023** | **BOPLA (Property Level Auth)** | شقان: **Mass Assignment** (تعديل `"role":"admin"`) + **Excessive Data Exposure** (الـ API يرجع بيانات سرية في الـ JSON). | [[06-api-and-modern-web/01-rest-api/bopla-combined-testing\|🚀 دليل BOPLA و Mass Assignment]] |
| **API4:2023** | **Unrestricted Resource Consumption** | غياب حدود الطلبات (Rate Limit)، أو طلب `?limit=999999`، أو استعلامات GraphQL المتداخلة. | [[06-api-and-modern-web/02-graphql/nested-query-dos\|💥 GraphQL DoS]] \| [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses\|تجاوز Rate Limit]] |
| **API5:2023** | **BFLA (Broken Function Level Auth)** | مستخدم عادي يستدعي رابط إدارة `/api/admin/delete` أو يغير `GET` إلى `DELETE`. | [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access\|👑 دليل BFLA]] |
| **API6:2023** | **Sensitive Business Flows** | التلاعب بسلة الشراء، السعر السالب، الكوبونات، وسباق التزامن (Race Condition). | [[05-business-logic-and-workflows/README\|🧠 قسم منطق الأعمال]] |
| **API7:2023** | **Server-Side Request Forgery (SSRF)** | إجبار السيرفر على طلب رابط داخلي `169.254.169.254` أو `localhost`. | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254\|🌐 دليل SSRF]] |
| **API8:2023** | **Security Misconfiguration** | أخطاء CORS، تسميم الكاش، ترويسات البروكسي، بقاء ملفات `.env` و `/swagger.json`. | [[02-edge-and-infrastructure/README\|🌐 البنية والكاش]] \| [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits\|CORS]] |
| **API9:2023** | **Improper Inventory Management** | وجود إصدارات API قديمة منسية مثل `/api/v1/` بدلاً من `/api/v3/` بدون حماية. | [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning\|🕵️ المسارات والإصدارات المخفية]] |
| **API10:2023** | **Unsafe Consumption of APIs & CSPT** | تخطي المسارات داخل استدعاءات الـ API الخلفية (`/api/user/../../internal/admin`) وثقة العمياء بالـ Webhooks. | [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt\|🔗 دليل CSPT و API10]] |

---

### 2. تغطية OWASP Web Top 10 (أهم ثغرات تطبيقات الويب)

| الترتيب العالمي | اسم الثغرة في OWASP Web                    | ماذا تشمل في مشروعك؟                                                                         | الرابط المباشر                                                                                                                                                                                             |
| --------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A01**         | **Broken Access Control**                  | IDOR, BOLA, BFLA, Privilege Escalation, Path Traversal (`..;/`), CORS, CSRF.                 | [[04-authorization-and-access-control/README\|🛡️ قسم الصلاحيات]]                                                                                                                                          |
| **A02**         | **Cryptographic & Token Failures**         | كسر تواقيع JWT (`alg: none`, Key Confusion)، التوكنات المتوقعة، الكوكيز غير المحمية.         | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature\|🔑 ثغرات JWT]]                                                                                                               |
| **A03**         | **Injection (الحقن بأنواعه)**              | SQLi, NoSQLi, OS Command Injection, SSTI, XXE, XSS, CRLF Injection.                          | [[07-server-side-vulnerabilities/README\|🖥️ ثغرات الخادم]] \| [[08-client-side-vulnerabilities/README\|💻 ثغرات العميل]]                                                                                  |
| **A04**         | **Insecure Design (عيوب التصميم والمنطق)** | تخطي مراحل الدفع، الأسعار السالبة، Race Conditions، الإحالة الذاتية.                         | [[05-business-logic-and-workflows/README\|🧠 منطق الأعمال]]                                                                                                                                                |
| **A05**         | **Security Misconfiguration**              | Subdomain Takeover، خدعة `..;/` و Nginx `static../`، Web Cache Poisoning/Deception.          | [[02-edge-and-infrastructure/README\|🌐 البنية والكاش]]                                                                                                                                                    |
| **A06**         | **Vulnerable Components & JS**             | تفكيك ملفات `.js.map` (Source Maps)، ومفاتيح الـ API المسربة في الجافاسكريبت.                | [[01-reconnaissance/single-target-web-recon\|📜 استطلاع JS و Source Maps]]                                                                                                                                 |
| **A07**         | **Identification & Auth Failures**         | تخطي 2FA، تثبيت الجلسة، تخمين الدخول، تسميم رابط استعادة كلمة السر (Host Header).            | [[03-authentication-workflow/README\|🔐 قسم المصادقة]]                                                                                                                                                     |
| **A08**         | **Software & Data Integrity Failures**     | إلغاء التسلسل غير الآمن (Insecure Deserialization في Java/PHP/Python) و Prototype Pollution. | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization\|💣 Deserialization]] \| [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution\|Prototype Pollution]] |
| **A09**         | **Logging & Monitoring Failures**          | حقن السجلات (Log Poisoning to RCE via LFI) وحقن أسطر CRLF في السجلات.                        | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi\|📂 LFI & Log Poisoning]]                                                                                             |
| **A10**         | **Server-Side Request Forgery (SSRF)**     | SSRF كلاسيكي، ميتاداتا السحابة `169.254.169.254`، Blind SSRF، ومولدات الـ PDF.               | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254\|🌐 قسم SSRF]]                                                                                                                             |

---

## ⚡ ثانياً: خريطة المحفزات الذهنية (ماذا تفحص فوراً عندما ترى...؟)

احفظ هذه القواعد الذهنية البسيطة (شاهدت كذا ⬅️ أفحص كذا):

### 1. عندما تفتح الموقع لأول مرة في Firefox (أول 5 دقائق):
- **انظر للكوكيز و Wappalyzer**:
  - رأيت `JSESSIONID` (Java)؟ ⬅️ جرب في الرابط `/..;/admin` و `/..;/actuator/env` و `/static/..;/WEB-INF/web.xml`.
  - رأيت `Nginx`؟ ⬅️ جرب `/static../.env` و `/assets../etc/passwd`.
  - رأيت أي صورة أو ملف PDF؟ ⬅️ افتحه في تبويب جديد؛ إذا كان الرابط `?file=logo.png` جرب `../../../../etc/passwd`.

### 2. عندما ترى صفحة التسجيل والدخول (Auth):
- **التسجيل (Sign Up)**: أضف في الـ JSON `"role":"admin", "is_verified":true` (Mass Assignment)، أو سجل بإيميل الضحية مع حرف يونيكود.
- **نسيت كلمة المرور (Forgot Password)**: أضف ترويسة `X-Forwarded-Host: evil.com` لتسميم رابط الاستعادة، أو افحص هل التوكن يظهر في الرد.
- **كود التحقق (2FA / OTP)**: جرب تغيير رد السيرفر من `{"valid":false}` إلى `{"valid":true}`، أو ادخل مباشرة لرابط `/dashboard` بعد كتابة الإيميل والباسورد دون إدخال الكود!

### 3. عندما ترى لوحة التحكم والبروفايل (Profile & Settings):
- **طلب جلب أو تعديل بيانات (`/api/user/105`)**: غير `105` إلى `104` (IDOR). إذا منعك بـ 403، غير `GET` إلى `POST` أو أرسل `?id=105&id=104` أو جرب `/api/user/105/../../104` (CSPT).
- **تصدير فاتورة أو تقرير PDF**: اكتب في اسمك الشخصي `<iframe src="http://169.254.169.254/latest/meta-data/"></iframe>` ثم اطبع الفاتورة (PDF SSRF)!
- **رفع صورة بروفايل (Avatar Upload)**: ارفع صورة `.svg` بداخلها كود XSS أو XXE، أو ارفع `shell.php` مع تغيير `Content-Type: image/jpeg`.

### 4. عندما ترى سلة مشتريات أو دفع أو رصيد (E-Commerce & FinTech):
- **السعر والكمية**: جرب `price: 0` أو `quantity: -1` أو عملة رخيصة `currency: JPY`.
- **كود الخصم أو تحويل الرصيد**: أرسل 20 طلباً في نفس اللحظة باستخدام ميزة **Send group in parallel (Single-packet attack)** في Burp Repeater لاختبار **Race Condition**!

---

## 📇 ثالثاً: بطاقات الحفظ السريعة لجميع الثغرات (Flashcards للمراجعة اليومية)

### 🟦 مجموعة 1: ثغرات البنية والكاش (Edge & Infrastructure)

| الثغرة | تعريفها في سطر واحد | أين أجدها؟ | أول حمولة أختبرها (The #1 Payload) | الرابط |
|---|---|---|---|---|
| **Path Normalization (`..;/`)** | اختلاف فهم الرابط بين البروكسي الأمامي (Nginx) والمحرك الخلفي (Tomcat/Spring). | في أي موقع يعمل بـ Java خلف بروكسي أو يرجع 403 على مسار إداري. | `https://target.com/public/..;/admin` | [[01-reconnaissance/browser-engine-and-url-tricks\|📖 الشرح]] |
| **Hop-by-Hop Headers** | إجبار البروكسي على حذف ترويسة يعتمد عليها السيرفر الخلفي في الحماية. | المواقع التي خلف Proxy/WAF وتتحقق من `X-Forwarded-For`. | `Connection: close, X-Forwarded-For` | [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers\|📖 الشرح]] |
| **Web Cache Poisoning** | تسميم ذاكرة الكاش بترويسة مخفية ليصل ردك الخبيث لكل الزوار. | الصفحات التي ترجع ترويسة `X-Cache: HIT` أو `CF-Cache-Status: HIT`. | إضافة `X-Forwarded-Host: evil.com` مع `?cb=123` | [[02-edge-and-infrastructure/02-web-cache-poisoning\|📖 الشرح]] |
| **Web Cache Deception** | خداع الكاش ليحفظ صفحة حسابك الشخصي كأنها ملف CSS عام. | صفحات الحساب الشخصي `/account` أو `/profile`. | زيارة `https://target.com/account/nonexistent.css` ثم فتحها من متصفح خفي | [[02-edge-and-infrastructure/03-web-cache-deception\|📖 الشرح]] |
| **HTTP Request Smuggling** | تهريب طلب ثانٍ مخفي داخل الطلب الأول بسبب تضارب `Content-Length` و `Transfer-Encoding`. | السيرفرات التي تستخدم HTTP/1.1 في الخلفية خلف CDN. | فحص توقيت الاستجابة بتضارب `CL.TE` أو `TE.CL` | [[02-edge-and-infrastructure/04-http-request-smuggling\|📖 الشرح]] |
| **Subdomain Takeover** | حجز خدمة سحابية (S3, GitHub Pages) ما زال نطاق فرعي للشركة يشير إليها. | النطاقات الفرعية التي ترجع `404 NoSuchBucket` أو `There isn't a GitHub Pages site here`. | `subzy run --targets domains.txt` | [[02-edge-and-infrastructure/05-subdomain-takeover\|📖 الشرح]] |
| **CRLF Injection** | حقن رمز سطر جديد `%0d%0a` لإنشاء ترويسة `Set-Cookie` أو كسر الاستجابة. | معاملات إعادة التوجيه أو المسارات التي تنعكس في ترويسة `Location`. | `/redirect?url=%0d%0aSet-Cookie:admin=1` | [[02-edge-and-infrastructure/06-crlf-injection\|📖 الشرح]] |

---

### 🟩 مجموعة 2: ثغرات المصادقة والصلاحيات (Auth & Access Control)

| الثغرة | تعريفها في سطر واحد | أين أجدها؟ | أول حمولة أختبرها (The #1 Payload) | الرابط |
|---|---|---|---|---|
| **IDOR / BOLA** | الوصول لبيانات مستخدم آخر بتغيير رقم المعرف دون تحقق السيرفر من الملكية. | أي مسار أو معامل فيه رقم أو UUID (`/orders/55`, `?user_id=9`). | استبدال معرف الحساب A بمعرف الحساب B في Burp Repeater | [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering\|📖 الشرح]] |
| **BFLA (Function Level)** | استدعاء وظيفة إدارية بحساب مستخدم عادي. | مسارات `/admin/*`, `/api/v1/users/export`, `/manage/*`. | إرسال طلب المسؤول بكوكيز المستخدم العادي أو إضافة `X-Original-URL: /admin` | [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access\|📖 الشرح]] |
| **Mass Assignment** | تعديل حقول حساسة في قاعدة البيانات بإضافتها لطلب JSON العادي. | طلبات `POST / PUT / PATCH` لتعديل الحساب أو التسجيل. | إضافة `"role":"admin", "is_admin":true, "balance":9999` | [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection\|📖 الشرح]] |
| **JWT Attacks** | تزوير محتوى توكن JWT لانتحال شخصية المدير. | ترويسة `Authorization: Bearer eyJ...` أو الكوكيز. | تغيير الخوارزمية إلى `"alg":"none"` وحذف التوقيع والـ `user_id` إلى `1` | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature\|📖 الشرح]] |
| **OAuth Account Takeover** | سرقة كود الدخول عبر `redirect_uri` أو ربط حسابك بحساب الضحية لغياب `state`. | أزرار "تسجيل الدخول عبر Google / Facebook / GitHub". | حذف معامل `state` أو تغيير `redirect_uri` لنطاق فرعي مصاب بـ Open Redirect | [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri\|📖 الشرح]] |

---

### 🟨 مجموعة 3: ثغرات الـ API والويب الحديث (Modern Web & APIs)

| الثغرة | تعريفها في سطر واحد | أين أجدها؟ | أول حمولة أختبرها (The #1 Payload) | الرابط |
|---|---|---|---|---|
| **GraphQL Introspection & Batching** | استخراج خريطة قاعدة البيانات بالكامل أو إرسال 100 طلب تخمين في حزمة واحدة. | مسارات `/graphql`, `/api/graphql`, `/v1/graphql`. | إرسال استعلام `__schema{types{name}}` | [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks\|📖 الشرح]] |
| **Prototype Pollution** | تلويث الكائن الأساسي في JavaScript لتمرير خصائص إدارية أو تنفيذ أوامر (RCE/XSS). | تطبيقات Node.js وواجهات React/Vue التي تدمج كائنات JSON أو معاملات URL. | `{"__proto__":{"isAdmin":true}}` أو `?__proto__[polluted]=1` | [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution\|📖 الشرح]] |
| **Secondary-Context Path Traversal (CSPT)** | حقن `../` داخل معامل API ليقوم السيرفر أو المتصفح بطلب مسار داخلي آخر. | معاملات المعرفات التي تُمرر لميكروسيرفس خلفي (`/api/profile?id=123`). | تغيير `id=123` إلى `id=../../admin/config` | [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt\|📖 الشرح]] |
| **WebSocket Hijacking (CSWSH)** | سرقة محادثات وبيانات المستخدم الحية لأن اتصال WebSocket يعتمد على الكوكيز فقط ولا يفحص `Origin`. | مسارات الدردشة والتنبيهات الحية (`wss://target.com/ws`). | تغيير ترويسة `Origin: https://evil.com` في طلب ترقية الـ WebSocket | [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking\|📖 الشرح]] |

---

### 🟥 مجموعة 4: ثغرات جانب الخادم الحرجة (Server-Side Criticals)

| الثغرة | تعريفها في سطر واحد | أين أجدها؟ | أول حمولة أختبرها (The #1 Payload) | الرابط |
|---|---|---|---|---|
| **SSRF (Cloud & Internal)** | خداع السيرفر ليطلب روابط داخلية ويسحب مفاتيح AWS أو يقرأ خدمات محلية. | معاملات `url=`, `webhook=`, `avatar=`، ومولدات الفواتير **PDF**. | `http://169.254.169.254/latest/meta-data/` أو `<iframe>` داخل PDF | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254\|📖 الشرح]] |
| **SQL & NoSQL Injection** | كسر استعلام قاعدة البيانات لسحب الجداول أو تخطي الدخول. | معاملات البحث، الفلترة، الترتيب `sort=`، وتسجيل الدخول بـ JSON. | في SQL: `'` و `' OR 1=1-- -`<br>في NoSQL JSON: `{"password":{"$ne":null}}` | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli\|📖 الشرح]] |
| **LFI & Path Traversal** | قراءة ملفات النظام الحساسة أو الكود المصدري عبر التلاعب بمسار الملف. | عرض الصور، تحميل التقارير، تغيير اللغة `?file=`, `?path=`, `?lang=`. | `../../../../etc/passwd` أو `php://filter/convert.base64-encode/resource=index.php` | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi\|📖 الشرح]] |
| **Unrestricted File Upload** | رفع ملف برمجي خبيث (`.php`, `.jsp`, `.svg`) لتنفيذ أوامر على السيرفر. | رفع الصورة الشخصية، المرفقات، السيرة الذاتية. | رفع `shell.php` مع `Content-Type: image/png` أو بداية `GIF89a;` | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses\|📖 الشرح]] |
| **OS Command Injection** | دمج أوامر نظام تشغيل Linux/Windows مع المدخلات لتنفيذها في الشل. | أدوات فحص الشبكة، تحويل الملفات، أو إرسال البريد. | `; id` أو `| whoami` أو `$(sleep 10)` | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection\|📖 الشرح]] |
| **SSTI (Template Injection)** | حقن تعبيرات برمجية داخل قوالب البريد أو الصفحات للوصول لـ RCE. | قوالب البريد المخصصة، الفواتير، أو انعكاس الاسم الشخصي. | `{{7*7}}` أو `${7*7}` (إذا طبعت `49` فالموقع مصاب!) | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig\|📖 الشرح]] |
| **Insecure Deserialization** | تمرير كائن مبرمج مسبقاً ينفذ أوامر فور قيام السيرفر بفك تسلسله. | كوكيز أو بيانات تبدأ بـ `rO0AB` (Java) أو `O:4:` (PHP) أو Pickle. | توليد حمولة عبر `ysoserial` أو PHPGGC | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization\|📖 الشرح]] |
| **XXE Injection** | تعريف كيان XML خارجي يقرأ ملفات السيرفر أو يطلب روابط داخلية. | طلبات `application/xml`، رفع ملفات Excel `.xlsx`، وصور `.svg`. | `<!DOCTYPE x [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>` | [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection\|📖 الشرح]] |

---

### 🟪 مجموعة 5: ثغرات جانب العميل والمتصفح (Client-Side Vulnerabilities)

| الثغرة | تعريفها في سطر واحد | أين أجدها؟ | أول حمولة أختبرها (The #1 Payload) | الرابط |
|---|---|---|---|---|
| **XSS (Reflected / Stored / DOM)** | تنفيذ كود JavaScript داخل متصفح الضحية لسرقة جلسته أو التحكم بحسابه. | البحث، التعليقات، الاسم، الروابط، ومعالجة الـ DOM في ملفات JS. | `"><svg onload=alert(document.domain)>` | [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology\|📖 الشرح]] |
| **PostMessage DOM Bugs** | إرسال رسالة خبيثة من نافذة خارجية إلى نافذة الموقع لسرقة التوكنات أو تنفيذ XSS. | المواقع التي تحتوي على `addEventListener("message")` في ملفات الـ JS. | فتح الموقع في `iframe` وإرسال `win.postMessage(payload, "*")` | [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities\|📖 الشرح]] |
| **CORS Misconfiguration** | سماح السيرفر لموقع خارجي بقراءة بيانات المستخدم الحساسة عبر المتصفح. | جميع طلبات الـ API التي ترجع بيانات حساسة وتعتمد على الكوكيز. | إضافة ترويسة `Origin: https://evil.com` أو `Origin: null` ومراقبة `Allow-Credentials: true` | [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits\|📖 الشرح]] |
| **CSRF & SameSite Bypass** | إجبار متصفح الضحية على تنفيذ عملية (مثل تغيير الإيميل) بمجرد زيارته لصفحتك. | النماذج والطلبات التي لا تتحقق من `CSRF-Token` أو تقبل تحويل `POST` لـ `GET`. | حذف `csrf_token` أو تغيير `Content-Type` إلى `text/plain` | [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|📖 الشرح]] |
| **Open Redirect** | تحويل المستخدم من رابط الموقع الرسمي إلى موقع خارجي خبيث (وخطير جداً مع OAuth و SSRF). | معاملات `?redirect=`, `?next=`, `?return_to=`, `?continue=`. | `//evil.com` أو `https:evil.com` أو `https://target.com@evil.com` | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing\|📖 الشرح]] |

