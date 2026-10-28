> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x مسارات الصيد]] / [[00-BUGS-MEMORIZATION-SHEET|🧠 ورقة الحفظ الذهنية]]

---

# 🐞 bugs0x — الفهرس الشامل لأسماء وروابط جميع ثغرات المشروع (All Bugs Master Directory)

> **الهدف من `bugs0x.md`**:  
> هذا الملف يجمع لك **أسماء جميع الثغرات الموجودة في مشروعك بالكامل** (باللغتين الإنجليزية والعربية) مقسمة حسب فئاتها، مع وصف سريع ورابط مباشر لكل ملف؛ لكي **تحفظ أسماء الثغرات بسهولة** وتصل لأي ثغرة أو دليل شامل في ثانية واحدة!

---

## 📊 خريطة الفئات الرئيسية للثغرات (Bug Categories Overview)

1. 🌐 **ثغرات البنية التحتية، البروكسي، والكاش (Edge, Proxy & Cache Bugs)** — (7 ثغرات)
2. 🔐 **ثغرات المصادقة، الجلسات، والتوكنات (Authentication, Sessions, 2FA, OAuth & JWT Bugs)** — (29 ملفاً وثغرة)
3. 🛡️ **ثغرات الصلاحيات والتحكم بالوصول (Authorization: IDOR/BOLA, BFLA & Privilege Escalation)** — (11 ملفاً وثغرة)
4. 🧠 **ثغرات منطق الأعمال، الأسعار، وسباق التزامن (Business Logic, Financial & Race Conditions)** — (16 ملفاً وثغرة)
5. 🚀 **ثغرات واجهات الـ API والويب الحديث (REST API, GraphQL, WebSockets & Prototype Pollution)** — (17 ملفاً وثغرة)
6. 🖥️ **ثغرات جانب الخادم الحرجة (Server-Side: SSRF, SQLi, NoSQLi, File Upload, LFI, RCE, SSTI, Deserialization, XXE)** — (15 ملفاً وثغرة)
7. 💻 **ثغرات جانب العميل والمتصفح (Client-Side: XSS, CSRF, CORS, Open Redirect, Clickjacking, PostMessage)** — (12 ملفاً وثغرة)

---

## 1️⃣ 🌐 ثغرات البنية التحتية، البروكسي، والكاش (Edge, Proxy & Cache Bugs)

| #   | اسم الثغرة (English & Arabic)                                                                   | أين تجدها وفكرتها باختصار                                                                                               | الرابط المباشر للملف                                                                                    |
| --- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1   | **Path Normalization & Parser Logic (`..;/` & `static../`)**<br>كسر منطق المحرك وتطبيع المسارات | اختلاف فهم الرابط بين البروكسي الأمامي (Nginx) والمحرك الخلفي (Java Tomcat/Spring) لفتح لوحات الإدارة أو قراءة الملفات. | [[01-reconnaissance/browser-engine-and-url-tricks\|🦊 خدعة ..;/ وأسرار المتصفح]]                        |
| 2   | **Reverse Proxy Hop-by-Hop Headers**<br>التلاعب بترويسات Hop-by-Hop                             | إضافة `Connection: close, X-Forwarded-For` لإجبار البروكسي على حذف الترويسة قبل وصولها للسيرفر الخلفي وتجاوز 403.       | [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers\|01-reverse-proxy-hop-by-hop-headers]] |
| 3   | **Web Cache Poisoning**<br>تسميم ذاكرة الكاش                                                    | حقن حمولة خبيثة داخل ترويسة غير مفتاحية (`X-Forwarded-Host`) ليحفظها الكاش ويقدمها لجميع زوار الموقع.                   | [[02-edge-and-infrastructure/02-web-cache-poisoning\|02-web-cache-poisoning]]                           |
| 4   | **Web Cache Deception**<br>خداع ذاكرة الكاش                                                     | إضافة `/test.css` لرابط صفحة الحساب الشخصي لخداع الكاش وجعله يحفظ بيانات الضحية السرية كملف عام.                        | [[02-edge-and-infrastructure/03-web-cache-deception\|03-web-cache-deception]]                           |
| 5   | **HTTP Request Smuggling (CL.TE / TE.CL)**<br>تهريب طلبات HTTP                                  | إرسال طلبين متداخلين بتضارب ترويسة `Content-Length` و `Transfer-Encoding` لتسميم طلبات المستخدمين الآخرين.              | [[02-edge-and-infrastructure/04-http-request-smuggling\|04-http-request-smuggling]]                     |
| 6   | **Subdomain Takeover**<br>الاستيلاء على النطاقات الفرعية                                        | حجز خدمة سحابية محذوفة (S3, GitHub Pages, Heroku, Azure) ما زال نطاق فرعي للشركة يشير إليها بسجل CNAME.                 | [[02-edge-and-infrastructure/05-subdomain-takeover\|05-subdomain-takeover]]                             |
| 7   | **CRLF Injection & HTTP Response Splitting**<br>حقن سطر جديد وتسميم الاستجابة                   | حقن `%0d%0a` في معاملات التوجيه لإنشاء ترويسة `Set-Cookie` جديدة أو تنفيذ XSS في استجابة السيرفر.                       | [[02-edge-and-infrastructure/06-crlf-injection\|06-crlf-injection]]                                     |

