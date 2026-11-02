> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/save|🧠 save (المشاهد البصرية)]] / [[0000x/bugs0xs|🐞 فهرس جميع الثغرات (bugs0xs)]]

---

# 🧠 `save2.md` — قاموس الثغرات الشامل: التعريف، أين تجدها، وبصمات الـ Request والـ Response

> **طريقة القراءة المريحة (بطاقات نصية متتالية):**  
> بدلاً من الجداول العريضة المرهقة للقراءة، تم ترتيب جميع ثغرات المشروع الـ 79 على شكل **نصوص وبطاقات واضحة تحت بعضها البعض**.  
> لكل ثغرة تجد:
> - **📖 التعريف**: ما هي الثغرة برمجياً ومنطقياً في سطرين.
> - **🎯 أين تجدها؟**: الوظائف والأنظمة والتقنيات التي تعيش فيها.
> - **📡 في الـ Request**: المعاملات، الترويسات، وشكل الطلب الذي تبحث عنه.
> - **📥 في الـ Response**: أكواد الرد، رسائل الخطأ، وتغير سلوك السيرفر.
> - **🔗 رابط الملف**: الانتقال المباشر للشرح والـ Payloads في مشروعك.

---

## 1️⃣ 🌐 ثغرات البنية التحتية، البروكسي، والكاش (Edge, Proxy & Cache)

### 1. Path Normalization & Parser Logic (`..;/` & `static../`)
* **📖 التعريف**: اختلاف في تفسير وتطبيع المسارات بين البروكسي الأمامي (Nginx/WAF) والمحرك الخلفي (Java Tomcat/Spring). البروكسي يظن أنك تطلب مساراً عادياً بينما المحرك الداخلي يفسر `..;/` كرجوع للمجلد السابق.
* **🎯 أين تجدها؟**: أي موقع يعمل بـ Java (Spring Boot / Tomcat) أو Nginx خلف Reverse Proxy، وخاصة لوحات الإدارة ومسارات `/admin` و `/api/internal` التي ترجع `403`.
* **📡 في الـ Request**: مسارات تحتوي فواصل منقوطة مثل `GET /admin/..;/users` أو `GET /api/..;/manage` أو تكرار `static../`.
* **📥 في الـ Response**: تحول الرد من `403 Forbidden` إلى `200 OK` وظهور لوحة الإدارة أو الملف الحساس!
* **🔗 رابط الملف**: [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/]]

---

### 2. Reverse Proxy Hop-by-Hop Headers
* **📖 التعريف**: معيار HTTP/1.1 يسمح بتحديد ترويسات داخل ترويسة `Connection:` ليقوم البروكسي بحذفها قبل إرسال الطلب للسيرفر الداخلي.
* **🎯 أين تجدها؟**: عندما يضع المطور بروكسي يعتمد على ترويسات مثل `X-Forwarded-For` أو `X-Authenticated-User` لفرض قيود أو حظر.
* **📡 في الـ Request**: إرسال ترويسة `Connection: close, X-Forwarded-For` أو `Connection: keep-alive, X-Custom-Auth`.
* **📥 في الـ Response**: إزالة الحظر فجأة ودخول الصفحة (`403` ⬅️ `200`) لأن البروكسي قام بحذف ترويسة التحقق بنفسه!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01-reverse-proxy-hop-by-hop-headers]]

---

### 3. Web Cache Poisoning
* **📖 التعريف**: التلاعب بترويسة "غير مفتاحية" (Unkeyed Header) يعكسها السيرفر في الصفحة، فيقوم خادم الكاش (CDN) بحفظ نسختك الخبيثة وتقديمها لكل زوار الموقع.
* **🎯 أين تجدها؟**: المواقع التي تستخدم شبكات CDN (Cloudflare, Akamai, Fastly, Varnish) على صفحات الويب والمقالات وملفات الجافاسكريبت.
* **📡 في الـ Request**: ترويسات غير قياسية تنعكس في الصفحة مثل `X-Forwarded-Host: evil.com` أو `X-Host: evil.com`.
* **📥 في الـ Response**: ظهور ترويسة `X-Cache: HIT` أو `CF-Cache-Status: HIT` وانعكاس `evil.com` داخل كود الـ HTML لكل الزوار!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/02-web-cache-poisoning|02-web-cache-poisoning]]

---

### 4. Web Cache Deception
* **📖 التعريف**: خداع خادم الكاش ليحفظ صفحة ديناميكية خاصة بمستخدم معين على أنها ملف ثابت عام (مثل CSS أو JS) بسبب سوء تطابق المسارات.
* **🎯 أين تجدها؟**: صفحات الإعدادات والملف الشخصي التي تقبل نصوصاً إضافية في المسار (`/account/profile`).
* **📡 في الـ Request**: إضافة اسم ملف ثابت وهمي لنهاية المسار الشخصي: `GET /account/settings/test.css`.
* **📥 في الـ Response**: كود `200 OK` وترويسة `X-Cache: HIT`، وعند فتح الرابط في متصفح خفي تجد بيانات الضحية محفوظة في الكاش العام!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/03-web-cache-deception|03-web-cache-deception]]

---

### 5. HTTP Request Smuggling
* **📖 التعريف**: اختلاف الخادم الأمامي (Front-end) والخادم الخلفي (Back-end) في تحديد نهاية الطلب بسبب تضارب ترويستي `Content-Length` و `Transfer-Encoding`.
* **🎯 أين تجدها؟**: البنى التحتية الكبيرة التي تحتوي على موازنات أحمال (Load Balancers) وسيرفرات داخلية متعددة.
* **📡 في الـ Request**: طلب POST يحتوي على `Transfer-Encoding: chunked` وترويسة `Content-Length` بأحجام متضاربة في نفس الطلب.
* **📥 في الـ Response**: تأخير غير طبيعي (Timeout)، أو ظهور ردود طلبات مستخدمين آخرين في ردك، أو أخطاء `404` غير مبررة للطلبات المتتالية.
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/04-http-request-smuggling|04-http-request-smuggling]]

---

### 6. Subdomain Takeover
* **📖 التعريف**: وجود سجل DNS (مثل CNAME) يشير إلى خدمة سحابية خارجية (S3, GitHub, Heroku, Azure, Shopify) تم حذفها، فيقوم المهاجم بحجزها باسمه.
* **🎯 أين تجدها؟**: النطاقات الفرعية القديمة أو المهجورة المكتشفة في مرحلة الاستطلاع (Recon).
* **📡 في الـ Request**: طلب النطاق الفرعي عبر المتصفح أو بأمر `curl -I https://sub.target.com`.
* **📥 في الـ Response**: أخطاء المنصات الشهيرة مثل: `NoSuchBucket` (AWS S3)، `There isn't a GitHub Pages site here`، `404 Not Found`.
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/05-subdomain-takeover|05-subdomain-takeover]]

---

### 7. CRLF Injection & Response Splitting
* **📖 التعريف**: حقن محارف نهاية السطر (`\r\n` أو `%0d%0a`) داخل مدخل يظهر في ترويسات الاستجابة، مما يقسم الاستجابة لإنشاء كوكيز جديدة أو تشغيل XSS.
* **🎯 أين تجدها؟**: معاملات إعادة التوجيه (`?url=`, `?redirect=`) وضبط اللغة أو الكوكيز.
* **📡 في الـ Request**: إرسال مدخل يحتوي على `%0d%0aSet-Cookie:admin=1` أو `%0d%0a%0d%0a<script>alert(1)</script>`.
* **📥 في الـ Response**: ظهور ترويسة جديدة في الرد (`Set-Cookie: admin=1`) أو كسر الترويسات وظهور كود HTML في جسم الرد!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/06-crlf-injection|06-crlf-injection]]

---

## 2️⃣ 🔐 ثغرات المصادقة، الجلسات، والتوكنات (Authentication & Sessions)

