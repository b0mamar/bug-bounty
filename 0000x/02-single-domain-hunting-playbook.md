> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x مسارات الصيد]] / [[0000x/02-single-domain-hunting-playbook|🏢 02. مسار النطاق الواحد Single Domain]]

---

# 🏢 02 — مسار الصيد الكامل لنطاق موقع واحد (`target.com` Single Domain Playbook)

> **متى تتبع هذا المسار؟**  
> عندما يعطيك البرنامج موقع ويب واحداً (مثل `https://app.target.com` أو `https://target.com`) بدون نطاقات فرعية.  
> **كيف تعمل به؟** ابدأ من **الخطوة 1** وامشِ بالتسلسل حتى **الخطوة 12**؛ هذا الدليل يمر بك على **كل ثغرة في المشروع بالكامل** حسب ترتيب ظهورها أمامك في الموقع!

---

## 🟢 المرحلة الأولى: قبل تسجيل الدخول (الواجهة، المحرك، البروكسي، والأرشيف)

### الخطوة 1: الفحص اللحظي في Firefox وكشف المحرك (أول 10 دقائق)
افتح الموقع في Firefox وانظر إلى إضافة **Wappalyzer** وأسماء الكوكيز (`F12 -> Storage -> Cookies`):
1. **جرب كسر المسار في شريط العنوان**: اكتب `/..;/` و `/%` في نهاية الرابط لكشف صفحة الخطأ الحقيقية للمحرك الخلفي.
2. **إذا ظهر لك أنه يعمل بـ Java (`JSESSIONID` / Tomcat / Spring)**:
   - جرب `/public/..;/admin` و `/..;/actuator/env` و `/static/..;/WEB-INF/web.xml`.
3. **إذا ظهر لك أنه يعمل بـ `Nginx`**:
   - جرب `/static../.env` و `/assets../etc/passwd`.
4. **افتح أي صورة أو ملف PDF في تبويب جديد**:
   - إذا كان الرابط يحتوي على `?file=` أو `?path=`، جرب `../../../../etc/passwd` فوراً!
- 🎯 **افحص من هنا**:
  - [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/ وكشف المحرك]]
  - [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|📂 تخطي المسارات وتضمين الملفات المحلية (LFI)]]

---

### الخطوة 2: فحص ثغرات البروكسي والكاش على الصفحة الرئيسية
شغّل **Burp Suite**، اعترض طلب الصفحة الرئيسية، وأرسله إلى **Repeater**:
1. **إذا وجدت صفحة ترجع `403 Forbidden`**:
   - 🎯 **افحص**: [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01. ترويسات Hop-by-Hop (`Connection: close, X-Forwarded-For`)]]
2. **إذا وجدت في الاستجابة ترويسة كاش (`X-Cache: HIT` أو `CF-Cache-Status: HIT`)**:
   - أضف `?cb=123` وجرب ترويسة `X-Forwarded-Host: evil.com` (أو شغّل إضافة **Param Miner**):
   - 🎯 **افحص**: [[02-edge-and-infrastructure/02-web-cache-poisoning|02. تسميم الكاش (Web Cache Poisoning)]]
3. **إذا وجدت السيرفر يستخدم بروكسي أمامي مع HTTP/1.1 في الخلفية**:
   - 🎯 **افحص**: [[02-edge-and-infrastructure/04-http-request-smuggling|04. تهريب طلبات HTTP (HTTP Request Smuggling)]]
4. **إذا وجدت معاملات تنعكس في ترويسات الاستجابة (مثل `Location` أو `Set-Cookie`)**:
   - 🎯 **افحص**: [[02-edge-and-infrastructure/06-crlf-injection|06. حقن سطر جديد وتسميم الاستجابة (CRLF Injection)]]

---

### الخطوة 3: تشغيل استطلاع الهدف الفردي في الخلفية (الأرشيف + ملفات JS + Source Maps)
بينما تتصفح الموقع، افتح الطرفية وشغّل سكريبت استطلاع الهدف الفردي:
- يسحب الروابط القديمة المنسية عبر `waymore` و `gau`.
- يسحب ملفات `.js` ويفحص وجود خرائط الكود `.js.map` (إذا وُجدت، فكها بـ `unwebpack-sourcemap` لتحصل على السورس كود الكامل للموقع!).
- يبحث عن الملفات الحساسة (`/.env`, `/.git/HEAD`, `/swagger.json`).
- 🎯 **افتح ونفذ من هنا**:
  - [[01-reconnaissance/single-target-web-recon|🎯 منهجية استطلاع الهدف الفردي ونطاق الويب المحدود]]
  - [[01-reconnaissance/burp-suite-recon-guide|🛡️ إعداد استطلاع Burp Suite الشامل]]

