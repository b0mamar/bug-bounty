> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/http-requests-responses-and-headers|📡 تشريح الطلبات والاستجابات والترويسات]] / [[0000x/bugs0x|🐞 فهرس جميع الثغرات (bugs0x)]]

---

# 🌐 تشريح المتصفح الشامل لصائد الثغرات (Browser Internals, Tokens, Local DB & Cache)

> **لماذا هذا الملف مهم جداً لك كمبرمج Full-Stack يتحول إلى Bug Hunter؟**  
> كمبرمج Full-Stack أنت تعرف كيف تكتب كود Frontend وكود Backend، لكن في صيد الثغرات تحتاج أن تفهم **ماذا يفعل المتصفح خلف الكواليس تلقائياً** عندما يرى رابطاً فيه توكن، وأين يخزن البيانات بالضبط (الـ Cookies مقابل `localStorage` مقابل قاعدة البيانات المحلية `IndexedDB` مقابل `Cache Storage`)، وكيف تفتش هذه الأماكن في `DevTools (F12)` لتستخرج توكنات مسربة وبيانات حساسة في ثوانٍ!

---

## 🗺️ أولاً: رحلة الرابط داخل المتصفح (ماذا يحدث عندما تفتح رابطاً يحتوي على Token؟)

كثيراً ما ترى روابط مثل:
* `https://app.target.com/callback?token=eyJhbGci...` (التوكن في **Query Parameter** بعد علامة `?`)
* `https://app.target.com/callback#access_token=eyJhbGci...` (التوكن في **URL Fragment / Hash** بعد علامة `#`)

### الفرق الخطير بين `?token=` و `#access_token=` وكيف ينتقل التوكن إلى تخزين المتصفح:

```mermaid
flowchart TD
    URL["🔗 المستخدم يضغط على رابط يحتوي على Token"] --> Type{"أين يوجد التوكن في الرابط؟"}
    
    Type -- "1️⃣ بعد علامة الاستفهام (?token=xyz)\nQuery Parameter" --> Q1["📡 يُرسل عبر الشبكة إلى السيرفر في طلب HTTP GET!"]
    Q1 --> Q2["⚠️ خطران أمنيان فوريان:\n1. يتسجل التوكن في سجلات السيرفر والبروكسي (Logs)\n2. إذا ضغط المستخدم على أي رابط خارجي في الصفحة،\nيرسل المتصفح الرابط كاملاً بالتوكن في ترويسة Referer!"]
    
    Type -- "2️⃣ بعد علامة الهاش (#access_token=xyz)\nURL Fragment (Implicit Flow)" --> H1["🛑 المتصفح لا يرسله للسيرفر أبداً عبر الشبكة!\nيبقى داخل المتصفح فقط في window.location.hash"]
    H1 --> H2["⚙️ كود الـ JavaScript في الصفحة (React/Vue/Angular)\nيقرأ location.hash فور تحميل الصفحة"]
    
    Q2 --> JS["⚙️ الـ JavaScript يأخذ التوكن ويحفظه في أحد أماكن التخزين الأربعة في المتصفح ثم يحذفه من شريط العنوان عبر history.replaceState()"]
    H2 --> JS
    
    JS --> S1["🍪 Cookies"]
    JS --> S2["📦 localStorage / sessionStorage"]
    JS --> S3["🗄️ IndexedDB (قاعدة البيانات المحلية)"]
    JS --> S4["🧠 Memory (متغير داخل RAM الجافاسكريبت فقط)"]
```

> [!IMPORTANT]
> **الاستنتاج الذهبي للصائد:**  
> عندما ترى توكناً يظهر في الرابط لجزء من الثانية ثم يختفي، هو لم يتبخر! كود الـ Frontend قام بقراءته من الرابط عبر `URLSearchParams` أو `location.hash`، ثم خزّنه في **قاعدة بيانات المتصفح (`IndexedDB` أو `localStorage` أو `Cookies`)**، ثم مسحه من شريط العنوانجمالياً باستخدام `window.history.replaceState()`.  
> **ماذا تفحص فوراً؟** افتح [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|تسريب التوكن عبر Referer]] و [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|ثغرات OAuth]].

---

## 🗄️ ثانياً: أماكن التخزين الـ 5 داخل المتصفح (أين تجدها؟ وما هي الثغرات المرتبطة بكل واحدة؟)

افتح أدوات المطور في المتصفح (`F12`) واذهب إلى تبويب:
* في **Chrome / Edge / Brave**: تبويب **`Application`**
* في **Firefox**: تبويب **`Storage`** (التخزين)