### 8. Role Parameter Tampering in Registration
* **📖 التعريف**: ثقة كود السيرفر بما يرسله المتصفح في جسم الطلب لتحديد رتبة الحساب وصلاحياته أثناء إنشاء الحساب.
* **🎯 أين تجدها؟**: نماذج التسجيل وإنشاء حساب جديد (`POST /api/register`, `/signup`).
* **📡 في الـ Request**: إضافة حقول للصلاحيات داخل JSON: `{"email":"...","password":"...","role":"admin","is_admin":true}`.
* **📥 في الـ Response**: رد `201 Created` يحتوي على بيانات المستخدم الجديد مع ظهور `"role": "admin"`!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/role-parameter-tampering|role-parameter-tampering]]

---

### 9. Email Verification Bypass
* **📖 التعريف**: إمكانية استخدام مميزات الحساب أو تسجيل الدخول دون تأكيد ملكية البريد الإلكتروني، أو تزوير باراميتر التحقق.
* **🎯 أين تجدها؟**: التطبيقات التي تشترط تفعيل الحساب عبر رسالة بريد إلكتروني قبل السماح بالاستخدام.
* **📡 في الـ Request**: تسجيل حساب دون فتح الرابط وطلب `/dashboard` مباشرة، أو تعديل `{"verified": true}` في طلب الإنشاء أو تغيير البريد.
* **📥 في الـ Response**: وصول كامل ومباشر لكافة وظائف الموقع دون ظهور صفحة "رجاءً فعّل بريدك".
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/email-verification-bypass|email-verification-bypass]]

---

### 10. Duplicate Account & Overwrite
* **📖 التعريف**: خلل في فحص تطابق البريد الإلكتروني يسمح بتسجيل حساب مطابق لحساب الضحية يكتب فوق بياناته ويلغي كلمة سره.
* **🎯 أين تجدها؟**: بوابات التسجيل التي تدمج بين التسجيل العادي والتسجيل السريع عبر Google/Social Login.
* **📡 في الـ Request**: التسجيل بإيميل الضحية مع مسافة `victim@target.com ` أو التسجيل عبر OAuth بنفس الإيميل دون إدخال الباسورد.
* **📥 في الـ Response**: نجاح التسجيل واستبدال حساب الضحية بحسابك، أو تسجيل الدخول بحسابه مباشرة!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/duplicate-account-tricks|duplicate-account-tricks]]

---

### 11. Unicode Case Mapping Collision
* **📖 التعريف**: تحويل خادم الويب وحافظة الحروف لقاعدة البيانات لحروف يونيكود معينة إلى حروف إنجليزية عادية عند مقارنتها (مثل الحرف التركي `ı` الصغير الذي يتحول إلى `I` الكبير).
* **🎯 أين تجدها؟**: نماذج التسجيل واستعادة كلمة المرور المعتمدة على أسماء المستخدمين والإيميلات.
* **📡 في الـ Request**: التسجيل ببريد إلكتروني يحتوي على حرف يونيكود: `admın@target.com` (حرف i بدون نقطة).
* **📥 في الـ Response**: وصول كود تأكيد أو رابط استعادة كلمة المرور الخاص بحساب `admin@target.com` الأصلي إلى بريدك!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/unicode-and-mass-assignment|unicode-and-mass-assignment]]

---

### 12. Login Brute-Force & Account Lockout Bypass
* **📖 التعريف**: غياب حماية منع التخمين المتكرر لكلمات المرور أو إمكانية تخطي قفل الحساب بعد عدد محاولات فاشلة.
* **🎯 أين تجدها؟**: صفحات تسجيل الدخول (`POST /login`, `/api/auth/login`).
* **📡 في الـ Request**: إرسال 100 طلب POST مع كلمات مرور مختلفة لنفس المستخدم دون وجود Captcha أو حظر.
* **📥 في الـ Response**: استمرار السيرفر في الرد بـ `401 Unauthorized` دون التحول لـ `429 Too Many Requests` أو قفل الحساب.
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|login-bruteforce-and-lockout]]

---

### 13. Rate Limit Bypasses
* **📖 التعريف**: تجاوز عدادات الحماية التي تحسب عدد الطلبات عبر خداع السيرفر بأن الطلبات قادمة من مصادر مختلفة.
* **🎯 أين تجدها؟**: تسجيل الدخول، طلب أكواد OTP، نماذج إرسال الرسائل وتذاكر الدعم.
* **📡 في الـ Request**: إضافة ترويسات IP وهمية: `X-Forwarded-For: 127.0.0.1`، تدوير الـ IP، أو إضافة مسافات وأحرف كبيرة للمدخل.
* **📥 في الـ Response**: إعادة السيرفر لتصفير العداد والرد بـ `200` أو `401` بدلاً من رمز الحظر `429`.
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|rate-limit-bypasses]]

---

### 14. Cookie Security & Session Fixation
* **📖 التعريف**: إجبار الضحية على استخدام معرف جلسة محدد مسبقاً، أو إهمال المطور لوضع أعلام أمان الكوكيز الأساسية.
* **🎯 أين تجدها؟**: ترويسة `Set-Cookie` في ردود تسجيل الدخول وصفحات الحساب.
* **📡 في الـ Request**: إرسال معرف الجلسة `session_id=attacker_value` قبل تسجيل الدخول ثم فحص هل تغير بعد الدخول.
* **📥 في الـ Response**: ثبات نفس المعرف بعد الدخول (Session Fixation)، أو غياب علم `HttpOnly` أو `Secure` عن الكوكي.
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation|cookie-security-and-session-fixation]]

---

### 15. Broken Logout & Session Timeout
* **📖 التعريف**: الاكتفاء بمسح الكوكي من متصفح العميل دون إبطال الجلسة في قاعدة بيانات السيرفر عند الضغط على Logout.
* **🎯 أين تجدها؟**: زر تسجيل الخروج (`/logout`) والجلسات المتروكة لفترة طويلة.
* **📡 في الـ Request**: إعادة إرسال نفس الكوكي أو التوكن القديم عبر Burp Repeater لطلب بيانات المستخدم بعد تسجيل الخروج.
* **📥 في الـ Response**: رد السيرفر بـ `200 OK` واستمرار عمل الحساب بالتوكن القديم كأنه لم يسجل خروجه أبداً!
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation|session-timeout-and-invalidation]]

---

### 16. Remember-Me Token Vulnerabilities
* **📖 التعريف**: استخدام خوارزميات ضعيفة أو تشفير قابل للتوقع في كوكي تذكر تسجيل الدخول الدائم.
* **🎯 أين تجدها؟**: خيار "تذكرني" (`Remember Me`) في صفحة الدخول.
* **📡 في الـ Request**: فحص قيمة كوكي `remember_me` التي تبدأ بتشفير Base64 أو قيم هاش MD5.
* **📥 في الـ Response**: فك تشفير الكوكي يكشف تركيبة مثل `username:timestamp` تتيح لك تزوير كوكي للمدير والدخول فوراً!
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/remember-me-guide|remember-me-guide]]

---

### 17. 2FA Response Manipulation
* **📖 التعريف**: اعتماد التطبيق على رد السيرفر لفتح الصفحة للعميل دون تحقق أمني مستقل في الجلسة بالخلفية.
* **🎯 أين تجدها؟**: شاشات إدخال رمز التحقق بخطوتين (`/verify-otp`, `/2fa`).
* **📡 في الـ Request**: إرسال رمز خاطئ مثل `000000` واعتراض الرد في Burp Intercept.
* **📥 في الـ Response**: استبدال الرد من `{"success":false}` إلى `{"success":true}` أو من `401` إلى `200 OK` فيفتح الحساب!
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|2fa-response-status-manipulation]]

---