---

## 2️⃣ 🔐 ثغرات المصادقة، الجلسات، والتوكنات (Authentication & Session Bugs)

### أ) ثغرات إنشاء الحساب والتسجيل (Registration Bugs)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 8 | **Role & Privilege Parameter Tampering**<br>تلاعب معاملات الصلاحيات في التسجيل | إضافة `"role":"admin"` أو `"is_admin":true` أثناء إنشاء حساب جديد. | [[03-authentication-workflow/01-registration/role-parameter-tampering\|role-parameter-tampering]] |
| 9 | **Email Verification Bypass**<br>تجاوز تفعيل البريد الإلكتروني | استخدام الحساب بدون تفعيل، أو تغيير البريد بعد التفعيل دون إعادة تحقق. | [[03-authentication-workflow/01-registration/email-verification-bypass\|email-verification-bypass]] \| [[03-authentication-workflow/01-registration/email-verification-bugs-guide\|الدليل المفصل (305 أسطر)]] |
| 10 | **Duplicate Account & Account Overwrite**<br>الحسابات المكررة والكتابة فوق حساب الضحية | التسجيل بنفس إيميل الضحية مع إضافة مسافة أو تغيير حالة الأحرف للاستيلاء على حسابه. | [[03-authentication-workflow/01-registration/duplicate-account-tricks\|duplicate-account-tricks]] |
| 11 | **Unicode Case Mapping Collision**<br>تضارب حروف اليونيكود في الإيميل | التسجيل بـ `admın@target.com` (حرف تركي) ليتحول في قاعدة البيانات إلى `admin@target.com`. | [[03-authentication-workflow/01-registration/unicode-and-mass-assignment\|unicode-and-mass-assignment]] \| [[03-authentication-workflow/01-registration/registration-full-guide\|دليل التسجيل الشامل (606 أسطر)]] |

### ب) ثغرات تسجيل الدخول وإدارة الجلسات (Login & Session Management Bugs)
| #   | اسم الثغرة (English & Arabic)                                                    | أين تجدها وفكرتها باختصار                                                  | الرابط المباشر للملف                                                                                                                                                                                                                                                                                                               |
| --- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12  | **Login Brute-Force & Account Lockout Bypass**<br>تخمين الدخول وتجاوز قفل الحساب | تخمين كلمات السر وتجاوز القفل المؤقت للحسابات.                             | [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout\|login-bruteforce-and-lockout]] \| [[03-authentication-workflow/02-login-and-sessions/login-full-guide\|دليل الدخول الشامل (479 سطراً)]]                                                                                                           |
| 13  | **Rate Limit Bypasses**<br>تجاوز حدود عدد المحاولات                              | تخطي الحظر عبر ترويسات `X-Forwarded-For` أو المسافات أو تغيير حالة الأحرف. | [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses\|rate-limit-bypasses (274 سطراً)]]                                                                                                                                                                                                                          |
| 14  | **Cookie Security & Session Fixation**<br>عيوب أمان الكوكيز وتثبيت الجلسة        | بقاء نفس رقم الجلسة قبل وبعد الدخول، أو غياب أعلام `HttpOnly` و `Secure`.  | [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation\|cookie-security-and-session-fixation]] \| [[03-authentication-workflow/02-login-and-sessions/cookie-and-session-guide\|دليل الكوكيز والجلسات (343 سطراً)]]                                                                                |
| 15  | **Broken Logout & Session Timeout Flaws**<br>عدم إبطال الجلسة بعد تسجيل الخروج   | بقاء التوكن أو الكوكي صالحاً للاستخدام في Burp حتى بعد الضغط على Logout.   | [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation\|session-timeout-and-invalidation]] \| [[03-authentication-workflow/02-login-and-sessions/logout-guide\|دليل الخروج (259 سطراً)]] \| [[03-authentication-workflow/02-login-and-sessions/session-timeout-guide\|دليل انتهاء الجلسة (607 أسطر)]] |
| 16  | **Remember-Me Token Vulnerabilities**<br>ثغرات كوكي "تذكرني"                     | فك تشفير أو توقع كوكي التذكر الدائم للوصول لحسابات المستخدمين.             | [[03-authentication-workflow/02-login-and-sessions/remember-me-guide\|remember-me-guide (241 سطراً)]]                                                                                                                                                                                                                              |

