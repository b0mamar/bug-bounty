> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x مسارات الصيد]] / [[0000x/03-single-url-feature-playbook|🔗 03. مسار الرابط المحدد Single URL]]

---

# 🔗 03 — مسار الصيد الكامل لرابط محدد أو صفحة واحدة (`Single URL Playbook`)

> **متى تتبع هذا المسار؟**  
> عندما يحدد لك البرنامج رابطاً معيناً فقط (مثل `https://target.com/portal/checkout`) أو عندما تقف أمام **طلب واحد مثير للاهتمام في Burp Suite** وتريد عصره بالكامل واختبار كل ثغرة ممكنة عليه بالترتيب!

---

## 🗺️ كيف تفكك أي رابط واحد إلى 6 مناطق هجوم؟

```
https://target.com /app/v1/profile ? user_id=105 & next=/home
└───────┬────────┘ └──────┬──────┘   └─────┬─────┘ └────┬────┘
  1. الهوست والترويسات   2. المسار      3. المعاملات   4. التوجيه والـ DOM
```

---

## 🟢 الخطوة 1: فحص المسار نفسه (URL Path Attacks)

قبل أن تلمس المعاملات، اختبر المسار (`/app/v1/profile`) بهذه الحيل الخمس:
1. **خدعة كسر المسار للبروكسي والمحرك الخلفي (`..;/` و `static../`)**:
   - جرب `/app/v1/..;/admin` و `/app/..;/actuator/env`:
   - 🎯 [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/ وكشف المحرك]]
2. **إذا كانت الصفحة تعرض بياناتك الشخصية، أضف `/test.css` لنهاية الرابط**:
   - اطلب `/app/v1/profile/test.css` ثم افتحه في متصفح خفي (Incognito):
   - 🎯 [[02-edge-and-infrastructure/03-web-cache-deception|03. خداع الكاش (Web Cache Deception)]]
3. **إذا كان الرابط يرجع `403 Forbidden` أو `401 Unauthorized`**:
   - غير طريقة الطلب من `GET` إلى `POST` أو `PUT` أو `DELETE` أو `PATCH`.
   - أضف ترويسة `X-Original-URL: /app/v1/profile` أو `Connection: close, X-Forwarded-For`:
   - 🎯 [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|تبديل الـ Verbs وترويسات التجاوز (BFLA)]]
   - 🎯 [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01. ترويسات Hop-by-Hop]]
4. **جرب تغيير رقم الإصدار في المسار**:
   - إذا كان المسار `/api/v3/profile`، جرب `/api/v1/profile` و `/api/v2/profile`:
   - 🎯 [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|المسارات المخفية والإصدارات القديمة]]

---

## 🟡 الخطوة 2: استخراج المعاملات المخفية لهذا الرابط (Hidden Parameters)

حتى لو كان الرابط لا يحتوي على أي علامة `?`، استخرج معاملاته السرية التي تركها المبرمج:
```bash
# 1. باستخدام x8 أو arjun
x8 -u "https://target.com/app/v1/profile" -W burp-parameter-names.txt
arjun -u "https://target.com/app/v1/profile" -m GET
```
- وفي Burp Suite: انقر بالزر الأيمن على الطلب واختر **Extensions > Param Miner > Guess params**.
- جرب يدوياً إلحاق: `?debug=true&admin=1&test=1&format=json`.
- 🎯 **المرجع**: [[01-reconnaissance/06-parameter-and-content-fuzzing|06. استخراج وتخمين الباراميترات المخفية]]

---

## 🟠 الخطوة 3: فحص كل معامل موجود في الرابط (حسب نوعه بالترتيب!)

انظر إلى كل معامل (`?param=value`) أو حقل في جسم الطلب، وطبق عليه هذه الفحوصات المتتالية:

### أ) إذا كان المعامل يمثل معرّفاً أو رقماً أو اسم مستخدم (`id=`, `user=`, `order=`, `doc=`):
1. **غير الرقم إلى رقم مستخدم آخر (الحساب B)**:
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|IDOR في المعرفات الرقمية]] | [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|IDOR في UUID]]
2. **أرسل المعامل مرتين (`?id=MY_ID&id=VICTIM_ID`) أو كمصفوفة `id[]=105`**:
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|تلويث المعاملات HPP وتبديل الطرق]]
3. **احقن `105/../105` لفحص تخطي المسارات في السيرفر الخلفي**:
   - 🎯 [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|Secondary-Context Path Traversal & CSPT]]