### 18. 2FA Direct Endpoint Bypass
* **📖 التعريف**: إنشاء جلسة المستخدم وتفعيلها فور إدخال كلمة السر دون اشتراط التحقق من الـ OTP، مما يتيح القفز للوحة التحكم مباشرة.
* **🎯 أين تجدها؟**: مسار تسجيل الدخول المكون من مرحلتين منفصلتين.
* **📡 في الـ Request**: إدخال الباسورد الصحيح، ثم تجاهل طلب الـ OTP والذهاب مباشرة لمسار `GET /dashboard` أو `GET /api/me`.
* **📥 في الـ Response**: عودة الصفحة الرئيسية واستجابة `200 OK` وتخطي حماية الـ 2FA بالكامل!
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass|2fa-endpoint-and-state-bypass]]

---

### 19. 2FA OTP Brute-Force & Logic Flaws
* **📖 التعريف**: غياب حد المحاولات على كود التحقق المكون من 4 أو 6 أرقام، أو قبول السيرفر لكود حسابك على حساب الضحية.
* **🎯 أين تجدها؟**: واجهات التحقق عبر SMS أو البريد الإلكتروني.
* **📡 في الـ Request**: تخمين الكود من 0000 إلى 9999 عبر Intruder، أو استبدال `user_id` بمعرف الضحية في طلب فحص الكود.
* **📥 في الـ Response**: كود `200 OK` عند الوصول للرقم الصحيح، أو قبول الكود وتفعيل الحساب!
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce|2fa-code-bruteforce]]

---

### 20. Password Reset Host Header Poisoning
* **📖 التعريف**: قيام السيرفر ببناء رابط استعادة كلمة المرور المرسل في البريد اعتماداً على ترويسة `Host` التي يرسلها المستخدم.
* **🎯 أين تجدها؟**: صفحة "نسيت كلمة المرور" (`POST /forgot-password`).
* **📡 في الـ Request**: تغيير الترويسة في الطلب: `Host: attacker.com` أو إضافة `X-Forwarded-Host: attacker.com`.
* **📥 في الـ Response**: استلام بريد استعادة كلمة السر وفيه الرابط: `https://attacker.com/reset?token=XYZ` لسرقة التوكن!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|host-header-poisoning-reset]]

---

### 21. Reset Token Leakage & Prediction
* **📖 التعريف**: كشف توكن استعادة كلمة المرور في استجابة HTTP أو تسريبه لمواقع الطرف الثالث عبر ترويسة `Referer`.
* **🎯 أين تجدها؟**: رد طلب طلب استعادة كلمة المرور، أو صفحة إدخال الباسورد الجديد التي تحمّل صوراً أو نصوصاً خارجية.
* **📡 في الـ Request**: فحص رد طلب `POST /forgot-password` أو الضغط على رابط خارجي في صفحة الاستعادة.
* **📥 في الـ Response**: ظهور التوكن في جسم الرد `{"reset_token": "..."}` أو تسريبه في ترويسة `Referer: ...?token=XYZ`.
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|token-leakage-and-prediction]]

---

### 22. IDOR on Password Reset Flow
* **📖 التعريف**: عدم ربط توكن الاستعادة بهوية صاحب الحساب، مما يسمح بتغيير كلمة سر الضحية باستخدام التوكن الصادر لحسابك.
* **🎯 أين تجدها؟**: الخطوة الأخيرة في استعادة كلمة المرور (`POST /api/reset-password`).
* **📡 في الـ Request**: إرسال توكن حسابك مع إيميل الضحية: `{"token": "MY_TOKEN", "email": "victim@target.com", "new_password": "123"}`.
* **📥 في الـ Response**: نجاح تغيير كلمة مرور الضحية (`200 OK`) لأن السيرفر فحص صلاحية التوكن فقط دون فحص مالكه!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/idor-on-reset-flow|idor-on-reset-flow]]

---

### 23. Change Password Logic Flaws
* **📖 التعريف**: السماح بتغيير كلمة المرور من داخل إعدادات الحساب دون طلب كلمة المرور القديمة أو مع إمكانية التلاعب بمعرف المستخدم.
* **🎯 أين تجدها؟**: صفحة الملف الشخصي ⬅️ الأمان ⬅️ تغيير كلمة المرور.
* **📡 في الـ Request**: حذف حقل `current_password` من الطلب، أو تغيير `user_id` إلى معرف مستخدم آخر.
* **📥 في الـ Response**: استجابة `200 OK` وتغيير كلمة السر بنجاح دون إدخال كلمة السر الحالية!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/change-password-flaws|change-password-flaws]]

---

### 24. OAuth Missing State & `redirect_uri` Theft
* **📖 التعريف**: غياب معامل `state` لحماية تدفق OAuth من هجمات CSRF، أو قبول السيرفر لرابط تحويل خارجي لسرقة كود الدخول.
* **🎯 أين تجدها؟**: أزرار الدخول عبر المنصات الاجتماعية (Google / Facebook / GitHub).
* **📡 في الـ Request**: رابط التفويض يفتقر لمعامل `state=`، أو استبدال `redirect_uri=https://target.com` برابط خارجي `evil.com`.
* **📥 في الـ Response**: تحويل الضحية إلى موقع المهاجم ومعه كود الدخول: `https://evil.com/?code=AUTH_CODE` وسرقة الحساب!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|oauth-state-and-redirect-uri]]

---

### 25. JWT Unverified Signature & `alg: none`
* **📖 التعريف**: قبول السيرفر لتوكنات JWT دون التحقق من صحة التوقيع الرقمي أو عند ضبط خوارزمية التوقيع على `"alg":"none"`.
* **🎯 أين تجدها؟**: جميع استدعاءات الـ API التي تستخدم ترويسة `Authorization: Bearer eyJ...`.
* **📡 في الـ Request**: فك تشفير التوكن، تعديل الترويسة إلى `"alg":"none"`، وتعديل المعرف إلى المدير، وحذف التوقيع بعد النقطة الثانية.
* **📥 في الـ Response**: قبول السيرفر للتوكن المعدل وعودة الرد بـ `200 OK` مع صلاحيات إدارية كاملة!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|jwt-none-alg-and-signature]]

---

### 26. JWT Secret Cracking & Key Confusion
* **📖 التعريف**: استخدام سر ضعيف لتوقيع HMAC يسهل تخمينه، أو استغلال تضارب الخوارزميات (تحويل توكن RS256 إلى HS256 موقع بالمفتاح العام).
* **🎯 أين تجدها؟**: توكنات JWT الموقعة بخوارزميات متماثلة أو غير متماثلة.
* **📡 في الـ Request**: توقيع التوكن بمفتاح السيرفر العام بعد تحويل الخوارزمية لـ HS256، أو كسره بـ Hashcat.
* **📥 في الـ Response**: نجاح التحقق من التوقيع المزور والوصول لصلاحيات الحساب المستهدف!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|jwt-key-confusion-and-cracking]]

---

### 27. Refresh Token Lifecycle Bugs
* **📖 التعريف**: عدم إلغاء توكن التجديد (Refresh Token) بعد استخدامه مرة واحدة، مما يسمح بإعادة استخدامه للأبد أو استخدامه لحساب آخر.
* **🎯 أين تجدها؟**: نقطة نهاية تجديد الجلسة (`POST /api/auth/refresh`).
* **📡 في الـ Request**: إرسال نفس الـ Refresh Token القديم عدة مرات، أو إرساله مع التلاعب بمعرف المستخدم.
* **📥 في الـ Response**: استمرار السيرفر في توليد Access Tokens جديدة صالحة للاستخدام بلا توقف!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|refresh-token-lifecycle-bugs]]

---

### 28. User Enumeration & Data Leaks
* **📖 التعريف**: كشف الحسابات المسجلة في الموقع بسبب اختلاف رسائل الخطأ أو أوقات الاستجابة في بوابات الدخول والاستعادة.
* **🎯 أين تجدها؟**: شاشات تسجيل الدخول، استعادة كلمة المرور، ونماذج التحقق من الإيميل.
* **📡 في الـ Request**: إرسال بريد مستخدم مسجل ومقارنته ببريد وهمي غير مسجل.
* **📥 في الـ Response**: ظهور رسالة: `"User exists"` أو `"Password incorrect"` للإيميل الحقيقي، مقابل `"User not found"` للوهمي!
* **🔗 رابط الملف**: [[03-authentication-workflow/reference/web-user-enumeration-bugs|كشف المستخدمين]]