---

## 🟡 المرحلة الثانية: رحلة المصادقة والحسابات (Authentication Workflow)

### الخطوة 4: عندما تدخل إلى صفحة إنشاء حساب جديد (Sign Up / Registration)
اعترض طلب التسجيل في Burp Repeater وافحص هذه الثغرات الأربع بالترتيب:
1. **أضف حقول صلاحيات في الـ JSON (`"role":"admin", "is_admin":true`)**:
   - 🎯 [[03-authentication-workflow/01-registration/role-parameter-tampering|تلاعب معاملات الصلاحيات في التسجيل]]
2. **حاول تفعيل الحساب بدون الضغط على رابط الإيميل أو تغيير الإيميل بعد التسجيل**:
   - 🎯 [[03-authentication-workflow/01-registration/email-verification-bypass|تجاوز تفعيل البريد الإلكتروني]]
3. **حاول التسجيل بنفس إيميل الضحية (`victim@company.com`) مع إضافة مسافة أو حروف كبيرة**:
   - 🎯 [[03-authentication-workflow/01-registration/duplicate-account-tricks|خدع الحسابات المكررة واستبدال الحساب]]
4. **جرب حروف اليونيكود المتشابهة (`admin@target.com` بحرف آي تركي `ı`)**:
   - 🎯 [[03-authentication-workflow/01-registration/unicode-and-mass-assignment|ثغرات اليونيكود و Mass Assignment]]
   - 📖 المرجع الكامل: [[03-authentication-workflow/01-registration/registration-full-guide|الدليل الشامل لثغرات التسجيل]]

---

### الخطوة 5: عندما تدخل إلى صفحة تسجيل الدخول (Login & Sessions)
اعترض طلب الدخول وافحص بالترتيب:
1. **في حقول `username` و `password`**:
   - جرب `' OR 1=1-- -` (SQLi) أو `{"password": {"$ne": null}}` (NoSQLi):
   - 🎯 [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|حقن مشغلات NoSQL في الدخول]]
2. **افحص هل يمكن تخمين كلمة السر بدون حظر (Brute-Force & Rate Limit Bypass)**:
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|تخمين الدخول وتجاوز قفل الحساب]]
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|طرق تجاوز Rate Limit (ترويسات X-Forwarded-For وغيرها)]]
3. **افحص كوكيز الجلسة التي أعطاك إياها السيرفر بعد الدخول**:
   - هل تتغير قيمة الكوكي بعد الدخول أم تبقى ثابتة (Session Fixation)؟ وهل كوكي "تذكرني" قابلة للتفكيك؟
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation|أمان الكوكيز وتثبيت الجلسة]]
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/remember-me-guide|ثغرات خاصية Remember Me]]
4. **سجل الخروج (Logout) ثم أعد إرسال طلب قديم في Burp Repeater**:
   - إذا استمر الطلب بالعمل بعد تسجيل الخروج:
   - 🎯 [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation|عدم إبطال الجلسة بعد الخروج]]

---

### الخطوة 6: إذا ظهر لك التحقق بخطوتين (2FA / OTP)
عندما يطلب الموقع كود من 4 أو 6 أرقام:
1. **اعترض رد السيرفر عند كتابة كود خاطئ وغير `false` إلى `true` أو `401` إلى `200 OK`**:
   - 🎯 [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|التلاعب باستجابة التحقق 2FA]]
2. **بعد إدخال الإيميل والباسورد، اطلب رابط `/dashboard` مباشرة دون كتابة الكود**:
   - 🎯 [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass|تخطي صفحة 2FA بالانتقال المباشر]]
3. **جرب تخمين الكود أو إرسال كود حسابك لتفعيل حساب الضحية**:
   - 🎯 [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce|تخمين كود 2FA وتجاوز الحماية]]

---

### الخطوة 7: عندما تضغط على "نسيت كلمة المرور" (Password Reset) أو تغيير كلمة السر
1. **أضف ترويسة `X-Forwarded-Host: YOUR-COLLABORATOR.com` لطلب استعادة كلمة السر**:
   - 🎯 [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم رابط استعادة كلمة السر (Host Header Poisoning)]]
2. **افحص هل يظهر توكن الاستعادة في رد الـ HTTP أو في ترويسة `Referer`**:
   - 🎯 [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|تسريب وتوقع توكن الاستعادة]]