### ج) ثغرات التحقق بخطوتين (Two-Factor Authentication / 2FA / OTP Bugs)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 17 | **2FA Response Manipulation**<br>التلاعب باستجابة التحقق بخطوتين | اعتراض رد السيرفر عند إدخال كود خاطئ وتغييره من `{"success":false}` إلى `true` أو من `401` إلى `200 OK`. | [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation\|2fa-response-status-manipulation]] |
| 18 | **2FA Direct Endpoint / State Bypass**<br>تخطي خطوة 2FA بالانتقال المباشر | طلب صفحة `/dashboard` مباشرة بعد إدخال الباسورد دون المرور بصفحة الكود. | [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass\|2fa-endpoint-and-state-bypass]] |
| 19 | **2FA OTP Brute-Force & Logic Flaws**<br>تخمين كود الـ OTP وعيوب منطق 2FA | تخمين الكود المكون من 4-6 أرقام أو استخدام كود حسابك لتخطي 2FA لحساب الضحية. | [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce\|2fa-code-bruteforce]] \| [[03-authentication-workflow/03-two-factor-auth/2fa-full-guide\|الدليل الكامل لـ 2FA (329 سطراً)]] |

### د) ثغرات استعادة وتغيير كلمة المرور (Password Reset & Change Password Bugs)
| #   | اسم الثغرة (English & Arabic)                                            | أين تجدها وفكرتها باختصار                                                             | الرابط المباشر للملف                                                                                                                                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 20  | **Password Reset Host Header Poisoning**<br>تسميم رابط استعادة كلمة السر | إضافة `X-Forwarded-Host: attacker.com` ليرسل السيرفر رابط الاستعادة السري إلى سيرفرك. | [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset\|host-header-poisoning-reset]]                                                                                                                                                                                                                 |
| 21  | **Reset Token Leakage & Prediction**<br>تسريب أو توقع توكن الاستعادة     | ظهور توكن الاستعادة في استجابة الـ HTTP، أو في ترويسة `Referer` لروابط خارجية.        | [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction\|token-leakage-and-prediction]]                                                                                                                                                                                                               |
| 22  | **IDOR on Password Reset Flow**<br>تغيير كلمة سر الضحية عبر IDOR         | تغيير معامل `email` أو `user_id` في الخطوة الأخيرة من استعادة كلمة المرور.            | [[03-authentication-workflow/04-password-reset/idor-on-reset-flow\|idor-on-reset-flow]] \| [[03-authentication-workflow/04-password-reset/password-reset-full-guide\|دليل الاستعادة الشامل (378 سطراً)]] \| [[03-authentication-workflow/04-password-reset/reset-email-workflow-guide\|دليل سير عمل الإيميل (391 سطراً)]] |
| 23  | **Change Password Logic Flaws**<br>عيوب تغيير كلمة المرور داخل الحساب    | حذف حقل `current_password` أو تمرير `user_id` لمستخدم آخر عند تغيير الباسورد.         | [[03-authentication-workflow/04-password-reset/change-password-flaws\|change-password-flaws]] \| [[03-authentication-workflow/04-password-reset/change-password-guide\|دليل تغيير كلمة السر (350 سطراً)]]                                                                                                                 |