إليك كل مكان تخزين في المتصفح بالتفصيل الممل:

```mermaid
flowchart LR
    subgraph BrowserStorage ["🗄️ تبويب Application / Storage في المتصفح (F12)"]
        C["1. Cookies\n(تُرسل تلقائياً مع الطلبات)"]
        LS["2. Local Storage\n(تبقى للأبد حتى لو أغلقت المتصفح)"]
        SS["3. Session Storage\n(تُمسح بمجرد إغلاق التبويب Tab)"]
        IDB["4. IndexedDB\n(قاعدة بيانات NoSQL كاملة داخل المتصفح!)"]
        CS["5. Cache Storage & HTTP Cache\n(تخزين استجابات الـ API والملفات)"]
    end
```

### جدول المقارنة الشامل لأماكن تخزين المتصفح (احفظه جيداً!):

| مكان التخزين | أين تجده في `F12`؟ | هل يرسله المتصفح للسيرفر تلقائياً مع كل Request؟ | هل يستطيع كود JavaScript (أو ثغرة XSS) قراءته؟ | ماذا يخزن المبرمجون فيه غالباً؟ | الثغرة التي تضرب هذا المكان! |
|---|---|---|---|---|---|
| **1. `Cookies`** | `Application` ⬅️ `Cookies` | **نعم!** يرسلها المتصفح تلقائياً في ترويسة `Cookie:` حسب قواعد `Domain` و `Path` و `SameSite` | **نعم**، إلا إذا وضع المبرمج علم **`HttpOnly`** فلن يراها `document.cookie` أبداً | معرفات الجلسة (`session_id`)، توكنات التحديث (`refresh_token`)، وتوكنات CSRF | إذا لم تكن `HttpOnly` ⬅️ [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology\|سرقتها بـ XSS]].<br>إذا كانت `SameSite=None` أو بدون حماية ⬅️ [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|ثغرة CSRF]] و [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking\|CSWSH]]. |
| **2. `localStorage`** | `Application` ⬅️ `Local Storage` | **لا أبداً!** كود الـ JS (مثل Axios/Fetch) هو من يقرؤها ويضعها يدوياً في `Authorization: Bearer` | **نعم دائماً 100%!** لا يوجد شيء اسمه `HttpOnly` في `localStorage` | توكنات `JWT`، `access_token`، بيانات المستخدم (`user profile`)، وإعدادات الواجهة | **مستحيل أن يصاب بـ CSRF!** لأن المتصفح لا يرسله تلقائياً.<br>لكنه **أضعف نقطة أمام [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks\|أية ثغرة XSS]]** لأن سطر `localStorage.getItem('token')` يسرق الحساب فوراً! |
| **3. `sessionStorage`** | `Application` ⬅️ `Session Storage` | **لا أبداً!** مثل `localStorage` تماماً ولكنها معزولة لكل تبويب (Tab) وتُحذف عند إغلاق التبويب | **نعم دائماً 100%!** عبر `sessionStorage.getItem()` | توكنات الخطوات المؤقتة (مثل توكن التحقق بخطوتين `temp_2fa_token` أو حالة `oauth_state`) | سرقتها عبر **XSS** أو التلاعب بقيمها يدوياً لتجاوز مراحل الدفع أو الـ 2FA ([[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass\|تجاوز حالة 2FA]]). |
| **4. `IndexedDB` (الـ Local DB الحقيقية!)** | `Application` ⬅️ `IndexedDB` | **لا أبداً!** كود الـ JS أو الـ Service Worker يقرأ ويكتب فيها | **نعم دائماً 100%!** حتى من داخل **Web Worker** في الخلفية! | **كنز منسي!** تطبيقات **Firebase**، و **Supabase**، و **GraphQL/Apollo**، وتطبيقات الشات (Slack/Discord/WhatsApp Web) تخزن فيها **جداول كاملة للتوكنات والرسائل والبيانات الحساسة**! | 1. **XSS يسرق قاعدة البيانات كاملة**.<br>2. بقاء البيانات الحساسة بعد تسجيل الخروج ([[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation\|عدم مسح الجلسة]]).<br>3. تعديل الصلاحيات المخزنة محلياً (`role: "admin"`). |
| **5. `Cache Storage` & `HTTP Cache`** | `Application` ⬅️ `Cache Storage` + تبويب `Network` | المتصفح يعيد استخدام الاستجابات المخزنة بدلاً من سؤال السيرفر | `Cache Storage` يمكن قراءته عبر `caches.open()` في الجافاسكريبت | استجابات واجهات الـ API الكاملة (`/api/me`)، والملفات الثابتة (`.js`, `.css`) | [[02-edge-and-infrastructure/03-web-cache-deception\|Web Cache Deception]] + بقاء استجابات API الحساسة في المتصفح بعد تسجيل الخروج. |

