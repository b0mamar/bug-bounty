> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/bugs0xs|🐞 فهرس جميع الثغرات (bugs0xs)]] / [[00-BUGS-MEMORIZATION-SHEET|🧠 ورقة الحفظ التفصيلية]]

---

# 🧠 `save.md` — الخلاصة الصافية: هذا فقط ما تحتاج حفظه في عقلك! (What You Actually Need to Memorize)

> **القاعدة الذهبية لراحة بالك:**  
> **لا تحفظ أي Payload، ولا تحفظ الأوامر الطويلة، ولا تحفظ خطوات الاستغلال التفصيلية!**  
> كل ما يحتاجه عقلك ليصبح عقل صائد ثغرات محترف هو ربط **"المشهد الذي تراه أمامك في الموقع أو في Burp" (الـ Trigger)** بـ **"فكرة الثغرة في سطر واحد"**، وبمجرد أن تلمح المشهد تفتح رابط الملف الموجود في العمود الثالث وتنسخ منه الـ Payloads والخطوات!

---

## 🎯 كيف تذاكر هذا الملف في 15 دقيقة فقط؟
احفظ فقط: **"إذا رأيتُ [كذا] في الموقع ⬅️ أتذكر فوراً [اسم الثغرة وفكرتها]"**.  
قسمنا لك كل ثغرات المشروع إلى **8 مشاهد بصرية** تراها في أي موقع أو تطبيق:

---

### 1️⃣ المشهد الأول: عندما ترى شاشات الحسابات (تسجيل، دخول، 2FA، نسيت كلمة السر، OAuth)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **إنشاء حساب جديد (`Sign Up / Register`)** | هل يمكنني إرسال `"role":"admin"` في الـ JSON؟ أو تفعيل الحساب بدون إيميل؟ أو التسجيل بإيميل موجود مسبقاً بحروف Unicode؟ | [[03-authentication-workflow/01-registration/registration-full-guide\|دليل ثغرات التسجيل]] |
| **تسجيل الدخول (`Login`)** | هل يمكنني تخمين كلمة السر بلا حدود بتغيير `X-Forwarded-For` أو إرسال مصفوفة إيميلات؟ | [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout\|تخمين الدخول]] + [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses\|تجاوز Rate Limit]] |
| **شاشة إدخال كود التحقق (`OTP / 2FA`)** | هل يمكنني تغيير رد السيرفر من `false` إلى `true`؟ أو القفز لصفحة `/dashboard` مباشرة؟ أو تخمين الكود؟ | [[03-authentication-workflow/03-two-factor-auth/2fa-full-guide\|دليل تجاوز 2FA الشامل]] |
| **نسيت كلمة المرور (`Forgot Password`)** | إذا غيّرت ترويسة `Host: evil.com`، هل يرسل السيرفر رابط الاستعادة على موقعي فأسرق التوكن؟ وهل يتسرب التوكن في `Referer`؟ | [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset\|تسميم Host]] + [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction\|تسريب التوكن]] |
| **تغيير كلمة المرور أو تسجيل الخروج** | هل يغير كلمة السر بدون طلب كلمة السر القديمة؟ وهل يبقى التوكن القديم شغالاً بعد الخروج؟ | [[03-authentication-workflow/04-password-reset/change-password-flaws\|عيوب تغيير كلمة السر]] + [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation\|بقاء الجلسة]] |
| **تسجيل الدخول عبر Google / GitHub (`OAuth`)** | هل يفتقد لمعامل `state` (ربط حساب الضحية بحسابي)؟ أو يقبل تغيير `redirect_uri` لسرقة الكود؟ | [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri\|ثغرات OAuth و redirect_uri]] |
| **توكن يبدأ بـ `eyJ...` (`JWT Token`)** | هل يقبل السيرفر التوكن إذا حذفت التوقيع (`alg: none`) أو عدّلت `user_id` بداخله بدون التحقق من التوقيع؟ | [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature\|JWT None & Signature]] + [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking\|كسر JWT]] |

---