4. **احقن `'` أو `105-1` لفحص حقن قواعد البيانات**:
   - 🎯 [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|Union & Error SQLi]] | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|Blind & Time SQLi]]

---

### ب) إذا كان المعامل يقبل رابطاً أو مسار توجيه (`url=`, `next=`, `redirect=`, `webhook=`, `avatar=`):
1. **ضع رابط Burp Collaborator أو `http://169.254.169.254/latest/meta-data/`**:
   - 🎯 [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|SSRF وميتاداتا السحابة]] | [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|تجاوز فلاتر SSRF]] | [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|Blind SSRF]]
2. **جرب تحويل المتصفح لنطاق خارجي (`//evil.com`, `https://target.com@evil.com`)**:
   - 🎯 [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|Open Redirect وسرقة توكنات OAuth]]
3. **احقن سطر جديد `%0d%0aSet-Cookie:admin=1`**:
   - 🎯 [[02-edge-and-infrastructure/06-crlf-injection|CRLF Injection وتسميم الاستجابة]]

---

### ج) إذا كان المعامل يقبل اسم ملف أو لغة أو قالب (`file=`, `path=`, `lang=`, `page=`, `template=`):
1. **احقن `../../../../etc/passwd` أو `..;/..;/..;/etc/passwd` أو `php://filter/...`**:
   - 🎯 [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|Path Traversal & LFI]]
2. **احقن `{{7*7}}` و `${7*7}`**:
   - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|SSTI للوصول إلى RCE]]

---

### د) إذا كان المعامل نصياً أو يظهر في الصفحة (`q=`, `name=`, `search=`, `msg=`):
1. **احقن `test"<>'123` وافحص انعكاسه في السورس (`Ctrl+U`) أو الـ DOM**:
   - 🎯 [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|Reflected XSS]] | [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|Stored XSS]] | [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|DOM XSS]]
2. **احقن `; sleep 10 #` و `$(sleep 10)`**:
   - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|OS Command Injection]]
3. **احقن `?__proto__[polluted]=true`**:
   - 🎯 [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|Prototype Pollution]]

---

## 🔵 الخطوة 4: فحص الترويسات والأمان على هذا الرابط (Headers, CORS, CSRF, Cache)

في نفس الطلب داخل Burp Repeater، نفذ هذه الفحوصات الأربعة السريعة:
1. **أضف `Origin: https://evil.com` أو `Origin: null`**:
   - إذا عاد السيرفر بـ `Access-Control-Allow-Credentials: true`:
   - 🎯 [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال CORS وسرقة البيانات]]
2. **أضف `X-Forwarded-Host: evil.com` مع `?cb=123`**:
   - إذا انعكس `evil.com` داخل كود الصفحة وكان هناك كاش:
   - 🎯 [[02-edge-and-infrastructure/02-web-cache-poisoning|تسميم الكاش (Web Cache Poisoning)]]
   - وإذا كان الرابط هو صفحة استعادة كلمة السر:
   - 🎯 [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم رابط استعادة كلمة السر]]
3. **إذا كان الطلب يقوم بعملية مهمة (POST / PUT) بدون ترويسة توكن خاص**:
   - احذف `csrf_token` أو غير طريقة الطلب إلى `GET` أو `Content-Type: text/plain`:
   - 🎯 [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|CSRF وتجاوز SameSite]]
4. **إذا كانت الصفحة تحتوي على زر حساس ولا ترجع ترويسة `X-Frame-Options`**:
   - 🎯 [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|Clickjacking PoC]]

---

## 🟣 الخطوة 5: فحص جافاسكريبت الصفحة والوظائف الخاصة فيها

1. **اضغط `F12` في المتصفح وابحث في ملفات JS الصفحة عن `addEventListener("message"`**:
   - 🎯 [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|ثغرات window.postMessage]]
2. **إذا كانت الصفحة تحتوي على نموذج رفع ملفات أو تصدير PDF أو عملية شراء**:
   - رفع ملفات ⬅️ [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|File Upload RCE]] | [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|XXE]]
   - تصدير PDF ⬅️ [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|Headless Chrome PDF SSRF]]
   - عملية مالية أو كوبون ⬅️ [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|التلاعب بالسعر]] | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|Race Condition]]