---

## 3️⃣ 🛡️ ثغرات الصلاحيات والتحكم بالوصول (IDOR / BOLA, BFLA & PrivEsc)

### 29. IDOR / BOLA — Numeric & Path Tampering
* **📖 التعريف**: فشل السيرفر في التحقق من أن المستخدم صاحب الطلب يملك الصلاحية للوصول للمورد المطلوب عبر المعرف الرقمي في المسار.
* **🎯 أين تجدها؟**: أي مسار API يحتوي على أرقام أو معرفات: `/api/orders/105`, `/invoices/99`, `/users/42`.
* **📡 في الـ Request**: تغيير الرقم: طلب `GET /api/documents/1001` ثم تغييره إلى `1002`.
* **📥 في الـ Response**: كود `200 OK` وعودة وثيقة أو فاتورة أو بيانات تخص مستخدماً آخر بالكامل!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|path-and-numeric-id-tampering]]

---

### 30. IDOR via UUID / GUID Leaks
* **📖 التعريف**: صعوبة تخمين معرّفات الـ UUID يتم حلها باستخراج UUID الضحية من استجابات عامة أخرى (مثل التعليقات أو الصور) واستخدامه في المسارات الخاصة.
* **🎯 أين تجدها؟**: التطبيقات التي تستخدم معرفات معقدة بدلاً من الأرقام التسلسلية (`/api/users/a5e8-4b21...`).
* **📡 في الـ Request**: البحث عن UUID الضحية في ردود أخرى ووضعه في مسار خاص: `DELETE /api/users/VICTIM_UUID`.
* **📥 في الـ Response**: نجاح قراءة أو تعديل أو حذف بيانات الضحية (`200 OK`) رغم تعقيد المعرف!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|uuid-and-guid-leak-exploits]]

---

### 31. IDOR via Method Swapping & HPP
* **📖 التعريف**: تجاوز حماية الـ IDOR بتغيير نوع طلب HTTP أو تلويث المعاملات بإرسال المعرف مرتين.
* **🎯 أين تجدها؟**: المسارات التي تمنع قراءة بيانات الآخرين عبر `GET` لكنها تفتقر للتحقق عند استخدام طرق أخرى.
* **📡 في الـ Request**: تغيير `GET` إلى `POST` أو إرسال المعرف مكرراً: `?id=MY_ID&id=VICTIM_ID` أو مصفوفة `{"id":[1,2]}`.
* **📥 في الـ Response**: تخطي فحص الصلاحية وعودة بيانات المستخدم الآخر (`200 OK`)!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|method-swapping-and-pollution]]

---

### 32. BFLA — Admin Endpoint Access
* **📖 التعريف**: تمكن مستخدم عادي من تنفيذ وظائف حساسة مخصصة للمدير بسبب غياب التحقق من مستوى الوظيفة (Function Level).
* **🎯 أين تجدها؟**: روابط الإدارة والتصدير وتعديل النظام: `/api/admin/users`, `/export-all-data`, `/delete-tenant`.
* **📡 في الـ Request**: إرسال طلب إلى الرابط الإداري باستخدام توكن أو كوكي مستخدم عادي غير مصرح له.
* **📥 في الـ Response**: استجابة `200 OK` وتنفيذ العملية الإدارية بنجاح بدلاً من كود `403 Forbidden`!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|admin-endpoint-access]]

---

### 33. BFLA via HTTP Verb & Header Override
* **📖 التعريف**: تجاوز فحص الصلاحيات على المسارات المحمية باستخدام ترويسات التجاوز أو تبديل الطرق.
* **🎯 أين تجدها؟**: المسارات الإدارية التي تحجبها جدران الحماية أو إعدادات البروكسي عند طلبها بالطريقة العادية.
* **📡 في الـ Request**: إضافة ترويسات: `X-Original-URL: /admin/delete` أو `X-HTTP-Method-Override: DELETE`.
* **📥 في الـ Response**: تجاوز الحظر وتنفيذ العملية الإدارية المطلوبة في الخلفية!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|http-verb-and-header-override]]

---

### 34. Vertical Privilege Escalation
* **📖 التعريف**: ترقية المستخدم العادي لنفسه ليحصل على صلاحيات مدير النظام أو دور إداري أعلى داخل التطبيق.
* **🎯 أين تجدها؟**: طلبات تحديث الملف الشخصي، ترقية الحساب، أو دعوة مستخدمين جدد.
* **📡 في الـ Request**: إرسال معلمات الصلاحية: `{"role": "admin"}`, `{"group_id": 1}`, أو `"is_superuser": true`.
* **📥 في الـ Response**: تحول صلاحيات الحساب وظهور خيارات ولوحات الإدارة في الواجهة!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|vertical-privilege-escalation]]

---

### 35. Horizontal Privilege Escalation
* **📖 التعريف**: سيطرة مستخدم عادي على صلاحيات وحسابات مستخدمين آخرين يملكون نفس مستوى الصلاحية داخل النظام.
* **🎯 أين تجدها؟**: العمليات التي تتطلب تحديد معرف المستخدم أو الفريق دون فحص الملكية.
* **📡 في الـ Request**: تعديل معامل `user_id` أو `account_id` في طلبات تحديث الإعدادات أو استرجاع البيانات.
* **📥 في الـ Response**: نجاح تعديل إعدادات الحساب أو تغيير بيانات زميلك في النظام!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation|horizontal-privilege-escalation]]

---

### 36. Cross-Tenant Cloud PrivEsc
* **📖 التعريف**: كسر العزل بين الشركات والمنظمات المختلفة في تطبيقات الـ SaaS السحابية المشتركة.
* **🎯 أين تجدها؟**: تطبيقات الشركات متعددة العملاء (Multi-Tenant SaaS Platforms).
* **📡 في الـ Request**: تعديل ترويسة أو باراميتر المنظمة: `X-Tenant-ID: CompanyB` أو `org_id=999`.
* **📥 في الـ Response**: قراءة فواتير ومستخدمي شركة أخرى بالكامل من داخل حساب شركتك!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc|cross-tenant-cloud-privesc]]

---

## 4️⃣ 🧠 ثغرات منطق الأعمال، الأسعار، وسباق التزامن (Business Logic & Race Conditions)

### 37. Negative Price, Zero Amount & Negative Quantity
* **📖 التعريف**: إهمال السيرفر للتحقق من أن الأسعار والكميات أرقام موجبة، مما يتيح الشراء بالمجان أو إنقاص الفاتورة.
* **🎯 أين تجدها؟**: سلة المشتريات، شحن الرصيد، وخطوات الدفع (`/checkout`, `/cart/add`).
* **📡 في الـ Request**: تعديل السعر إلى `{"price": 0}` أو `{"price": -100}` أو إضافة منتج بكمية `{"quantity": -1}`.
* **📥 في الـ Response**: حساب الفاتورة كـ `$0` أو خصم قيمة المنتج السالب من باقي المنتجات وتأكيد الشراء!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|negative-price-and-zero-amount]]

---

### 38. Currency Mismatch & Decimal Rounding
* **📖 التعريف**: استغلال ثبات الرقم العددي مع تغيير رمز العملة لعملة رخيصة جداً، أو استغلال كسور السنتات.
* **🎯 أين تجدها؟**: بوابات الدفع التي تقبل الدفع بعملات متعددة (`currency=USD`).
* **📡 في الـ Request**: إرسال نفس الرقم ولكن بعملة منخفضة القيمة: `{"amount": 100, "currency": "JPY"}` (100 ين = أقل من دولار).
* **📥 في الـ Response**: قبول الدفع وتفعيل المنتج الذي سعته 100 دولار بـ 100 ين فقط!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding|currency-mismatch-and-rounding]]