---

## 🔍 ثالثاً: جولة عملية داخل `IndexedDB` (قاعدة البيانات المحلية في المتصفح)

أنت ذكرت في سؤالك: *"الـ Local DB في المتصفح أين أجدها وما هي؟"*  
المبرمجون اليوم عندما يستخدمون مكتبات مثل **Firebase Auth** أو **LocalForage** أو **Dexie.js** أو **Apollo Client**، هذه المكتبات لا تضع التوكن في `localStorage` حتى لا يكون واضحاً، بل تنشئ **قاعدة بيانات حقيقية اسمها `IndexedDB`** داخل متصفحك!

### كيف تفتش `IndexedDB` في 10 ثوانٍ؟
1. اضغط `F12` ⬅️ افتح تبويب **`Application`** (أو `Storage` في Firefox).
2. من القائمة اليسرى،وسّع مجلد **`IndexedDB`**.
3. ستجد قواعد بيانات بأسماء مثل:
   * `firebaseLocalStorageDb` (في كل المواقع التي تستخدم Firebase! بداخلها جدول `firebaseLocalStorage` يحتوي على `stsTokenManager.accessToken` و `refreshToken` و `apiKey`!).
   * `localforage` أو `keyval-store` أو `app-cache-db`.
4. اضغط على الجدول بداخله لترى الكائنات المخزنة (`Key` و `Value`).

### 💡 سكريبت Console سريع يطبع لك كل ما في `localStorage` و `sessionStorage` و `Cookies` و `IndexedDB` دفعة واحدة!
انسخ هذا الكود والصقه في تبويب **`Console` (`F12`)** في أي موقع تفحصه لترى كل ما يخزنه الموقع في متصفحك:

```javascript
// 🕵️‍♂️ سكريبت كاشف تخزين المتصفح الشامل (انسخه في Console)
console.log("=== 🍪 1. COOKIES (Accessible to JS) ===", document.cookie);
console.log("=== 📦 2. LOCAL STORAGE ===", { ...localStorage });
console.log("=== ⏱️ 3. SESSION STORAGE ===", { ...sessionStorage });
if (window.indexedDB && indexedDB.databases) {
  indexedDB.databases().then(dbs => console.log("=== 🗄️ 4. INDEXED-DB DATABASES ===", dbs));
}
if ('caches' in window) {
  caches.keys().then(keys => console.log("=== ⚡ 5. CACHE STORAGE KEYS ===", keys));
}
```

---

## ⚡ رابعاً: الكاش (Cache) — الفرق بين كاش المتصفح وكاش السيرفر (CDN)

عندما تسمع كلمة **Cache**، هناك **نوعان مختلفان تماماً** يجب أن تفرق بينهما:

```mermaid
flowchart LR
    Browser["💻 متصفحك\n1️⃣ Browser Cache\n(Memory Cache / Disk Cache / Service Worker Cache)\nخاص بك أنت فقط على جهازك!"] 
    -->|"يرسل الطلب عبر الإنترنت"| CDN["☁️ الخادم الوسيط (Cloudflare / Akamai / Varnish)\n2️⃣ Shared Proxy / CDN Cache\nمشترك بين جميع زوار الموقع في العالم!"]
    -->|"إذا لم يجدها في الكاش (MISS)"| Backend["🖥️ الخادم الأصلي (Origin Backend)"]
```

### 1. كاش المتصفح الداخلي (Browser Cache — خاص بجهازك أنت فقط):
* **أين تراه؟**
  1. في تبويب **`Network` (`F12`)**: انظر إلى عمود **`Size`**؛ إذا رأيت مكتوباً `(memory cache)` أو `(disk cache)` أو `(ServiceWorker)` أو كان كود الحالة `304 Not Modified`، فهذا يعني أن المتصفح جلب الملف من جهازك أنت!
  2. في تبويب **`Application` ⬅️ `Cache Storage`**: هنا تجد الملفات واستجابات الـ API التي خزنها الـ **Service Worker** (`sw.js`).