### 2️⃣ المشهد الثاني: عندما ترى أرقاماً، معرّفات، أو صلاحيات (`IDs`, `Roles`, `/admin`)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **أي رقم أو UUID في الرابط أو الـ JSON (`/users/105`, `doc_id=9`)** | **IDOR / BOLA**: غيّر رقمي إلى رقم مستخدم آخر، هل أقرأ أو أعدّل أو أحذف بياناته؟ | [[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide\|الدليل الشامل لـ IDOR / BOLA]] |
| **معرّف في رابط الصفحة الأمامية (`?id=../other`)** | **CSPT**: إذا وضعت `../` في معامل الرابط، هل يغير كود الـ Frontend مسار طلب الـ API في الخلفية؟ | [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt\|تخطي مسارات الـ API (CSPT)]] |
| **رابط يخص المدير (`/admin`, `/delete`, `/exportUsers`)** | **BFLA**: هل يستطيع حساب مستخدم عادي تنفيذ وظيفة المدير، أو بتبديل `GET` إلى `POST` أو إضافة `X-Original-URL`؟ | [[04-authorization-and-access-control/02-bfla-broken-function-level/bfla-full-guide\|الدليل الشامل لـ BFLA]] |
| **حسابات متعددة أو فرق عمل (`Organizations / Teams`)** | **Privilege Escalation**: هل يستطيع عضو بصللاحية `Viewer` رفع نفسه إلى `Admin` أو القفز لمنظمة شركة أخرى؟ | [[04-authorization-and-access-control/03-privilege-escalation/prevesc-full-guide\|الدليل الشامل لتصعيد الصلاحيات]] |

---

### 3️⃣ المشهد الثالث: عندما ترى أموالاً، سلة شراء، كوبونات، أو مراحل متتالية

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **سعر، كمية، أو تحويل رصيد (`price`, `amount`, `qty`)** | هل يقبل السيرفر سعراً سالباً (`-50`)، أو صفراً (`0.001`)، أو دفعاً بعملة رخيصة بدل الدولار؟ | [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount\|التلاعب بالسعر]] + [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding\|اختلاف العملات]] |
| **خطوات متتابعة (`Step 1 -> Step 2 Payment -> Step 3 Confirm`)** | هل يمكنني القفز للخطوة 3 مباشرة دون الدفع؟ أو تعديل `"status":"paid"` في الطلب؟ | [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping\|تخطي المراحل]] + [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering\|تلاعب الحالة]] |
| **كود خصم (`Coupon`)، نقاط ولاء، أو دعوة صديق** | هل يمكنني تطبيق الكوبون مرتين، أو دعوة نفسي لكسب رصيد مجاني لا نهائي؟ | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking\|تلاعب الكوبونات]] + [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points\|الإحالة الذاتية]] |
| **عملية تُستخدم مرة واحدة (سحب رصيد، هدية، تصويت، كوبون)** | **Race Condition**: ماذا لو أرسلت 20 طلباً في نفس اللحظة تماماً (`Single-Packet Attack`)؟ هل تُخصم مرة وتُصرف 20 مرة؟ | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race\|سباق التزامن HTTP/2]] |

---

### 4️⃣ المشهد الرابع: عندما ترى واجهات `/api/`، أو `/graphql`، أو شات حي (`WebSockets`)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **تعديل بيانات حسابك عبر JSON (`PUT /api/profile`)** | **Mass Assignment**: ماذا لو أضفت داخل الـ JSON حقولاً لم تكن موجودة مثل `"is_admin":true` أو `"balance":9999`؟ | [[06-api-and-modern-web/01-rest-api/mass-assignment-full-guide\|دليل Mass Assignment]] |
| **استجابة JSON طويلة في تبويب Network في Burp** | **Excessive Data Exposure**: هل يرسل الـ API في الخلفية إيميلات أو هواتف أو توكنات لمستخدمين آخرين لا تظهر على الشاشة؟ | [[06-api-and-modern-web/01-rest-api/excessive-data-exposure\|كشف البيانات الزائدة]] |
| **رابط يحتوي على إصدار (`/api/v2/users`)** | جرب تغييره إلى `/api/v1/users` أو `/api/internal/users` — الإصدارات القديمة غالباً بدون حماية! | [[06-api-and-modern-web/01-rest-api/hidden-routes-and-versioning\|المسارات المخفية وتغيير الإصدارات]] |
| **نقطة نهاية `/graphql`** | اسحب مخطط القاعدة كله (`Introspection`)، وجرب إرسال 100 استعلام داخل مصفوفة واحدة (`Batching`). | [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks\|GraphQL Introspection]] + [[06-api-and-modern-web/02-graphql/batch-queries-auth-bypass\|Batching]] |
| **اتصال شات أو إشعارات حية (`wss://` WebSockets)** | إذا كان يعتمد على الكوكيز ولا يفحص ترويسة `Origin`، يمكن لأي موقع خارجي قراءة رسائل المستخدم (**CSWSH**)! | [[06-api-and-modern-web/03-websockets/websocket-bugs-full-guide\|دليل ثغرات WebSockets]] |
| **تطبيق Node.js أو JS يدمج كائنات JSON** | **Prototype Pollution**: إذا أرسلت `"__proto__":{"isAdmin":true}`، هل يتلوث الكائن الأساسي في الـ Backend أو الـ DOM؟ | [[06-api-and-modern-web/04-prototype-pollution/prototype-pollution\|Prototype Pollution]] |