3. **عند إرسال كلمة السر الجديدة، هل يوجد معامل `user_id` أو `email` يمكنك تغييره لإيميل الضحية؟**:
   - 🎯 [[03-authentication-workflow/04-password-reset/idor-on-reset-flow|IDOR في مسار استعادة كلمة السر]]
4. **داخل الحساب، في ميزة "تغيير كلمة السر"، احذف حقل `current_password`**:
   - 🎯 [[03-authentication-workflow/04-password-reset/change-password-flaws|عيوب تغيير كلمة المرور]]

---

### الخطوة 8: إذا كان الموقع يدعم الدخول عبر (Google / Facebook / SSO) أو يستخدم JWT
1. **عند الضغط على "Login with Google/GitHub" (OAuth)**:
   - افحص معامل `state` (إذا كان مفقوداً = CSRF لربط حسابك بحساب الضحية).
   - افحص معامل `redirect_uri` (حاول تغييره أو دمجه مع Open Redirect لسرقة `code` أو `access_token`):
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|ثغرات OAuth و redirect_uri]]
2. **إذا رأيت توكن يبدأ بـ `eyJ...` (JWT) في الكوكيز أو ترويسة `Authorization`**:
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|إلغاء توقيع JWT (Alg: None & Unverified Signature)]]
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|كسر كلمة سر JWT وتضارب مفاتيح RS256/HS256]]
   - 🎯 [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|ثغرات Refresh Tokens]]

---

## 🟠 المرحلة الثالثة: بعد الدخول للوحة التحكم (الصلاحيات، الكاش، ومنطق الأعمال)

### الخطوة 9: فحص خداع الكاش على صفحات حسابك الشخصي (Web Cache Deception)
وأنت مسجل الدخول في صفحة تعرض بياناتك أو مفاتيحك (`/account/profile`):
- اطلب `https://target.com/account/profile/nonexistent.css` ثم افتح نفس الرابط في متصفح خفي (Incognito):
- 🎯 **افحص**: [[02-edge-and-infrastructure/03-web-cache-deception|03. خداع الكاش وسرقة جلسة الضحية (Web Cache Deception)]]

---

### الخطوة 10: فحص الصلاحيات والوصول لبيانات الآخرين (IDOR / BOLA / BFLA / PrivEsc)
أنشئ **حساباً ثانياً (Account B)**، وشغّل إضافة **Autorize** في Burp Suite، وافحص كل طلب يمر:
1. **أي طلب يحتوي على رقم أو معرف (`/api/orders/105` أو `?user_id=105`)**:
   - غيره إلى معرف الحساب الثاني! إذا منعك بـ 403، جرب تغيير `GET` إلى `POST` أو إرسال `?id=MY_ID&id=VICTIM_ID` أو `/api/orders/105/../106`:
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|التلاعب بالمعرفات الرقمية والمسارات (IDOR)]]
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|استغلال معرّفات UUID وتسريبها]]
   - 🎯 [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|تبديل طرق HTTP وتلويث المعاملات]]
   - 🎯 [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|تخطي مسارات الـ API الخلفية (Secondary-Context Path Traversal)]]
2. **أي طلب لوظيفة إدارية أو تصدير بيانات أو حذف (`/admin/*`, `/api/manage/*`)**:
   - جرب استدعاءه بكوكيز المستخدم العادي، أو أضف ترويسة `X-Original-URL: /admin`:
   - 🎯 [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|الوصول لروابط الإدارة (BFLA)]]
   - 🎯 [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|تبديل الـ Verbs وترويسات التجاوز]]
3. **إذا كان الموقع يدعم فرق العمل والشركات (Organizations / Teams / Roles)**:
   - 🎯 [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|تصعيد الصلاحيات الرأسي (من عضو إلى Admin)]]
   - 🎯 [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation|تصعيد الصلاحيات الأفقي بين المستخدمين]]
   - 🎯 [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc|تصعيد الصلاحيات بين الشركات والمنظمات (Cross-Tenant)]]

---

### الخطوة 11: فحص منطق الأعمال والماليات وسباق التزامن (Business Logic & Race Conditions)
إذا كان الموقع يحتوي على مدفوعات، باقات اشتراك، نقاط، كوبونات، أو خطوات متعددة:
1. **في سلة الشراء والدفع**:
   - 🎯 [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|إرسال سعر 0 أو كمية سالبة (-1)]]
   - 🎯 [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding|تغيير العملة (USD إلى JPY) وأخطاء التقريب]]
   - 🎯 [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse|إساءة استخدام الاسترداد (Refund) وتضخيم الرصيد]]