### هـ) ثغرات الهوية الموحدة وتوكنات الـ JWT (OAuth, SSO & JWT Bugs)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 24 | **OAuth Missing State & `redirect_uri` Theft**<br>ثغرات OAuth وسرقة كود الدخول | غياب معامل `state` (ربط حساب خبيث) أو التلاعب بـ `redirect_uri` لسرقة `code` أو `access_token`. | [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri\|oauth-state-and-redirect-uri]] \| [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-sso-full-guide\|دليل OAuth & SSO الشامل (391 سطراً)]] |
| 25 | **JWT Unverified Signature & `alg: none`**<br>إلغاء توقيع الـ JWT | تغيير خوارزمية التوقيع إلى `"alg":"none"` وتغيير `user_id` إلى المدير دون الحاجة للمفتاح السري. | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature\|jwt-none-alg-and-signature]] |
| 26 | **JWT Secret Cracking & Key Confusion (RS256 to HS256)**<br>كسر مفتاح JWT وتضارب الخوارزميات | كسر سر HMAC الضعيف بـ Hashcat، أو إجبار السيرفر على التحقق بالمفتاح العام كأنه مفتاح متماثل. | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking\|jwt-key-confusion-and-cracking]] \| [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-full-guide\|دليل JWT الشامل (267 سطراً)]] |
| 27 | **Refresh Token Lifecycle Bugs**<br>ثغرات دورة حياة توكن التجديد | إعادة استخدام Refresh Token القديم بعد تدويره أو عدم ارتباطه بمعرف المستخدم. | [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs\|refresh-token-lifecycle-bugs]] \| [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-tokens-guide\|دليل Refresh Tokens (252 سطراً)]] |
| 28 | **User Enumeration, Mobile Auth & Token Leaks**<br>مراجع المصادقة الإضافية الشاملة | كشف أسماء المستخدمين، مصادقة تطبيقات الموبايل، وتسريب التوكنات. | [[03-authentication-workflow/reference/web-user-enumeration-bugs\|كشف المستخدمين]] \| [[03-authentication-workflow/reference/mobile-auth-and-session-bugs\|مصادقة الموبايل]] \| [[03-authentication-workflow/reference/miscellaneous-token-leaks\|تسريب التوكنات]] \| [[03-authentication-workflow/reference/data-exposure-bugs\|كشف البيانات]] |

---

## 3️⃣ 🛡️ ثغرات الصلاحيات والتحكم بالوصول (Authorization & Access Control Bugs)

| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 29 | **IDOR / BOLA — Numeric & Path Tampering**<br>الوصول غير المصرح به عبر المعرفات الرقمية | تغيير رقم المعرف في الرابط (`/api/orders/101` ⬅️ `102`) لقراءة أو تعديل أو حذف بيانات الضحية. | [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering\|path-and-numeric-id-tampering]] \| [[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide\|الدليل الكامل لـ BOLA (392 سطراً)]] |
| 30 | **IDOR via UUID / GUID Leaks**<br>استغلال معرّفات UUID غير العشوائية أو المسربة | البحث عن UUID الضحية في الردود العامة أو الصور أو استخدام UUID v1 القابل للتوقع. | [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits\|uuid-and-guid-leak-exploits]] |
| 31 | **IDOR via HTTP Method Swapping & HPP**<br>تجاوز حماية IDOR بتبديل الطرق وتلويث المعاملات | تغيير `GET` إلى `POST` أو إرسال `?id=MY_ID&id=VICTIM_ID` أو `{"id":[1,2]}`. | [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution\|method-swapping-and-pollution]] |
| 32 | **BFLA — Broken Function Level Authorization**<br>تجاوز صلاحيات الوظائف الإدارية | استدعاء روابط ومسارات الإدارة (`/admin/users`, `/api/export`) بحساب مستخدم عادي. | [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access\|admin-endpoint-access]] \| [[04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide\|الدليل الكامل لـ BFLA (367 سطراً)]] |
| 33 | **BFLA via HTTP Verb & Header Override**<br>تجاوز حماية المسارات بترويسات التخطي | استخدام `X-Original-URL: /admin` أو `X-HTTP-Method-Override: DELETE`. | [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override\|http-verb-and-header-override]] |
| 34 | **Vertical Privilege Escalation**<br>تصعيد الصلاحيات الرأسي (من مستخدم إلى مدير) | ترقية دورك داخل المنظمة أو النظام للوصول لصلاحيات المدير الكاملة. | [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation\|vertical-privilege-escalation]] |
| 35 | **Horizontal Privilege Escalation**<br>تصعيد الصلاحيات الأفقي بين الحسابات المتماثلة | السيطرة على حسابات وأدوار زملاء بنفس مستوى صلاحيتك. | [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation\|horizontal-privilege-escalation]] |
| 36 | **Cross-Tenant & Cloud Multi-Tenant PrivEsc**<br>تصعيد الصلاحيات بين الشركات والمنظمات (SaaS) | قراءة أو تعديل بيانات شركة أخرى (Organization B) من داخل حساب شركتك (Organization A). | [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc\|cross-tenant-cloud-privesc]] \| [[04-authorization-and-access-control/03-privilege-escalation/prevesc-full-guide\|الدليل الكامل لتصعيد الصلاحيات (572 سطراً)]] |