* **كيف تعطل كاش المتصفح أثناء الصيد؟**  
  في تبويب `Network`، ضع علامة صح دائماً على مربع **`Disable cache`** حتى يجبر المتصفح على إرسال الطلب للسيرفر في كل مرة!

### 2. كاش الخادم المشترك (CDN / Reverse Proxy Cache — منجم الذهب للـ Bug Bounty!):
* **أين تراه؟**  
  في **ترويسات الاستجابة (Response Headers)** داخل Burp Suite أو تبويب `Network`:
  * `X-Cache: HIT` أو `X-Cache: MISS`
  * `CF-Cache-Status: HIT` أو `DYNAMIC` أو `BYPASS` (في Cloudflare)
  * `Age: 142` (عدد الثواني منذ أن تم حفظ الصفحة في كاش الخادم)
* **لماذا هو خطير جداً؟**  
  لأنه إذا قام الـ CDN بحفظ استجابة صفحتك الشخصية (مثل `https://target.com/account/settings.css`)، فإن أي شخص آخر في العالم يفتح نفس الرابط سيرى بياناتك وحسابك وتوكناتك! (وهذه هي ثغرة [[02-edge-and-infrastructure/03-web-cache-deception|خداع الكاش Web Cache Deception]] و [[02-edge-and-infrastructure/02-web-cache-poisoning|تسميم الكاش Web Cache Poisoning]]).

---

## 🛡️ خامساً: قانون المتصفح الأعظم — سياسة نفس المصدر (Same-Origin Policy - SOP)

لماذا لا يستطيع موقع شرير (`https://evil.com`) عندما تفتحه في تبويب آخر أن يقرأ رسائلك في `https://mail.google.com`؟  
بسبب قانون **`Same-Origin Policy (SOP)`** المبني داخل المتصفح نفسه!

### 1. كيف يحسب المتصفح ما إذا كان الموقعان من "نفس المصدر" (Same Origin)؟
يتكون الـ **Origin** من **3 أجزاء فقط**:
$$\text{Origin} = \text{Scheme (Protocol)} + \text{Hostname (Domain)} + \text{Port}$$

انظر لهذا الجدول مقارنة بالمصدر الأصلي `https://app.target.com:443/login`:

| الرابط الآخر | هل هو Same-Origin؟ | لماذا؟ |
|---|---|---|
| `https://app.target.com/settings` | ✅ **نعم (Same Origin)** | نفس البروتوكول `https`، ونفس النطاق `app.target.com`، ونفس المنفذ `443`. |
| `http://app.target.com/login` | ❌ **لا (Cross-Origin)** | البروتوكول اختلف (`http` بدل `https`). |
| `https://app.target.com:8443/login` | ❌ **لا (Cross-Origin)** | المنفذ اختلف (`8443` بدل `443`). |
| `https://api.target.com/login` | ❌ **لا (Cross-Origin)** | النطاق الفرعي اختلف (`api.` بدل `app.`)، لكنهما يشتركان في نفس الـ **Site** (`target.com`)! |

### 2. ماذا يمنع قانون `SOP`؟ وماذا لا يمنع؟ (هنا يقع المبرمجون في الفخ!)
* **ما لا يمنعه `SOP` (مسموح افتراضياً)**:
  1. **إرسال الطلبات البسيطة (Cross-Origin Writes / Forms)**: موقع `evil.com` يستطيع إرسال نموذج `<form method="POST">` أو طلب `fetch(..., {mode: 'no-cors'})` إلى `target.com`! المتصفح **يرسل الطلب فعلاً وينفذه السيرفر**، وهكذا تحدث ثغرة **[[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses|CSRF]]**!
  2. **تضمين الموارد (Cross-Origin Embedding)**: موقع `evil.com` يستطيع تضمين `<script src="...">`، `<img>`، أو `<iframe src="https://target.com">` (إلا إذا منعه السيرفر بترويسة `X-Frame-Options`، وإلا تحدث ثغرة **[[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing|Clickjacking]]**).
* **ما يمنعه `SOP` بصرامة (ممنوع افتراضياً)**:
  * **قراءة الاستجابة (Cross-Origin Reads)**: المتصفح يرسل الطلب إلى `target.com`، لكن عندما تعود الاستجابة، **يمنع المتصفح كود الـ JS في `evil.com` من قراءة محتوى الاستجابة**... **إلا في حالتين يستغلهما صائدو الثغرات**:
    1. إذا أرسل سيرفر `target.com` ترويسة **CORS** خاطئة (`Access-Control-Allow-Origin: https://evil.com` + `Access-Control-Allow-Credentials: true`) ⬅️ راجع [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|ثغرات CORS]].
    2. إذا تواصلت الصفحتان عبر **`window.postMessage()`** بدون فحص `event.origin` ⬅️ راجع [[08-client-side-vulnerabilities/04-postmessage-and-dom/postmessage-vulnerabilities|ثغرات postMessage]].