2. **في العمليات متعددة الخطوات (الخطوة 1 ⬅️ الخطوة 2 ⬅️ التأكيد)**:
   - 🎯 [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping|تخطي خطوة الدفع للانتقال لصفحة التأكيد مباشرة]]
   - 🎯 [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering|تغيير حالة الطلب يدوياً (`status=paid`)]]
   - 🎯 [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws|إعادة تنفيذ العملية أو التراجع الخاطئ]]
3. **في الكوبونات ونقاط الولاء ودعوة الأصدقاء**:
   - 🎯 [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|تكديس وإعادة استخدام الكوبون]]
   - 🎯 [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points|الإحالة الذاتية وتوليد نقاط لا نهائية]]
   - 🎯 [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass|تجاوز حدود المكافآت]]
4. **أرسل 20 طلباً متطابقاً في حزمة واحدة (Single-Packet Attack في Burp Repeater)**:
   - 🎯 [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|سباق التزامن بالرزمة الواحدة HTTP/2]]
   - 🎯 [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend|الصرف المزدوج لبطاقات الهدايا والرصيد]]
   - 🎯 [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/concurrent-rate-limit-bypass|تجاوز حدود الدعوات والطلبات بالتوازي]]

---

## 🔴 المرحلة الرابعة: فحص الميزات الخاصة وثغرات السيرفر والعميل (Server & Client Bugs)

### الخطوة 12: فحص كل ميزة تفاعلية تصادفها داخل الموقع
طابق كل ميزة تراها في الموقع مع الثغرات المخصصة لها:

1. **إذا رأيت ميزة رفع ملف أو صورة (File Upload)**:
   - 🎯 [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|رفع شل وتجاوز فلاتر الامتدادات و MIME]]
   - 🎯 [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss|رفع صورة SVG لعمل XSS أو XXE]]
   - إذا كان يقبل ملفات Excel `.xlsx` أو Word `.docx` أو XML:
   - 🎯 [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|حقن الكيانات الخارجية XXE لقراءة ملفات السيرفر]]

2. **إذا رأيت ميزة تحميل فاتورة PDF أو تصدير تقرير**:
   - اكتب `<iframe src="http://169.254.169.254/latest/meta-data/"></iframe>` في اسمك أو عنوان الفاتورة ثم اطبع الـ PDF:
   - 🎯 [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|سرقة ملفات السيرفر والسحابة عبر مولدات PDF]]
   - وجرب كتابة `{{7*7}}` أو `${7*7}` لفحص حقن القوالب:
   - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|حقن محركات القوالب SSTI للوصول لـ RCE]]

3. **إذا رأيت ميزة تطلب رابطاً خارجياً (Webhook / Import URL / Avatar URL)**:
   - 🎯 [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|SSRF لسحب مفاتيح السحابة 169.254]]
   - 🎯 [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|تجاوز فلاتر SSRF و DNS Rebinding]]
   - 🎯 [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|Blind SSRF عبر Burp Collaborator]]

4. **إذا رأيت كوكيز أو بيانات مشفرة بـ Base64 تبدأ بـ `rO0AB` أو `O:4:` أو ميزة تنفذ أداة نظام**:
   - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|إلغاء التسلسل غير الآمن (Insecure Deserialization RCE)]]
   - 🎯 [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|حقن أوامر نظام التشغيل (OS Command Injection)]]

5. **في جميع حقول النص (البحث، الاسم، التعليقات، الرسائل) ومعاملات JSON**:
   - 🎯 [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|Reflected XSS]] | [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|Stored XSS]] | [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|DOM XSS]]
   - 🎯 [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|تسميم النموذج الأولي Prototype Pollution (`__proto__`)]]

6. **فحص اتصال المتصفح والـ CORS والـ CSRF والـ WebSockets والـ PostMessage**:
   - إذا كان الموقع يستخدم دردشة حية أو إشعارات `/ws`:
     - 🎯 [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|اختطاف جلسات WebSocket (CSWSH)]]
     - 🎯 [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|حقن إطارات WebSocket]]
   - ابحث في ملفات الجافاسكريبت (`Ctrl+Shift+F`) عن `addEventListener("message"`:
     - 🎯 [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|ثغرات window.postMessage وسرقة التوكنات]]
   - أضف ترويسة `Origin: https://evil.com` لطلبات جلب بيانات الحساب:
     - 🎯 [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال إعدادات CORS الخاطئة]]
   - افحص طلبات التعديل الحساسة وإمكانية تأطير الصفحة:
     - 🎯 [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|هجمات CSRF وتجاوز SameSite]]
     - 🎯 [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|اختطاف النقرات Clickjacking]]
     - 🎯 [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|إعادة التوجيه المفتوح Open Redirect]]