---

## 4️⃣ 🧠 ثغرات منطق الأعمال، الأسعار، وسباق التزامن (Business Logic & Concurrency Bugs)

| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 37 | **Negative Price, Zero Amount & Negative Quantity**<br>السعر الصفري والكمية السالبة في السلة | إرسال `price: 0` أو إضافة منتج بكمية `-1` لإنقاص إجمالي الفاتورة. | [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount\|negative-price-and-zero-amount]] \| [[05-business-logic-and-workflows/reference/price-bugs-full-guide\|دليل ثغرات الأسعار الشامل (978 سطراً)]] |
| 38 | **Currency Mismatch & Decimal Rounding Flaws**<br>التلاعب بالعملات وأخطاء التقريب العشري | الدفع بعملة منخفضة القيمة (`JPY` أو `CLP`) بدلاً من `USD` بنفس الرقم، أو استغلال الكسور `0.001`. | [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding\|currency-mismatch-and-rounding]] |
| 39 | **Refund Abuse & Wallet Balance Inflation**<br>إساءة استرداد الأموال وتضخيم الرصيد | استرداد قيمة طلب ملغى أو استرداد بعملة مختلفة لمضاعفة رصيد المحفظة. | [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse\|refund-and-balance-abuse]] |
| 40 | **Multi-Step Workflow & Checkout Skipping**<br>تخطي خطوات الدفع أو التحقق | الانتقال من الخطوة 1 (إنشاء الطلب) إلى الخطوة 3 (تأكيد الطلب `/confirm`) مباشرة دون المرور بخطوة الدفع. | [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping\|multi-step-checkout-skipping]] |
| 41 | **Order Status & State Parameter Tampering**<br>التلاعب بمعامل حالة الطلب | تغيير `"status": "pending"` إلى `"status": "paid"` أو `"approved"` في طلب التحديث. | [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering\|order-status-parameter-tampering]] \| [[05-business-logic-and-workflows/reference/status-checks-full-guide\|دليل فحص الحالات الشامل (1,142 سطراً)]] |
| 42 | **Action Replay & Undo State Flaws**<br>إعادة تكرار العملية وعيوب التراجع | إعادة إرسال طلب منح مكافأة أو إلغاء جزء من باقة مجمعة مع الاحتفاظ بالخصم. | [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws\|action-replay-and-undo-flaws]] \| [[05-business-logic-and-workflows/reference/other-cases-full-guide\|الحالات المنطقية الإضافية (719 سطراً)]] |
| 43 | **Coupon Stacking & Reapplication**<br>تكديس وإعادة استخدام أكواد الخصم | تطبيق نفس الكوبون عدة مرات أو نقل الكوبون لسلة أخرى بعد تطبيقه. | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking\|coupon-reapplication-and-stacking]] |
| 44 | **Self-Referral & Infinite Loyalty Points**<br>الإحالة الذاتية وتوليد نقاط لا نهائية | دعوة نفسك بكود الإحالة أو شراء وإلغاء المنتج مع الاحتفاظ بنقاط الولاء. | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points\|self-referral-and-infinite-points]] \| [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass\|loyalty-reward-limit-bypass]] |
| 45 | **Single-Packet HTTP/2 Race Condition**<br>سباق التزامن بالرزمة الواحدة | إرسال 20-30 طلباً في نفس المللي ثانية (`Send group in parallel`) لكسر فحص الرصيد في قاعدة البيانات. | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race\|single-packet-http2-race]] |
| 46 | **Double Spend & Concurrent Limit Bypass**<br>الصرف المزدوج وتجاوز الحدود بالتوازي | صرف بطاقة هدية واحدة أو سحب الرصيد عدة مرات في نفس اللحظة. | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend\|coupon-giftcard-double-spend]] \| [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/concurrent-rate-limit-bypass\|concurrent-rate-limit-bypass]] |