---

### 39. Refund Abuse & Balance Inflation
* **📖 التعريف**: إساءة استخدام ميزة استرداد الأموال لشحن المحفظة بأكثر من المبلغ المدفوع أصلاً.
* **🎯 أين تجدها؟**: إلغاء الطلبات واسترداد الأموال إلى رصيد المحفظة داخل الموقع.
* **📡 في الـ Request**: إرسال طلب استرداد مكرر، أو الشراء بعملة منخفضة وطلب الاسترداد بعملة أقوى.
* **📥 في الـ Response**: مضاعفة رصيد المحفظة (`Wallet Balance`) بأموال مجانية!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse|refund-and-balance-abuse]]

---

### 40. Multi-Step Workflow & Checkout Skipping
* **📖 التعريف**: عدم تحقق الخطوة النهائية من إتمام الخطوات السابقة، مما يسمح بالانتقال لتأكيد الطلب مباشرة دون دفع.
* **🎯 أين تجدها؟**: عمليات الشراء والاشتراك المقسمة لخطوات متتالية (`/step1` ⬅️ `/step2_pay` ⬅️ `/step3_confirm`).
* **📡 في الـ Request**: إرسال طلب الخطوة النهائية `POST /order/confirm` فوراً بعد الخطوة الأولى دون المرور بطلب الدفع.
* **📥 في الـ Response**: استجابة `200 Order Confirmed` وتأكيد شحن المنتج دون دفع أي مال!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping|multi-step-checkout-skipping]]

---

### 41. Order Status Parameter Tampering
* **📖 التعريف**: ثقة السيرفر بحالة الطلب التي يرسلها المتصفح بدلاً من تحديدها بناءً على إشعار بوابة الدفع البنكية.
* **🎯 أين تجدها؟**: استدعاءات تحديث السلة وحفظ الطلب.
* **📡 في الـ Request**: إرسال معامل الحالة: `{"order_id": 55, "status": "paid"}` أو `"payment_status": "success"`.
* **📥 في الـ Response**: تحول حالة الطلب في قاعدة البيانات إلى "مدفوع ومكتمل" دون إشعار البنك!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering|order-status-parameter-tampering]]

---

### 42. Action Replay & Undo Flaws
* **📖 التعريف**: إعادة إرسال طلب المكافأة أو الخصم عدة مرات، أو إلغاء جزء من المعاملة مع الاحتفاظ بالامتياز.
* **🎯 أين تجدها؟**: بطاقات الهدايا، مكافآت الترحيب، وحزم المنتجات المخفضة.
* **📡 في الـ Request**: إعادة إرسال طلب تفعيل الهدية عبر Burp Repeater عدة مرات متتالية.
* **📥 في الـ Response**: نزول الرصيد والهدية في الحساب مع كل إعادة إرسال للطلب!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws|action-replay-and-undo-flaws]]

---

### 43. Coupon Stacking & Reapplication
* **📖 التعريف**: غياب التحقق من استخدام الكوبون مسبقاً أو إمكانية تكديس نفس كود الخصم عدة مرات في السلة.
* **🎯 أين تجدها؟**: خانة إدخال كود الخصم (`POST /api/cart/apply-coupon`).
* **📡 في الـ Request**: إرسال طلب تطبيق الكوبون عدة مرات متتالية لنفس السلة.
* **📥 في الـ Response**: انخفاض السعر بنسبة الخصم في كل مرة حتى يصل إلى الصفر!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|coupon-reapplication-and-stacking]]

---

### 44. Self-Referral & Infinite Points
* **📖 التعريف**: إمكانية استخدام رابط الإحالة الخاص بحسابك لإنشاء حسابات جديدة وهمية تمنح حسابك الأصلي مكافآت.
* **🎯 أين تجدها؟**: برامج "ادعُ صديقاً واربح رصيداً" (`/referral`).
* **📡 في الـ Request**: التسجيل بحسابات وهمية باستخدام كود الإحالة الخاص بك أو إلغاء الطلب بعد استلام النقاط.
* **📥 في الـ Response**: تراكم نقاط المكافآت والرصيد المجاني في حسابك الرئيسي بلا حدود!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points|self-referral-and-infinite-points]]

---

### 45. Single-Packet HTTP/2 Race Condition
* **📖 التعريف**: إرسال 20 إلى 30 طلباً في رزمة شبكة واحدة (Microsecond) لاستغلال الفجوة الزمنية بين فحص الرصيد وخصمه في قاعدة البيانات.
* **🎯 أين تجدها؟**: سحب الرصيد، تطبيق الكوبونات، شحن بطاقات الهدايا، والتصويت.
* **📡 في الـ Request**: تجميع مجموعة طلبات متطابقة في Burp Repeater وإرسالها بخيار `Send group in parallel (HTTP/2)`.
* **📥 في الـ Response**: قبول السيرفر لجميع الطلبات في نفس اللحظة (مثلاً سحب $100 ثلاث مرات مع أن رصيدك $100 فقط)!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|single-packet-http2-race]]

---

### 46. Double Spend & Concurrent Limit Bypass
* **📖 التعريف**: صرف نفس بطاقة الهدية أو تجاوز حدود الاستخدام عبر إرسال طلبات متزامنة في نفس اللحظة.
* **🎯 أين تجدها؟**: بطاقات الهدايا، أكواد التفعيل لمرة واحدة، وحدود الاستخدام اليومية.
* **📡 في الـ Request**: إرسال طلبي صرف لنفس كود بطاقة الهدية في نافذتين متزامنتين في أجزاء من الثانية.
* **📥 في الـ Response**: شحن رصيد البطاقة مرتين في حسابين مختلفين في نفس الثانية (`Double Spending`)!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend|coupon-giftcard-double-spend]]

---

## 5️⃣ 🚀 ثغرات واجهات الـ API والويب الحديث (API, GraphQL & Modern Web)

### 47. Improper Inventory & Shadow APIs
* **📖 التعريف**: بقاء إصدارات API قديمة أو تجريبية غير موثقة على السيرفر بدون تطبيق آليات الحماية الحديثة.
* **🎯 أين تجدها؟**: روابط الـ API التي تحتوي أرقام إصدارات (`/api/v3/`).
* **📡 في الـ Request**: تغيير المسار: استبدال `/api/v3/` بـ `/api/v1/`, `/api/beta/`, أو `/api/internal/`.
* **📥 في الـ Response**: عودة استجابة `200 OK` لإصدار قديم يفتقر لـ Rate Limit أو مصادقة أو يحتوي ثغرات قديمة!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|hidden-routes-and-versioning]]

---

### 48. Mass Assignment
* **📖 التعريف**: ربط كائن JSON القادم من العميل مباشرة بخصائص النموذج في قاعدة البيانات دون تقييد الحقول المقبولة.
* **🎯 أين تجدها؟**: عمليات التحديث والإنشاء عبر JSON (`POST`, `PUT`, `PATCH /api/user`).
* **📡 في الـ Request**: إضافة حقول غير معروضة في الواجهة: `{"is_admin": true, "email_verified": true, "credit": 5000}`.
* **📥 في الـ Response**: استجابة `200 OK` وحفظ الخاصية الجديدة في قاعدة البيانات وتحديث الصلاحيات!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|mass-assignment-json-injection]]

---

### 49. Excessive Data Exposure & BOPLA
* **📖 التعريف**: إرجاع السيرفر لجميع حقول الكائن الحساسة في رد الـ JSON معتمداً على الواجهة الأمامية لإخفائها.
* **🎯 أين تجدها؟**: استدعاءات قراءة البيانات (`GET /api/users/me`, `GET /api/orders`).
* **📡 في الـ Request**: طلب عادي جداً لقراءة بيانات صفحة معينة في التطبيق.
* **📥 في الـ Response**: الرد يحتوي على حقول حساسة لم تطلبها الشاشة: `"password_hash": "...", "ssn": "...", "apiKey": "..."`!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/excessive-data-exposure|excessive-data-exposure]]