---

### 5️⃣ المشهد الخامس: عندما يطلب السيرفر رابطاً، أو يرفع ملفاً، أو يصدر PDF / XML

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **معامل يأخذ رابطاً (`url=`, `webhook=`, `avatar_url=`)** | **SSRF**: اجعل السيرفر يطلب الشبكة الداخلية `http://127.0.0.1` أو مفاتيح السحابة `http://169.254.169.254`! | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254\|SSRF Metadata]] + [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding\|تجاوز فلاتر SSRF]] |
| **توليد فاتورة PDF أو طباعة تقرير من HTML** | **PDF SSRF / LFI**: ضع `<iframe src="file:///etc/passwd">` في اسمك ليطبع لك السيرفر ملفاته الداخلية داخل الـ PDF! | [[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf\|PDF Generators SSRF & LFI]] |
| **زر رفع ملفات (صورة، سيرة ذاتية، SVG، Excel)** | جرب رفع `.svg` فيه XSS/XXE، أو تجاوز فلتر الامتدادات لرفع كود برمجي، أو وضع `../../` في اسم الملف! | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses\|تجاوز فلاتر الرفع]] + [[07-server-side-vulnerabilities/03-file-upload-and-traversal/polyglot-and-svg-xss\|SVG XSS]] |
| **معامل يقرأ ملفاً أو صورة (`file=report.pdf`, `lang=en`)** | **Path Traversal / LFI**: غيّره إلى `../../../../etc/passwd` أو استخدم خدعة `..;/` لقراءة ملفات السيرفر! | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi\|Path Traversal & LFI]] |
| **استيراد XML، أو ملف `.xlsx` / `.docx`، أو تحويل JSON لـ XML** | **XXE Injection**: عرّف كياناً خارجياً `<!ENTITY xxe SYSTEM "file:///etc/passwd">` ليقرأ لك ملفات السيرفر! | [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection\|ثغرات XXE Injection]] |

---

### 6️⃣ المشهد السادس: عندما ترى بحثاً، فلترة، قوالب إيميل، أو أوامر نظام (الحقن القاتل)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **معامل بحث، ترتيب، أو فلترة (`id=1`, `sort=price`, `q=test`)** | **SQLi / NoSQLi**: ضع علامة `'` (إذا ظهر خطأ أو اختلف الرد فهناك SQLi!)، أو أرسل `{"$ne": null}` في JSON لـ MongoDB! | [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli\|SQLi المباشر]] + [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli\|SQLi الزمني]] + [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection\|NoSQLi]] |
| **تخصيص قالب إيميل أو اسم يظهر في إشعار (`Hello {{name}}`)** | **SSTI**: اكتب `{{7*7}}` أو `${7*7}`؛ إذا طبع السيرفر `49` فهذه ثغرة تنفيذ أوامر كاملة (RCE)! | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig\|حقن القوالب SSTI]] |
| **ميزة تفحص شبكة، تحول ملفاً، أو تشغل أداة في الخلفية** | **OS Command Injection**: ألحق بالمدخل `; sleep 10` أو `| curl collaborator.net` لتنفيذ أوامر في نظام التشغيل! | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection\|حقن الأوامر Command Injection]] |
| **كوكي أو توكن طويل يبدأ بـ `rO0` أو `Tzoy` أو `eyJ`** | **Insecure Deserialization**: هذا كائن مبرمج (Java/PHP/Python)؛ فك تشفيره وتلاعب به لتنفيذ أوامر RCE! | [[07-server-side-vulnerabilities/04-command-injection-and-ssti/insecure-deserialization\|فك التسلسل غير الآمن]] |