---

## 5️⃣ 🚀 ثغرات واجهات الـ API والويب الحديث (API, GraphQL, WebSockets & Modern Web Bugs)

| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 47 | **Improper Inventory & Shadow APIs (`API9:2023`)**<br>المسارات المخفية والإصدارات القديمة | استبدال `/api/v3/` بـ `/api/v1/` أو `/api/beta/` للوصول لإصدارات قديمة تفتقر للحماية. | [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning\|hidden-routes-and-versioning]] |
| 48 | **Mass Assignment (`API3:2023`)**<br>حقن الخصائص والمعاملات في JSON | إضافة حقول غير معروضة في الواجهة (`"is_admin":true`, `"plan":"pro"`) في طلبات `POST / PUT / PATCH`. | [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection\|mass-assignment-json-injection]] \| [[06-api-and-modern-web/01-rest-api/mass-assignment-full-guide\|الدليل الكامل (574 سطراً)]] |
| 49 | **Excessive Data Exposure & BOPLA (`API3:2023`)**<br>كشف البيانات الزائدة في ردود الـ API | إرجاع الـ API لبيانات حساسة في ملف الـ JSON لا تظهر في شاشة الموقع العادية. | [[06-api-and-modern-web/01-rest-api/excessive-data-exposure\|excessive-data-exposure]] \| [[06-api-and-modern-web/01-rest-api/bopla-combined-testing\|bopla-combined-testing]] |
| 50 | **Secondary-Context Path Traversal & CSPT (`API10 & API4`)**<br>تخطي المسارات في سياق الـ API الخلفي والعميل | حقن `../../internal/admin` داخل معرف عادي ليطلبه السيرفر الأمامي من ميكروسيرفس داخلي آخر. | [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt\|secondary-context-and-cspt]] |
| 51 | **GraphQL Introspection Schema Leak**<br>تسريب مخطط قاعدة بيانات GraphQL | إرسال استعلام `__schema` لاستخراج كافة الـ Queries والـ Mutations الخفية. | [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks\|introspection-and-schema-leaks]] |
| 52 | **GraphQL Batching Attacks & Auth Bypass**<br>هجمات التجميع وتجاوز Rate Limit في GraphQL | إرسال 500 عملية تسجيل دخول أو فحص OTP داخل مصفوفة JSON في طلب HTTP واحد. | [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass\|batch-queries-auth-bypass]] |
| 53 | **GraphQL Circular Nested Query DoS**<br>إيقاف الخدمة بالاستعلامات الدائرية المتداخلة | استغلال العلاقات المتكررة (`user -> friends -> user`) لاستهلاك موارد السيرفر بالكامل. | [[06-api-and-modern-web/02-graphql/nested-query-dos\|nested-query-dos]] |
| 54 | **Cross-Site WebSocket Hijacking (CSWSH)**<br>اختطاف جلسات الويب سوكيت الحية | فتح اتصال WebSocket مع السيرفر من موقع خارجي لسرقة المحادثات والبيانات الحية لغياب فحص `Origin`. | [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking\|cross-site-websocket-hijacking]] \| [[06-api-and-modern-web/03-websockets/websocket-bugs-full-guide\|دليل WebSocket الكامل (252 سطراً)]] |
| 55 | **WebSocket Frame Injection**<br>حقن الإطارات في قنوات WebSocket | حقن XSS أو SQLi أو IDOR داخل رسائل الـ WebSocket الحية. | [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection\|unauthenticated-frames-and-injection]] |
| 56 | **Prototype Pollution (Client & Server-Side to RCE)**<br>تسميم النموذج الأولي في JavaScript و Node.js | حقن `__proto__` أو `constructor.prototype` لتغيير خصائص النظام والوصول لـ DOM XSS أو RCE. | [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution\|prototype-pollution]] |

---