---

### 50. Secondary-Context Path Traversal (CSPT)
* **📖 التعريف**: حقن رموز المسار `../` داخل معامل في الواجهة الأمامية لتغيير مسار طلب الـ API الداخلي الذي يرسله التطبيق.
* **🎯 أين تجدها؟**: روابط تقبل معرّفات في المتصفح وتستخدمها في `fetch('/api/item/' + id)`.
* **📡 في الـ Request**: رابط في المتصفح: `https://target.com/view?id=../../admin/settings`.
* **📥 في الـ Response**: قيام المتصفح بطلب `/api/admin/settings` وسرقة بيانات حساسة أو تنفيذ عمليات إدارية!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|secondary-context-and-cspt]]

---

### 51. GraphQL Introspection Schema Leak
* **📖 التعريف**: ترك ميزة الاستعلام الداخلي مفعلة في بيئة الإنتاج مما يسمح بتحميل هيكل قاعدة البيانات بالكامل.
* **🎯 أين تجدها؟**: نقاط نهاية `/graphql` أو `/api/graphql`.
* **📡 في الـ Request**: طلب استعلام introspection: `{"query": "{__schema{types{name,fields{name}}}}"}`.
* **📥 في الـ Response**: استجابة `200 OK` تحتوي على كل الاستعلامات (Queries) والعمليات (Mutations) السرية للموقع!
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|introspection-and-schema-leaks]]

---

### 52. GraphQL Batching Attacks
* **📖 التعريف**: إرسال مئات العمليات داخل مصفوفة JSON في طلب HTTP واحد لتجاوز حماية الـ Rate Limit.
* **🎯 أين تجدها؟**: تسجيل الدخول وتخمين OTP عبر GraphQL.
* **📡 في الـ Request**: طلب POST يحتوي مصفوفة: `[{"query":"mutation{login(pass:\"1\")}"}, {"query":"mutation{login(pass:\"2\")}"}]`.
* **📥 في الـ Response**: السيرفر ينفذ جميع المحاولات دفعة واحدة ويرجع مصفوفة استجابات في طلب HTTP واحد!
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass|batch-queries-auth-bypass]]

---

### 53. GraphQL Circular Nested Query DoS
* **📖 التعريف**: استغلال العلاقات التكرارية بين الكائنات لإنشاء استعلام عميق جداً يستهلك معالج السيرفر.
* **🎯 أين تجدها؟**: نقاط نهاية GraphQL التي تفتقر لتحديد عمق الاستعلام (`max_depth`).
* **📡 في الـ Request**: استعلام متداخل: `query { user { friends { user { friends { user { ... } } } } } }`.
* **📥 في الـ Response**: توقف السيرفر عن الاستجابة أو حدوث استهلاك 100% في الـ CPU (Denial of Service).
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/nested-query-dos|nested-query-dos]]

---

### 54. Cross-Site WebSocket Hijacking (CSWSH)
* **📖 التعريف**: عدم فحص ترويسة `Origin` أثناء ترقية اتصال الويب سوكيت مما يتيح لموقع خارجي سرقة بيانات المحادثات الحية.
* **🎯 أين تجدها؟**: تطبيقات الشات الحي والإشعارات اللحظية عبر `wss://`.
* **📡 في الـ Request**: طلب مصافحة WebSocket (`Upgrade: websocket`) يحتوي على ترويسة `Origin: https://evil.com`.
* **📥 في الـ Response**: قبول السيرفر للاتصال وفتحه بنجاح دون التحقق من النطاق، مما يتيح قراءة رسائل الضحية!
* **🔗 رابط الملف**: [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|cross-site-websocket-hijacking]]

---

### 55. WebSocket Frame Injection
* **📖 التعريف**: غياب التعقيم للرسائل المتبادلة عبر WebSocket مما يسمح بحقن أوامر XSS أو SQLi داخل القناة الحية.
* **🎯 أين تجدها؟**: الإطارات المتبادلة في تبويب WebSockets داخل Burp Suite.
* **📡 في الـ Request**: إرسال إطار (Frame) يحتوي على حمولة: `{"message": "<svg/onload=alert(1)>"}`.
* **📥 في الـ Response**: تنفيذ الكود في متصفح المستخدم الآخر في نفس غرفة المحادثة!
* **🔗 رابط الملف**: [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|unauthenticated-frames-and-injection]]

---

### 56. Prototype Pollution
* **📖 التعريف**: إمكانية حقن الخاصية `__proto__` في كائنات JavaScript في بيئة Node.js أو المتصفح لتعديل سلوك كل الكائنات في النظام.
* **🎯 أين تجدها؟**: استدعاءات JSON العميقة والمدمجة (Recursive Object Merge).
* **📡 في الـ Request**: طلب يحتوي على: `{"__proto__": {"isAdmin": true}}` أو `{"constructor": {"prototype": {"isAdmin": true}}}`.
* **📥 في الـ Response**: تحول كل كائنات النظام لامتلاك هذه الخاصية، مما يؤدي لـ PrivEsc أو RCE في Node.js!
* **🔗 رابط الملف**: [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|prototype-pollution]]

---

## 6️⃣ 🖥️ ثغرات جانب الخادم الحرجة (Server-Side Critical Bugs)

### 57. Cloud Metadata SSRF (`169.254.169.254`)
* **📖 التعريف**: إجبار السيرفر على طلب عنوان شبكة السحابة المحلية لسحب مفاتيح الاعتماد السرية (AWS/GCP/Azure).
* **🎯 أين تجدها؟**: أي ميزة تقبل رابطاً: `url=`, `webhook=`, `import_url=`, `feed=`.
* **📡 في الـ Request**: إرسال: `url=http://169.254.169.254/latest/meta-data/iam/security-credentials/`.
* **📥 في الـ Response**: استجابة تحتوي على مفاتيح الوصول السحابية: `"AccessKeyId": "ASIA...", "SecretAccessKey": "..."`!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|cloud-metadata-169-254]]

---

### 58. SSRF Filter Bypass & DNS Rebinding
* **📖 التعريف**: تجاوز القائمة السوداء لعناوين الـ IP المحظورة باستخدام تمويه الأرقام أو تقنية DNS Rebinding.
* **🎯 أين تجدها؟**: معاملات الروابط الخارجية المحمية بفلاتر تمنع `localhost` و `127.0.0.1`.
* **📡 في الـ Request**: إرسال IP مموه: `http://2130706433` أو `http://127.1` أو رابط متذبذب: `http://a.127.0.0.1.1time.nip.io`.
* **📥 في الـ Response**: تجاوز الفلتر واستجابة من السيرفر الداخلي بنجاح (`200 OK`)!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|ip-encoding-and-dns-rebinding]]

---

### 59. Blind / Out-of-Band SSRF
* **📖 التعريف**: ثغرة SSRF لا ترجع بيانات في استجابة HTTP بل تجري اتصالاً خارجياً فقط نلتقطه عبر خادم خارجي.
* **🎯 أين تجدها؟**: معالجة الروابط في الخلفية: Webhooks، إشعارات الدفع، فحص الروابط.
* **📡 في الـ Request**: إرسال رابط Burp Collaborator: `url=http://xyz.oastify.com`.
* **📥 في الـ Response**: ظهور طلبات DNS و HTTP واردة في تبويب **Collaborator** تثبت قيام السيرفر بالاتصال!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|blind-ssrf-collaborator]]

---

### 60. Headless Chrome & PDF Generator SSRF / LFI
* **📖 التعريف**: استغلال محركات توليد الفواتير (Headless Chrome) لتشغيل أكواد HTML تقرأ ملفات السيرفر أو تطلب الميتاداتا.
* **🎯 أين تجدها؟**: تصدير الفواتير PDF، طباعة التذاكر، وتصدير السيرة الذاتية.
* **📡 في الـ Request**: حقول النصوص التي تظهر في الـ PDF: حقن `<iframe src="file:///etc/passwd">`.
* **📥 في الـ Response**: فتح ملف الـ PDF الناتج ورؤية محتويات ملف `/etc/passwd` مطبوعة داخل المستند!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|pdf-generators-headless-chrome-ssrf]]