---

### 7️⃣ المشهد السابع: عندما ينعكس كلامك في الشاشة أو تتعامل مع المتصفح (`Client-Side`)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **أي كلمة تكتبها وتظهر في كود الصفحة أو يقرؤها الـ JS** | **XSS**: احقن `"><svg/onload=confirm(1)>` لتشغيل كود جافاسكريبت يسرق التوكنات من `localStorage`! | [[08-client-side-vulnerabilities/01-xss/xss-full-guide\|الدليل الشامل لـ XSS]] + [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks\|DOM XSS]] |
| **عملية مهمة (تغيير إيميل/باسورد) تعتمد على الكوكيز فقط** | **CSRF**: إذا لم يكن هناك CSRF Token أو أمكن حذفه، اصنع صفحة HTML تجبر الضحية على تنفيذ العملية! | [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|ثغرات CSRF وتجاوز SameSite]] |
| **استجابة API حساسة تحتوي على `Access-Control-Allow-Credentials: true`** | **CORS**: أرسل `Origin: https://evil.com` أو `Origin: null`؛ إذا قبلها السيرفر يمكنك سرقة بيانات أي زائر! | [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits\|ثغرات CORS]] |
| **معامل تحويل بعد الدخول (`?next=`, `?redirect=`, `?returnTo=`)** | **Open Redirect**: حوله إلى `https://evil.com` لسرقة توكنات OAuth أو لتجاوز فلاتر الـ SSRF! | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing\|Open Redirect]] |
| **كود في ملفات الـ JS يحتوي على `addEventListener('message')`** | **postMessage**: هل يثق الكود بأي رسالة قادمة من نافذة خارجية بدون فحص `event.origin`؟ | [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities\|ثغرات postMessage]] |

---

### 8️⃣ المشهد الثامن: البنية التحتية، الكاش، والنطاقات الفرعية (`Edge & Infrastructure`)

| 👀 ماذا ترى أمامك؟ (احفظ هذه الإشارة) | 💡 الفكرة في سطر واحد (احفظ هذا المعنى فقط) | 📂 الملف الذي تفتحه وقت الفحص |
|---|---|---|
| **نطاق فرعي يرجع `404 Not Found` لخدمة خارجية (S3, GitHub, Azure)** | **Subdomain Takeover**: احجز هذا الاسم في الخدمة الخارجية لتستولي على النطاق الفرعي للشركة رسمياً! | [[02-edge-and-infrastructure/05-subdomain-takeover\|Subdomain Takeover]] |
| **ترويسة `X-Cache: HIT` أو `CF-Cache-Status: HIT` في الاستجابة** | **Cache Poisoning / Deception**: هل يمكنني إضافة `/profile.css` ليحفظ الـ CDN صفحة الضحية؟ أو تسميم الكاش بترويسة `X-Forwarded-Host`؟ | [[02-edge-and-infrastructure/02-web-cache-poisoning\|تسميم الكاش]] + [[02-edge-and-infrastructure/03-web-cache-deception\|خداع الكاش]] |
| **موقع خلف Tomcat / Spring / Nginx يرجع `403 Forbidden`** | **Parser Logic (`..;/`)**: جرب `/api/..;/admin` لتخدع البروكسي الأمامي وتصل للمسار المحجوب! | [[01-reconnaissance/browser-engine-and-url-tricks\|حيل المتصفح وخدعة ..;/]] |
| **معامل ينعكس داخل ترويسات الـ Response (`Location` أو `Set-Cookie`)** | **CRLF Injection**: احقن `%0d%0a` لكسر السطر وإضافة ترويسات أو كوكيز جديدة من اختيارك! | [[02-edge-and-infrastructure/06-crlf-injection\|CRLF Injection]] |

---

## 🏆 خلاصة الخلاصة (قاعدة الـ 3 خطوات عند بدء أي صيد):
1. **اقرأ الجداول الـ 8 في هذا الملف (`save.md`) قراءة فهم** (العمود الأول + العمود الثاني فقط).
2. **افتح الهدف في المتصفح و Burp Suite** وابدأ التصفح الطبيعي كما في [[0000x/README|مسارات 0000x]].
3. **كلما رأيت مشهداً من العمود الأول** ⬅️ اضغط فوراً على الرابط في العمود الثالث وطبق الـ Payloads الموجودة بداخله!