## 6️⃣ 🖥️ ثغرات جانب الخادم الحرجة (Server-Side Critical Vulnerabilities)

### أ) تزوير الطلبات من جانب الخادم (SSRF Bugs)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 57 | **Cloud Metadata SSRF (`169.254.169.254`)**<br>سرقة مفاتيح السحابة عبر SSRF | إجبار السيرفر على طلب عنوان الميتاداتا في AWS/GCP/Azure لسحب مفاتيح الإدارة السحابية. | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254\|cloud-metadata-169-254]] |
| 58 | **SSRF Filter Bypass & DNS Rebinding**<br>تجاوز فلاتر SSRF وترميز الـ IP | استخدام `2130706433` أو `127.1` أو `nip.io` أو `rbndr.us` أو إعادة التوجيه 302 لتخطي الحظر. | [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding\|ip-encoding-and-dns-rebinding]] |
| 59 | **Blind / Out-of-Band SSRF**<br>ثغرات SSRF العمياء عبر Collaborator | رصد اتصالات DNS و HTTP الصادرة من السيرفر الداخلي إلى Burp Collaborator. | [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator\|blind-ssrf-collaborator]] |
| 60 | **Headless Chrome & PDF Generator SSRF / LFI**<br>استغلال مولدات الفواتير والتقارير PDF | حقن `<iframe src="http://169.254.169.254/...">` أو `<script>` داخل النص الذي يتحول إلى ملف PDF. | [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf\|pdf-generators-headless-chrome-ssrf]] |

### ب) حقن قواعد البيانات (SQL & NoSQL Injection Bugs)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 61 | **Union & Error-Based SQL Injection**<br>الحقن المباشر والقائم على الأخطاء | كسر استعلام SQL بـ `'` واستخدام `UNION SELECT` أو دوال الخطأ (`extractvalue`) لسحب الجداول. | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli\|union-and-error-based-sqli]] |
| 62 | **Blind Boolean & Time-Based SQL Injection**<br>الحقن الأعمى المنطقي والزمني | استخراج البيانات عبر مقارنة الشروط (`AND 1=1`) أو تأخير استجابة السيرفر (`SLEEP(10)` / `pg_sleep(10)`). | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli\|blind-and-time-based-sqli]] |
| 63 | **NoSQL & MongoDB Operator Injection**<br>حقن مشغلات NoSQL في MongoDB | حقن `{"$ne": null}` أو `{"$regex": "^a.*"}` أو `$where` لتجاوز الدخول وسحب كلمات السر. | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection\|nosql-json-operator-injection]] |

### ج) رفع الملفات، قراءة ملفات النظام، وتنفيذ الأوامر (File Upload, LFI, RCE, SSTI, Deserialization, XXE)
| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 64 | **Unrestricted File Upload & Extension Bypasses**<br>رفع شل وتجاوز فلاتر الامتدادات و MIME | رفع ملف `.php` أو `.phtml` أو `.jsp` أو `.htaccess` مع تزوير `Content-Type: image/jpeg`. | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses\|extension-and-mime-bypasses]] |
| 65 | **Image Polyglot & SVG XSS / XXE Upload**<br>الملفات الهجينة وحقن صور SVG | رفع صورة `.svg` تحتوي على كود `<script>` (Stored XSS) أو كيان XML خارجي (XXE). | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss\|polyglot-and-svg-xss]] |
| 66 | **Path Traversal & Local File Inclusion (LFI to RCE)**<br>تخطي المسارات وتضمين الملفات المحلية | استخدام `../../../../etc/passwd` أو `php://filter` أو تسميم السجلات (Log Poisoning) لقراءة الملفات والوصول لـ RCE. | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi\|path-traversal-and-lfi]] |
| 67 | **OS Command Injection (RCE)**<br>حقن أوامر نظام التشغيل | إلحاق `; id` أو `$(sleep 10)` أو `| nslookup` بالمدخلات التي تمررها الدوال إلى شل النظام. | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection\|os-command-injection]] |
| 68 | **Server-Side Template Injection (SSTI to RCE)**<br>حقن محركات القوالب (Jinja2, Twig, FreeMarker, Spring) | حقن `{{7*7}}` أو `${7*7}` في القوالب والانتقال منها لتنفيذ أوامر النظام الكاملة. | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig\|template-injection-jinja-twig]] |
| 69 | **Insecure Deserialization (Java, PHP, Python Pickle)**<br>إلغاء التسلسل غير الآمن المؤدي لـ RCE | التلاعب بالكائنات المسلسلة (`rO0AB` في Java، `O:4:` في PHP، و Pickle في Python) لتنفيذ أوامر عن بُعد. | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization\|insecure-deserialization]] |
| 70 | **XML External Entity (XXE Injection)**<br>حقن الكيانات الخارجية في XML وملفات Excel `.xlsx` | حقن `<!ENTITY xxe SYSTEM "file:///etc/passwd">` في طلبات XML أو داخل ملفات `.xlsx` و `.docx`. | [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection\|xxe-injection]] |