---

### 61. Union & Error-Based SQL Injection
* **📖 التعريف**: كسر استعلام SQL في قاعدة البيانات وسحب البيانات عبر دمج الاستعلامات أو عبر رسائل الخطأ التفصيلية.
* **🎯 أين تجدها؟**: معاملات البحث، الفلترة، والترتيب: `?search=`, `?sort=`, `?cat=`.
* **📡 في الـ Request**: إرسال علامة `'` أو حمولة: `' UNION SELECT null,username,password FROM users-- -`.
* **📥 في الـ Response**: ظهور بيانات المستخدمين مباشرة في الصفحة، أو ظهور خطأ: `Fatal error: You have an error in your SQL syntax`.
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|union-and-error-based-sqli]]

---

### 62. Blind Boolean & Time-Based SQL Injection
* **📖 التعريف**: حقن شروط SQL في الخلفية واستنتاج البيانات عبر تغيير محتوى الصفحة أو تأخير وقت الاستجابة.
* **🎯 أين تجدها؟**: معاملات قواعد البيانات التي لا تطبع أي أخطاء أو مخرجات مباشرة على الشاشة.
* **📡 في الـ Request**: حقن دالة زمنية: `' OR SLEEP(10)-- -` أو `'; pg_sleep(10)--`.
* **📥 في الـ Response**: تأخر استجابة السيرفر لمدة 10 ثوانٍ بالضبط يثبت أن السيرفر نفذ الأمر الأعمى!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|blind-and-time-based-sqli]]

---

### 63. NoSQL & MongoDB Operator Injection
* **📖 التعريف**: تمرير كائنات ومشغلات NoSQL داخل JSON لتجاوز منطق الاستعلامات في قواعد MongoDB.
* **🎯 أين تجدها؟**: تسجيل الدخول والبحث في تطبيقات Node.js/MongoDB.
* **📡 في الـ Request**: استبدال النص بكائن JSON: `{"username": "admin", "password": {"$ne": null}}`.
* **📥 في الـ Response**: نجاح تسجيل الدخول بحساب المدير دون معرفة كلمة السر!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|nosql-json-operator-injection]]

---

### 64. Unrestricted File Upload & Extension Bypasses
* **📖 التعريف**: رفع ملف تنفيذي (مثل `.php`, `.jsp`, `.aspx`) إلى السيرفر وتجاوز فحص الامتداد ونوع المحتوى للوصول لـ RCE.
* **🎯 أين تجدها؟**: نماذج رفع الصور، المستندات، والملفات المرفقة.
* **📡 في الـ Request**: تعديل اسم الملف: `filename="shell.php%00.jpg"` أو `filename="shell.phtml"` مع `Content-Type: image/png`.
* **📥 في الـ Response**: استجابة `200 OK` ورابط مباشر للملف المرفوع يمكن استدعاؤه لتنفيذ الأوامر (RCE)!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|extension-and-mime-bypasses]]

---

### 65. Image Polyglot & SVG XSS / XXE Upload
* **📖 التعريف**: رفع ملف صورة من نوع SVG يحتوي على كود جافاسكريبت أو كيانات XML خارجية لأن المتصفح والسيرفر يعاملانه كـ XML.
* **🎯 أين تجدها؟**: شاشات رفع الصور الشخصية وشعارات الشركات.
* **📡 في الـ Request**: رفع ملف `.svg` يحتوي على: `<svg xmlns="http://www.w3.org/2000/svg"><script>alert(1)</script></svg>`.
* **📥 في الـ Response**: فتح الصورة في المتصفح ينفذ كود الـ XSS فوراً ويسرق كوكيز وجلسة المستخدم!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss|polyglot-and-svg-xss]]

---

### 66. Path Traversal & Local File Inclusion (LFI to RCE)
* **📖 التعريف**: استغلال مسار غير معقم للخروج من مجلد الويب وقراءة ملفات نظام التشغيل المحلية.
* **🎯 أين تجدها؟**: معاملات قراءة الملفات واللغات: `?file=`, `?page=`, `?doc=`.
* **📡 في الـ Request**: إرسال مسار نسبي: `?file=../../../../../../etc/passwd` أو `?file=..%252f..%252f..%252fetc/passwd` أو `php://filter`.
* **📥 في الـ Response**: ظهور محتويات ملف `/etc/passwd` أو كود ملفات الـ PHP الأصلية مشفرة بـ Base64!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|path-traversal-and-lfi]]

---

### 67. OS Command Injection (RCE)
* **📖 التعريف**: تمرير مدخل المستخدم مباشرة إلى دوال شل النظام (مثل `system()`, `exec()`) دون تعقيم، مما يتيح تنفيذ أوامر السيرفر.
* **🎯 أين تجدها؟**: فحص الاتصال (Ping tools)، ضغط الملفات، وتحويل صيغ الفيديو.
* **📡 في الـ Request**: إلحاق أمر نظام بالمدخل: `8.8.8.8; id` أو `test.jpg | whoami` أو `$(sleep 10)`.
* **📥 في الـ Response**: ظهور مخرجات الأمر في الاستجابة: `uid=33(www-data) gid=33(www-data)` أو تأخر الاستجابة!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|os-command-injection]]

---

### 68. Server-Side Template Injection (SSTI to RCE)
* **📖 التعريف**: تفسير السيرفر لمدخلات العميل ككود داخل محركات القوالب (Jinja2, Twig, FreeMarker, Velocity).
* **🎯 أين تجدها؟**: قوالب الإيميل، تخصيص الملف الشخصي، ونصوص الترحيب.
* **📡 في الـ Request**: حقن تعبيرات برمجية: `{{7*7}}` أو `${7*7}` أو `<%= 7*7 %>`.
* **📥 في الـ Response**: ظهور الناتج الحسابي `49` في نص الصفحة يثبت معالجة القالب للكود والانتقال لـ RCE!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|template-injection-jinja-twig]]

---

### 69. Insecure Deserialization
* **📖 التعريف**: فك تسلسل كائنات برمجية مرسلة من العميل دون التحقق، مما يؤدي لبناء كائنات ضارة تنفذ أوامر في الذاكرة.
* **🎯 أين تجدها؟**: الكوكيز والتوكنات والـ ViewState التي تحتوي كائنات مسلسلة (Java, PHP, Python).
* **📡 في الـ Request**: قيمة تبدأ بـ `rO0AB` (Java) أو `O:4:` (PHP) أو بيانات مشفرة بـ Pickle في بايثون.
* **📥 في الـ Response**: تنفيذ أوامر على السيرفر بعد إرسال كائن ملغم بأداة `ysoserial`!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|insecure-deserialization]]

---

### 70. XML External Entity (XXE Injection)
* **📖 التعريف**: معالجة محلل الـ XML للكيانات الخارجية مما يتيح قراءة الملفات المحلية أو تنفيذ SSRF.
* **🎯 أين تجدها؟**: استيراد ملفات Excel `.xlsx`، خدمات SOAP، أو تحويل طلبات JSON إلى XML.
* **📡 في الـ Request**: حقن كيان خارجي: `<!DOCTYPE x [<!ENTITY xxe SYSTEM "file:///etc/passwd">]> <user>&xxe;</user>`.
* **📥 في الـ Response**: عودة محتويات ملف النظام في الرد أو اتصال السيرفر بـ Burp Collaborator!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|xxe-injection]]

---

## 7️⃣ 💻 ثغرات جانب العميل والمتصفح (Client-Side Vulnerabilities)