---

## 🍪 سادساً: أسرار الـ Cookies في المتصفح (متى يرسلها المتصفح ومتى يحجبها؟)

أكثر سؤال يحيّر المبرمجين والصائدين: *"متى يرسل المتصفح الكوكيز مع الطلب إذا جاء الطلب من موقع خارجي (`evil.com`)؟"*  
الإجابة تعتمد على خاصية **`SameSite`** الموجودة على الكوكي في تبويب `Application -> Cookies`:

| قيمة `SameSite` على الكوكي | طلب `fetch/XHR` أو `<form POST>` من `evil.com` | الضغط على رابط `<a href>` أو تحويل صفحة كاملة (`Top-Level GET`) من `evil.com` | ماذا يعني ذلك لك كصائد ثغرات؟ |
|---|---|---|---|
| **`Strict`** | ❌ لا يرسل الكوكي أبداً | ❌ لا يرسل الكوكي حتى لو ضغط المستخدم على رابط عادي! | محمي ضد CSRF المباشر، لكن يمكن تجاوزه عبر **[[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt\|Client-Side Path Traversal (CSPT)]]** أو تحويل داخل نفس الموقع! |
| **`Lax` (الافتراضي في المتصفحات الحديثة)** | ❌ لا يرسل الكوكي في `POST` أو `fetch` | ✅ **يرسل الكوكي** إذا كان انتقال صفحة كاملة بطلب `GET`! | يمكنك استغلال **CSRF** إذا كان السيرفر يقبل تنفيذ العملية عبر `GET` أو عبر خدعة `_method=POST` (راجع [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|تجاوز SameSite=Lax]])! |
| **`None; Secure`** | ✅ **يرسل الكوكي في كل شيء!** (`POST`, `fetch`, `iframe`, `WebSocket`) | ✅ **يرسل الكوكي دائماً!** | **هدف ذهبي!** افحص فوراً [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|CSRF]]، و [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits\|CORS]]، و [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking\|اختطاف WebSockets (CSWSH)]]. |

---

## 🛠️ سابعاً: قائمة الفحص السريعة في المتصفح (`F12`) لأي موقع جديد (في 3 دقائق)

عندما تفتح أي موقع مستهدف، اضغط `F12` وافعل هذه الخطوات الـ 5 بالترتيب:

1. **شغّل سكريبت الكشف في `Console`** (الموجود في القسم الثالث أعلاه) لتعرف فوراً هل التوكن مخزن في `Cookies` أم `localStorage` أم `IndexedDB`.
2. **افحص `Application` ⬅️ `Cookies`**:
   * هل كوكي الجلسة تفتقد لعلم `HttpOnly`؟ (أي ثغرة XSS ستسرقها).
   * هل هي `SameSite=None`؟ (جرب CSRF و CORS و CSWSH).
3. **افحص `Application` ⬅️ `Local Storage` و `IndexedDB`**:
   * هل يوجد كائن JSON فيه خصائص مثل `"isAdmin": false` أو `"plan": "free"` أو `"featureFlags": {...}`؟ جرب تعديلها بالضغط المزدوج إلى `true` واعمل تحديث للصفحة (`F5`) — كثيراً ما تكشف لك واجهات الإدارة المخفية في الـ Frontend!
4. **افحص `Sources` / `Debugger` ⬅️ `Page` (شجرة الملفات)**:
   * هل ترى مجلداً برتقالياً مائلاً اسمه `webpack://` أو `src/`؟ هذا يعني أن المطورين نسوا ملفات الـ **Source Maps (`.js.map`)** مفعلة! يمكنك قراءة كود الـ React/TypeScript الأصلي بتعليقات المطورين كاملة!
5. **انتقل الآن لملف الترويسات والطلبات**:
   * افتح الملف المكمل لهذا الدليل: **[[0000x/http-requests-responses-and-headers|📡 تشريح الطلبات والاستجابات والترويسات (HTTP Requests, Responses & Custom Headers)]]** لتفهم كيف يقرأ الـ Backend كل ترويسة ترسلها من المتصفح أو من Burp Suite!