---

## 7️⃣ 💻 ثغرات جانب العميل والمتصفح (Client-Side Vulnerabilities)

| # | اسم الثغرة (English & Arabic) | أين تجدها وفكرتها باختصار | الرابط المباشر للملف |
|---|---|---|---|
| 71 | **Reflected Cross-Site Scripting (Reflected XSS)**<br>حقن الجافاسكريبت المنعكس | حقن كود JS في معامل رابط أو حقل بحث ينعكس فوراً في استجابة الصفحة. | [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology\|reflected-xss-methodology]] \| [[08-client-side-vulnerabilities/01-xss/xss-full-guide\|الدليل الكامل لـ XSS (972 سطراً)]] |
| 72 | **Stored Cross-Site Scripting (Stored / Blind XSS)**<br>حقن الجافاسكريبت المخزن في قاعدة البيانات | حفظ حمولة XSS في الاسم أو التعليقات أو تذاكر الدعم لتنفذ في متصفح كل من يفتح الصفحة (أو لوحة الإدارة). | [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology\|stored-xss-methodology]] |
| 73 | **DOM-Based Cross-Site Scripting (DOM XSS)**<br>ثغرات XSS في كائنات الـ DOM | انتقال المدخلات من مصدر (مثل `location.search`) إلى مصب خطير (`innerHTML`, `eval`) داخل ملفات JS. | [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks\|dom-xss-sources-and-sinks]] |
| 74 | **XSS WAF Bypass & Polyglot Payloads**<br>تجاوز الجدران النارية WAF وترسانة الحمولات | أكثر من 1,000 سطر من حمولات XSS المشفرة والمصممة لتجاوز Cloudflare و Akamai و Imperva. | [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads\|waf-bypass-and-payloads]] \| [[08-client-side-vulnerabilities/01-xss/xss-payloads-full\|ترسانة الحمولات الكاملة (1,041 سطراً)]] |
| 75 | **PostMessage DOM Vulnerabilities**<br>ثغرات التخاطب بين النوافذ `window.postMessage` | إرسال رسالة خبيثة لمستمع `addEventListener("message")` لتنفيذ DOM XSS أو سرقة توكنات OAuth/JWT. | [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities\|postmessage-vulnerabilities]] |
| 76 | **CORS Misconfiguration**<br>أخطاء تهيئة مشاركة الموارد عبر النطاقات | انعكاس ترويسة `Origin: https://evil.com` أو `Origin: null` مع `Access-Control-Allow-Credentials: true` لسرقة بيانات الحساب. | [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits\|cors-null-and-subdomain-exploits]] |
| 77 | **CSRF & SameSite Cookie Bypasses**<br>تزوير الطلبات عبر المواقع وتجاوز SameSite | تنفيذ عمليات حساسة نيابة عن الضحية بحذف التوكن أو تغيير الطريقة إلى `GET` أو `text/plain`. | [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|samesite-and-csrf-bypasses]] |
| 78 | **Open Redirect & OAuth Token Stealing**<br>إعادة التوجيه المفتوح وسرقة توكنات الدخول | استغلال معامل `?redirect=` لتحويل الضحية لموقع خارجي أو سرقة كود تفعيل OAuth من ترويسة `Referer` أو الرابط. | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing\|open-redirect-oauth-stealing]] |
| 79 | **Clickjacking (UI Redressing)**<br>اختطاف النقرات عبر الإطارات الشفافة | وضع صفحة حساسة تفتقر لـ `X-Frame-Options` داخل `iframe` شفاف لخداع الضحية بالنقر على زر خفي. | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing\|clickjacking-poc-framing]] |