### 71. Reflected Cross-Site Scripting (Reflected XSS)
* **📖 التعريف**: انعكاس مدخل المستخدم في نفس استجابة الـ HTML دون تعقيم، مما ينفذ كود JavaScript في متصفح الضحية.
* **🎯 أين تجدها؟**: نتائج البحث، رسائل الخطأ، ومعاملات الروابط (`?q=`, `?msg=`).
* **📡 في الـ Request**: إرسال رمز تجريبي: `?q=test"><svg/onload=confirm(1)>`.
* **📥 في الـ Response**: ظهور الرمز تماماً داخل كود الـ HTML في الـ Response دون تحويله إلى كينونات (`&lt; &gt;`)!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|reflected-xss-methodology]]

---

### 72. Stored Cross-Site Scripting (Stored / Blind XSS)
* **📖 التعريف**: حفظ الكود الخبيث في قاعدة البيانات ليُعرض ويُنفذ لاحقاً في متصفح كل من يفتح الصفحة (بما فيهم المدير).
* **🎯 أين تجدها؟**: التعليقات، السيرة الذاتية، تذاكر الدعم الفني، والاسم الشخصي.
* **📡 في الـ Request**: إرسال حمولة جافاسكريبت داخل حقل نصي يتم حفظه في النظام.
* **📥 في الـ Response**: تنفيذ الكود وانبثاق النافذة تلقائياً عند فتح صفحة الملف أو لوحة الإدارة!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|stored-xss-methodology]]

---

### 73. DOM-Based Cross-Site Scripting (DOM XSS)
* **📖 التعريف**: قراءة كود الـ JavaScript في المتصفح لمدخل غير معقم من مصدر (Source) وتمريره لمصب خطير (Sink) دون المرور بالسيرفر.
* **🎯 أين تجدها؟**: تطبيقات الـ SPA المبنية بـ React / Vue / Vanilla JS التي تقرأ `location.hash` أو `search`.
* **📡 في الـ Request**: رابط يحتوي على هاش أو معامل: `https://target.com/#<img src=x onerror=alert(1)>`.
* **📥 في الـ Response**: فحص أدوات المطور (F12) يظهر تمرير النص لدوال خطيرة مثل `innerHTML` أو `eval()` أو `document.write()`.
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|dom-xss-sources-and-sinks]]

---

### 74. XSS WAF Bypass & Polyglot Payloads
* **📖 التعريف**: تجاوز فلاتر جدران الحماية WAF عبر استخدام ترميزات غير قياسية أو وسوم وأحداث HTML غير مراقبة.
* **🎯 أين تجدها؟**: حقول الإدخال التي تعترضها جدران الحماية وترجع `403 Forbidden` لكلمات `<script>`.
* **📡 في الـ Request**: إرسال وسوم نادرة بدون مسافات أو بترميزات خاصة: `<svg/onload=...>`, `<details/open/ontoggle=...>`.
* **📥 في الـ Response**: تجاوز الـ WAF وانعكاس الحمولة بنجاح وتنفيذ الكود في المتصفح!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads|waf-bypass-and-payloads]]

---

### 75. PostMessage DOM Vulnerabilities
* **📖 التعريف**: استقبال رسائل من نوافذ خارجية عبر `window.postMessage` دون التحقق من هوية المصدر `event.origin`.
* **🎯 أين تجدها؟**: ملفات الـ JS التي تحتوي على كود: `window.addEventListener("message", ...)`.
* **📡 في الـ Request**: فحص كود الـ JS في المتصفح والبحث عن `addEventListener("message")` دون شرط `event.origin === "target.com"`.
* **📥 في الـ Response**: إرسال رسالة من نافذة موقعك الخبيث `window.postMessage(...)` لتنفيذ DOM XSS أو سرقة التوكنات!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|postmessage-vulnerabilities]]

---

### 76. CORS Misconfiguration
* **📖 التعريف**: خطأ في إعدادات مشاركة الموارد يسمح لمواقع خارجية بقراءة بيانات الـ API الحساسة للمستخدم.
* **🎯 أين تجدها؟**: استدعاءات الـ API الخاصة بالحساب الشخصي (`/api/me`).
* **📡 في الـ Request**: إرسال ترويسة: `Origin: https://evil.com` أو `Origin: null`.
* **📥 في الـ Response**: استجابة تحتوي على: `Access-Control-Allow-Origin: https://evil.com` مع `Access-Control-Allow-Credentials: true`!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|cors-null-and-subdomain-exploits]]

---

### 77. CSRF & SameSite Cookie Bypasses
* **📖 التعريف**: إجبار متصفح الضحية على إرسال طلب يغير بيانات حساسة (كالبريد أو كلمة المرور) معتمداً على الكوكيز التلقائية.
* **🎯 أين تجدها؟**: العمليات الحساسة التي تفتقر لـ CSRF Token وتعتمد على كوكيز `SameSite=None` أو `Lax` قابلة للتجاوز.
* **📡 في الـ Request**: إرسال نموذج HTML `<form action="..." method="POST">` من موقعك الخارجي دون ترويسة أو توكن حماية.
* **📥 في الـ Response**: تنفيذ العملية في حساب الضحية بنجاح (`200 OK`) بمجرد زيارته لصفحتك!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|samesite-and-csrf-bypasses]]

---

### 78. Open Redirect & OAuth Token Stealing
* **📖 التعريف**: إعادة توجيه المتصفح إلى رابط خارجي يحدده معامل غير معقم، مما يتيح خداع الضحية أو سرقة توكنات المصادقة.
* **🎯 أين تجدها؟**: معاملات إعادة التوجيه بعد الدخول: `?redirect=`, `?next=`, `?url=`.
* **📡 في الـ Request**: إرسال رابط خارجي: `?redirect=https://evil.com` أو `?next=//evil.com`.
* **📥 في الـ Response**: المتصفح يحولك لموقع المهاجم وتظهر ترويسة `Location: https://evil.com` في الـ Response!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|open-redirect-oauth-stealing]]

---

### 79. Clickjacking (UI Redressing)
* **📖 التعريف**: غياب ترويسات الحماية التي تمنع وضع الموقع داخل إطار `<iframe>` شفاف فوق موقع المهاجم لخداع الضحية بالنقر.
* **🎯 أين تجدها؟**: جميع الصفحات التي تحتوي أزراراً حساسة مثل "حذف الحساب" أو "تحويل الأموال".
* **📡 في الـ Request**: فتح صفحة HTML تحتوي على: `<iframe src="https://target.com/settings"></iframe>`.
* **📥 في الـ Response**: ظهور الموقع بشكل طبيعي داخل الـ Iframe وغياب ترويسة `X-Frame-Options` أو `CSP: frame-ancestors`!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|clickjacking-poc-framing]]

---

## ⚡ مصفوفة مسح أي طلب في Burp (The Request Scanner Matrix)
إذا فتحت طلباً في Burp Suite وتريد التحقق منه فوراً:

* **إذا كان المعامل رقمياً أو معرّف مسار (`?id=105` أو `/orders/9`)**:
  ⬅️ افحص: **IDOR/BOLA** (29-31) و **CSPT** (50).
* **إذا كان المعامل يحتوي على رابط (`?url=`, `?dest=`, `?redirect=`)**:
  ⬅️ افحص: **SSRF** (57-59)، **Open Redirect** (78)، و **LFI** (66).
* **إذا كان الطلب POST/PUT بصيغة JSON**:
  ⬅️ افحص: **Mass Assignment** (48)، **Prototype Pollution** (56)، و **NoSQLi** (63).
* **إذا كان المعامل للبحث أو الفلترة (`?search=`, `?sort=`)**:
  ⬅️ افحص: **SQLi** (61-62)، و **Reflected XSS** (71).
* **إذا كانت عملية حساسة تعتمد على الكوكيز فقط**:
  ⬅️ افحص: **CSRF** (77)، و **CORS** (76).
* **إذا رأيت كود `403 Forbidden` على مسار إداري**:
  ⬅️ افحص: خدعة **`..;/`** (1)، وترويسات **Header Overrides** (33)، و **Hop-by-Hop** (2).
