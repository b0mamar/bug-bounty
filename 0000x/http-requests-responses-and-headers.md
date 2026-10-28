> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/browser-internals-and-storage|🌐 تشريح المتصفح والتخزين]] / [[0000x/bugs0x|🐞 فهرس جميع الثغرات (bugs0x)]]

---

# 📡 المرجع الشامل للطلبات والاستجابات والترويسات (HTTP Requests, Responses, Origins & Custom Headers)

> **لماذا هذا الملف هو سلاحك السري كمبرمج Full-Stack يصطاد الثغرات؟**  
> كمبرمج Full-Stack أنت تعرف كيف ترسل `fetch('/api/user')` وتستقبل `res.json()`، لكن في الواقع، الطلب لا يذهب من المتصفح إلى كود الـ Backend مباشرة!  
> الطلب يمر أولاً عبر **CDN (مثل Cloudflare)** ⬅️ ثم **Load Balancer / Reverse Proxy (مثل Nginx / AWS ALB)** ⬅️ ثم **Middleware في إطار العمل (Express / Spring / Laravel / Django)** ⬅️ وأخيراً كود المبرمج!  
> كل طبقة من هذه الطبقات تضيف أو تحذف أو تقرأ **ترويسات مخصصة (Custom Headers)**. عندما تفهم كيف تتعامل كل طبقة مع الترويسات، ومتى يرسل المتصفح ترويسة `Origin` ومتى يرسل `Origin: null`، ستكتشف ثغرات خطيرة (مثل تجاوز 403، وتسميم الكاش، وتسميم استعادة كلمة المرور، و CORS، و Hop-by-Hop) بمجرد إضافة ترويسة واحدة في Burp Suite!

---

## 🗺️ أولاً: رحلة الطلب الحقيقية وكيف يتعامل الـ Backend مع الترويسات المخصصة (Custom Headers)

انظر ماذا يحدث للطلب منذ خروجه من متصفحك حتى وصوله إلى كود الـ Backend:

```mermaid
flowchart LR
    Browser["💻 المتصفح أو Burp Suite\nيرسل الطلب الأصلي"] 
    -->|"1"| CDN["☁️ الطبقة 1: CDN / WAF\n(Cloudflare / Akamai)\nيقرأ Host و Cache Headers\nويضيف: CF-Connecting-IP"]
    -->|"2"| Proxy["🔀 الطبقة 2: Reverse Proxy\n(Nginx / HAProxy / Envoy)\nيضيف: X-Forwarded-For\nX-Forwarded-Host\nX-Forwarded-Proto\nويحذف ترويسات Connection"]
    -->|"3"| App["⚙️ الطبقة 3: Backend Framework\n(Node / Spring / Django / PHP)\nيحوّل كل الترويسات إلى أحرف صغيرة\nأو HTTP_X_... ويبني الروابط والصلاحيات!"]
```

### 🧠 كيف يقرأ كود الـ Backend الترويسات المخصصة؟ (ولماذا يخدعه صائدو الثغرات؟)

عندما ترسل في Burp Suite ترويسة مثل `X-Custom-Something: value`، إليك كيف يراها الـ Backend خلف الكواليس في أشهر اللغات:

| إطار العمل / اللغة | كيف يقرأ المبرمج الترويسة في الكود؟ | الخدعة الأمنية التي يقع فيها الـ Backend! |
|---|---|---|
| **Node.js / Express** | `req.headers['x-forwarded-for']`<br>*(يُحول كل الأسماء لأحرف صغيرة تلقائياً)* | إذا فعّل المبرمج `app.set('trust proxy', true)` ولم يحمِ السيرفر خلف البروكسي، فإنه يثق بأي ترويسة `X-Forwarded-For` أو `X-Forwarded-Host` ترسلها أنت من Burp! |
| **PHP / Laravel / Symfony** | `$_SERVER['HTTP_X_FORWARDED_FOR']`<br>*(يحول كل `-` إلى `_` ويضيف بادئة `HTTP_`)* | **خدعة تاريخية:** PHP يحول `X-My-Header` و `X_My_Header` إلى نفس الاسم `HTTP_X_MY_HEADER`! فإذا كان الـ WAF يمنع `X-Forwarded-For`، أرسلها بالشرطة السفلية `X_Forwarded_For` لتمر من الـ WAF ويقرأها PHP! |
| **Python (Django / Flask)** | `request.META['HTTP_X_FORWARDED_HOST']` أو `request.headers.get('X-Forwarded-Host')` | مثل PHP تماماً في WSGI؛ يحوّل الشرطات إلى `_`. كما أن `request.build_absolute_uri()` يعتمد على `Host` و `X-Forwarded-Host` لبناء رابط استعادة كلمة السر! |
| **Java (Spring Boot / Tomcat)** | `request.getHeader("X-Forwarded-Prefix")` | Spring يدعم ترويسة خطيرة جداً اسمها **`X-Forwarded-Prefix`** و **`X-Original-URL`** لبناء المسارات والتوجيهات الداخلية! |
| **Go (`net/http`)** | `r.Header.Get("X-Real-Ip")`<br>*(يحول أول حرف من كل كلمة لحرف كبير Canonicalization)* | إذا أرسلت ترويستين بنفس الاسم، `r.Header.Get()` يأخذ **الأولى فقط** بينما البروكسي قد يقرأ **الأخيرة**! |

---

## 🔥 ثانياً: أهم 5 عائلات من الترويسات المخصصة (Custom Headers) التي يجب أن تجربها في Burp Suite

كمبرمج، قد تنسى أسماء هذه الترويسات أثناء الصيد. إليك الجدول المرجعي الكامل مقسماً حسب الهدف:

### 1️⃣ ترويسات تزوير عنوان الـ IP والمصدر (IP Spoofing & Rate-Limit / 403 Bypass)
* **كيف يعالجها الـ Backend؟** عندما يكون السيرفر خلف Nginx أو Cloudflare، يكون الـ IP المباشر المتصل بالسيرفر هو IP البروكسي نفسه، لذلك يقرأ الـ Backend ترويسة `X-Forwarded-For` ليعرف عنوان IP المستخدم الحقيقي.
* **الخطأ القاتل:** إذا لم يقم البروكسي بمسح الترويسة التي يرسلها المستخدم، يمكنك إرسال `127.0.0.1` فيظن الـ Backend أنك تتصل من داخل الشبكة الداخلية للشركة، أو تغير الرقم في كل طلب لتجاوز حظر المحاولات (**[[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|Rate Limit Bypass]]**)!

```http
X-Forwarded-For: 127.0.0.1
X-Real-IP: 127.0.0.1
X-Client-IP: 127.0.0.1
True-Client-IP: 127.0.0.1
CF-Connecting-IP: 127.0.0.1
X-Originating-IP: 127.0.0.1
Forwarded: for=127.0.0.1;by=127.0.0.1;host=target.com
X-Custom-IP-Authorization: 127.0.0.1
```

### 2️⃣ ترويسات تزوير النطاق والمضيف (Host Header Poisoning & Cache Poisoning)
* **كيف يعالجها الـ Backend؟** عندما يريد الـ Backend إرسال إيميل "استعادة كلمة السر" أو بناء روابط ملفات الـ JS في الصفحة، يسأل: *"ما هو اسم النطاق الذي طلبه المستخدم؟"*. إذا وجد ترويسة `X-Forwarded-Host`، يفضلها على ترويسة `Host` الأصلية!
* **الاستغلال:** راجع [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم استعادة كلمة المرور]] و [[02-edge-and-infrastructure/02-web-cache-poisoning|تسميم الكاش]].

```http
X-Forwarded-Host: evil.com
X-Host: evil.com
X-Forwarded-Server: evil.com
X-HTTP-Host-Override: evil.com
Forwarded: host=evil.com
```

### 3️⃣ ترويسات تزوير المسار وتجاوز `403 Forbidden` (Path Override Headers)
* **كيف يعالجها الـ Backend؟** البروكسي الأمامي (Nginx/WAF) ينظر إلى السطر الأول `GET /admin HTTP/1.1` فيمنعك (`403 Forbidden`). لكن إذا طلبت المسار العادي `GET / HTTP/1.1` وأضفت ترويسة `X-Original-URL: /admin`، يمر الطلب من الـ WAF بسلام، ثم يقرأ إطار العمل في الخلفية (IIS / Spring / Symfony / Laravel) الترويسة ويعرض لك صفحة `/admin`! (راجع [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|تجاوز 403 عبر الترويسات]]).

```http
X-Original-URL: /admin
X-Rewrite-URL: /admin
X-Forwarded-Prefix: /admin
```

### 4️⃣ ترويسات تبديل طريقة الطلب (HTTP Method Override Headers)
* **كيف يعالجها الـ Backend؟** بعض الجدران النارية أو نماذج HTML لا تدعم `PUT` أو `DELETE` أو `PATCH`، فبرمج مطورو أطر العمل (Express `method-override`, Laravel, Rails, Spring) ميزة تقرأ الطريقة الحقيقية من ترويسة مخصصة!
* **الاستغلال:** إذا كان جدار الحماية يمنع `DELETE /api/users/105`، أرسل الطلب كـ `POST /api/users/105` وأضف إحدى هذه الترويسات:

```http
X-HTTP-Method-Override: DELETE
X-Method-Override: DELETE
X-HTTP-Method: DELETE
```

### 5️⃣ ترويسة `Connection` وتلاعب الـ Hop-by-Hop (حذف ترويسات الأمان قبل وصولها للـ Backend!)
* **كيف يعالجها البروكسي؟** حسب معيار HTTP/1.1، أي اسم ترويسة تكتبه داخل ترويسة `Connection:` يقوم البروكسي العكسي **بحذفه من الطلب قبل إرساله إلى الـ Backend**!
* **الاستغلال:** إذا كان البروكسي يضيف ترويسة `X-Forwarded-For` ليعرف السيرفر عنوانك ويحظرك، أو يضيف `X-Authenticated-User`، يمكنك إرسال:
```http
Connection: close, X-Forwarded-For
```
فيقوم البروكسي بحذفها قبل أن تصل للـ Backend! (راجع [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|ترويسات Hop-by-Hop]]).

---

## 🌐 ثالثاً: كل حالات ترويسات `Origin` و `Referer` و `Sec-Fetch-*` (متى تتغير؟ وماذا تعني كل حالة؟)

أنت ذكرت في سؤالك: *"ترويسات الـ Origin والـ Request والـ Response أعرف أن هناك حالات كثيرة وكل حالة تحتوي على ترويسات مختلفة، أريد أن أفهمها كلها!"*  
هذا أهم جزء لفهم ثغرات **CORS** و **CSRF** و **Open Redirect** و **Token Leakage**. إليك الحالات الـ 5 بالتفصيل:

### 📊 مقارنة شاملة بين ترويسات المصدر الأربع في الطلب (Request):

| الترويسة | ماذا تحتوي بالضبط؟ | مثال | متى يرسلها المتصفح؟ |
|---|---|---|---|
| **`Host`** | اسم نطاق السيرفر **المستقبِل** للطلب (الهدف) | `Host: api.target.com` | **في كل طلب HTTP بدون استثناء!** (في HTTP/2 تُسمى `:authority`). |
| **`Origin`** | البروتوكول + النطاق + المنفذ للموقع **الذي أطلق الطلب** (بدون المسار!) | `Origin: https://app.target.com` | 1. في جميع طلبات **Cross-Origin** (`fetch`, `XHR`).<br>2. في جميع طلبات **`POST` / `PUT` / `DELETE`** حتى لو كانت من نفس الموقع (`Same-Origin`)!<br>3. في اتصال **WebSockets** (`Upgrade: websocket`).<br>*(ملاحظة: لا يرسلها المتصفح في طلبات `GET` العادية لتصفح الصفحات من نفس الموقع!)* |
| **`Referer`** | الرابط الكامل (**مع المسار والـ Query String!**) للصفحة التي كنت فيها قبل الطلب | `Referer: https://app.target.com/reset?token=secret123` | عند الضغط على الروابط `<a href>`، أو تحميل الصور والسكربتات، أو إرسال النماذج (ما لم تمنعه ترويسة `Referrer-Policy`). |
| **`Sec-Fetch-*`** | 4 ترويسات أمنية حديثة يضيفها المتصفح تلقائياً ولا يستطيع الـ JS تزويرها | `Sec-Fetch-Site: cross-site`<br>`Sec-Fetch-Mode: cors`<br>`Sec-Fetch-Dest: empty` | في جميع المتصفحات الحديثة لإخبار الـ Backend من أين جاء الطلب وكيف أُرسل! |

---

### 🔍 الحالات الـ 4 لترويسة `Origin` (متى تكون موجودة؟ متى تكون `null`؟ ومتى تختفي؟)

```mermaid
flowchart TD
    Req["📡 المتصفح يرسل طلباً إلى https://api.target.com"] --> Case{"ما هي حالة الطلب؟"}
    
    Case -- "الحالة 1: طلب GET عادي في شريط العنوان\nأو رابط <a href> من نفس الموقع" --> C1["❌ لا يرسل ترويسة Origin أصلاً!\nيرسل فقط Referer + Sec-Fetch-Site: same-origin"]
    
    Case -- "الحالة 2: طلب POST (Form) أو طلب Fetch/XHR\nمن https://app.target.com" --> C2["✅ يرسل:\nOrigin: https://app.target.com\nSec-Fetch-Site: same-site"]
    
    Case -- "الحالة 3: طلب Fetch/XHR أو Form\nمن موقع خارجي https://evil.com" --> C3["⚠️ يرسل:\nOrigin: https://evil.com\nSec-Fetch-Site: cross-site"]
    
    Case -- "الحالة 4: طلب يخرج من <iframe sandbox>\nأو ملف محلي file:// أو data: URI\nأو تحويل 302 عبر موقعين مختلفين" --> C4["💣 يرسل القيمة السحرية:\nOrigin: null"]
```

> [!WARNING]
> **لماذا الحالة رقم 4 (`Origin: null`) خطيرة جداً في صيد الثغرات؟**  
> كثير من المبرمجين يضعون في إعدادات السيرفر السماح بـ `Origin: null` لظنهم أنها تُستخدم فقط أثناء التطوير المحلي (`file://`).  
> كصائد ثغرات، إذا أرسلت في Burp Suite ترويسة `Origin: null` فردّ السيرفر بـ:
> ```http
> Access-Control-Allow-Origin: null
> Access-Control-Allow-Credentials: true
> ```
> فهذا يعني أنك تستطيع سرقة بيانات أي مستخدم من أي موقع في العالم بمجرد وضع كود الـ Exploit داخل `<iframe sandbox="allow-scripts allow-top-navigation allow-forms" srcdoc="<script>fetch(...)</script>"></iframe>` لأن الـ `sandboxed iframe` يجبر المتصفح على إرسال `Origin: null`! (راجع [[08-client-side-vulnerabilities/02-csrf-and-cors/cors-null-and-subdomain-exploits|استغلال CORS Null Origin]]).

---

### 🔄 الحالات الـ 3 لطلبات الـ CORS (Simple Request مقابل Preflight `OPTIONS` Request)

لماذا أحياناً يرسل المتصفح طلب `OPTIONS` قبل طلبك، وأحياناً يرسل الطلب مباشرة؟

| الحالة | متى تحدث؟ | ماذا يفعل المتصفح؟ | الترويسات التي ترسل وتستقبل |
|---|---|---|---|
| **1. طلب بسيط (Simple CORS Request)** | عندما تكون الطريقة `GET` أو `HEAD` أو `POST`، ونوع المحتوى `Content-Type` هو واحد من ثلاثة فقط:<br>1. `application/x-www-form-urlencoded`<br>2. `multipart/form-data`<br>3. `text/plain`<br>**وبدون أي ترويسات مخصصة!** | يرسل المتصفح الطلب **مباشرة للسيرفر وينفذه السيرفر فوراً!** ثم ينظر المتصفح لترويسات الاستجابة ليقرر هل يسمح لكود الـ JS بقراءة الرد أم يحجبه. | **الطلب:**<br>`Origin: https://evil.com`<br>`Cookie: session=xyz`<br><br>**الاستجابة (إذا كان مصاباً):**<br>`Access-Control-Allow-Origin: https://evil.com`<br>`Access-Control-Allow-Credentials: true` |
| **2. طلب مسبوق بفحص (Preflighted Request)** | إذا كان الطلب `PUT` أو `DELETE`، **أو** كان `Content-Type: application/json`، **أو** أضاف الكود ترويسة مخصصة مثل `Authorization:` أو `X-API-Key:`. | **لا يرسل المتصفح الطلب الأصلي فوراً!**<br>يرسل أولاً طلب استئذان **`OPTIONS`** (بدون كوكيز!). إذا وافق السيرفر، يرسل المتصفح الطلب الحقيقي. | **طلب الـ Preflight (`OPTIONS`):**<br>`Origin: https://evil.com`<br>`Access-Control-Request-Method: PUT`<br>`Access-Control-Request-Headers: content-type, x-custom`<br><br>**استجابة الـ Preflight:**<br>`Access-Control-Allow-Origin: https://evil.com`<br>`Access-Control-Allow-Methods: GET, POST, PUT, DELETE`<br>`Access-Control-Allow-Headers: content-type, x-custom` |
| **3. خدعة تحويل `application/json` إلى Simple Request في CSRF!** | عندما يقول المطور: *"موقعي يقبل JSON فقط ولا يضع ترويسات CORS، إذن أنا محمي من CSRF لأن المتصفح سيوقف الطلب عند `OPTIONS`!"* | **كيف تخدعه؟** إذا لم يتحقق الـ Backend بصرامة من ترويسة `Content-Type: application/json`، أرسل نموذج HTML `<form enctype="text/plain">` وضع الـ JSON داخله! سيرسله المتصفح كـ **Simple Request** بدون `OPTIONS` نهائياً! | راجع تفاصيل الخدعة بالكامل في [[08-client-side-vulnerabilities/02-csrf-and-cors/samesite-and-csrf-bypasses\|تجاوز حماية JSON CSRF]]. |

---

## 📋 رابعاً: قاموس ترويسات الطلب والاستجابة الشامل (حسب كل حالة تواجهك في Burp Suite)

عندما تفتح أي طلب واستجابة في **Burp Repeater**، استخدم هذه الجداول لتقرأ الترويسات كخبير أمني:

### الحالة أ: ترويسات `Sec-Fetch-*` (ترويسات سياق المتصفح الحديثة)
المتصفح يرسل هذه الترويسات الأربعة ليخبر السيرفر كيف خرج الطلب. بعض الجدران النارية الحديثة تتحقق منها لمنع CSRF:
* **`Sec-Fetch-Site`**:
  * `same-origin`: الطلب من نفس النطاق والمنفذ (`app.target.com` ⬅️ `app.target.com`).
  * `same-site`: الطلب من نطاق فرعي لنفس الشركة (`marketing.target.com` ⬅️ `app.target.com`). **مهم جداً:** إذا وجدت XSS في أي نطاق فرعي تافه، ستكون قيمة `Sec-Fetch-Site` هي `same-site`، مما يتجاوز معظم حمايات الـ CSRF و `SameSite=Lax`!
  * `cross-site`: الطلب قادم من موقع خارجي (`evil.com` ⬅️ `app.target.com`).
  * `none`: المستخدم كتب الرابط بيده في شريط العنوان أو فتحه من المفضلة (Bookmarks).
* **`Sec-Fetch-Mode`**: `navigate` (انتقال صفحة كاملة) | `cors` (طلب JS عبر CORS) | `no-cors` (طلب صورة/سكربت أو نموذج) | `websocket`.
* **`Sec-Fetch-Dest`**: `document` | `iframe` | `script` | `image` | `empty` (في طلبات `fetch`/`XHR`).

### الحالة ب: ترويسات الكاش (Caching Headers — في الطلب والاستجابة)

| الترويسة | هل هي في Request أم Response؟ | ماذا تعني للـ Backend والكاش؟ | كيف تستغلها في الصيد؟ |
|---|---|---|---|
| **`Cache-Control`** | في الاثنين | `no-store` (يمنع التخزين تماماً)، `private` (يخزن في المتصفح فقط وليس في CDN)، `public, max-age=3600` (يخزن في الـ CDN لكل الزوار لمدة ساعة!). | إذا رأيت `public` أو `X-Cache: HIT` على صفحة ديناميكية، افحص فوراً [[02-edge-and-infrastructure/02-web-cache-poisoning\|Web Cache Poisoning]]! |
| **`Vary`** | Response | تخبر الـ CDN: *"لقد بنيت هذه الصفحة اعتماداً على الترويسة الفلانية، فلا تعطِ نفس النسخة لشخصين تختلف عندهما هذه الترويسة!"* (مثال: `Vary: Origin` أو `Vary: User-Agent`). | إذا كان السيرفر يعكس ترويسة `Origin` أو `X-Forwarded-Host` في الصفحة **ولم يضعها داخل ترويسة `Vary`**، يمكنك تسميم الكاش لجميع زوار الموقع! |
| **`X-Cache` / `CF-Cache-Status`** | Response | تخبرك هل الرد جاء من الكاش (`HIT`) أم من السيرفر الأصلي (`MISS` / `DYNAMIC`). | المؤشر الأول لاكتشاف ثغرات الكاش. |
| **`If-None-Match` & `ETag`** | Request / Response | بصمة الملف؛ إذا لم يتغير الملف يرجع السيرفر `304 Not Modified`. | أحياناً يمكنك قراءة `ETag` أو التلاعب به لتجاوز الكاش. |

### الحالة ج: ترويسات نوع المحتوى والتفاوض (`Content-Type` vs `Accept`)
هذا من أروع الأسرار التي يغفل عنها المبرمجون:
* **`Content-Type` (في الـ Request)**: تخبر الـ Backend *"بأي صيغة أرسلتُ لك البيانات في جسم الطلب (Body)؟"*.
  * **خدعة الصائد (Content-Type Switching)**: إذا رأيت طلباً يرسل `Content-Type: application/json`، غيّره في Burp إلى **`Content-Type: application/xml`** وحوّل الـ JSON إلى XML! كثير من أطر العمل (مثل Spring و Express مع بعض المكتبات و PHP) تقبل XML تلقائياً، وفجأة تفتح لنفسك باب ثغرة **[[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|XXE Injection]]**!
  * أو غيّره من `application/x-www-form-urlencoded` إلى `application/json` لتمرير مصفوفات أو كائنات (`{"password": {"$ne": null}}`) واستغلال **[[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|NoSQL Injection]]** أو **[[06-api-and-modern-web/04-prototype-pollution/prototype-pollution|Prototype Pollution]]**!
* **`Accept` (في الـ Request)**: تخبر الـ Backend *"بأي صيغة تريدني أن أردّ عليك في الـ Response؟"*.
  * **خدعة الصائد**: إذا كان رابط `/api/users/1` يرجع `403 Forbidden` عندما تطلبه بـ `Accept: text/html`، غيّر الترويسة إلى **`Accept: application/json`** أو **`Accept: application/xml`** — أحياناً يكون فحص الصلاحيات مطبقاً على عرض الـ HTML فقط وليس على محول الـ JSON!

### الحالة د: ترويسات الحماية في الاستجابة (Security Response Headers) وماذا يحدث عند غيابها

| ترويسة الاستجابة (Response Header) | وظيفتها في المتصفح | إذا كانت مفقودة أو مضبوطة بشكل خاطئ، أي ثغرة تفتح لك؟ |
|---|---|---|
| **`Content-Security-Policy (CSP)`** | تحدد للمتصفح من أين يُسمح بتحميل وتشغيل أكواد الـ JS والصور والاتصالات (`script-src`, `connect-src`, `frame-ancestors`). | إذا كانت مفقودة أو تحتوي على `'unsafe-inline'` أو `'unsafe-eval'` أو نطاق مفتوح `*.googleapis.com` ⬅️ أي ثغرة [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads\|XSS]] ستعمل فوراً بدون عوائق! |
| **`X-Frame-Options`** (أو `CSP: frame-ancestors`) | تمنع المواقع الخارجية من وضع الموقع داخل `<iframe>` شفاف (`DENY` أو `SAMEORIGIN`). | إذا كانت مفقودة ⬅️ الموقع مصاب بـ **[[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/clickjacking-poc-framing\|Clickjacking]]**! |
| **`X-Content-Type-Options: nosniff`** | تمنع المتصفح من "تخمين" نوع الملف (`MIME Sniffing`) وتجبره على الالتزام بـ `Content-Type` الذي أرسله السيرفر. | إذا كانت مفقودة ورفعتَ ملف صورة أو نص يحتوي على كود HTML/JS، قد ينفذه المتصفح كصفحة HTML ⬅️ **[[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses\|XSS عبر رفع الملفات]]**! |
| **`Referrer-Policy`** | تتحكم في كمية المعلومات التي يرسلها المتصفح في ترويسة `Referer` عند الانتقال لموقع خارجي (`no-referrer`, `origin`, `unsafe-url`). | إذا كانت `unsafe-url` أو مفقودة في صفحة تحتوي على توكن في الرابط (`?token=`) ⬅️ **[[03-authentication-workflow/04-password-reset/token-leakage-and-prediction\|سرقة التوكن عبر Referer]]**! |

---

## ⚡ خامساً: ملخص عملي — 6 اختبارات ترويسات تطبقها على أي طلب في Burp Repeater خلال 60 ثانية!

عندما تمسك بطلب مهم في Burp Suite (مثل تسجيل دخول، استعادة كلمة سر، `/admin`، أو `/api/v1/user`)، جرب هذه الضربات الـ 6 بالترتيب:

1. **ضربة الـ CORS**: أضف ترويسة `Origin: https://evil.com` ثم `Origin: null` ثم `Origin: https://target.com.evil.com` وانظر هل تنعكس في `Access-Control-Allow-Origin` مع `Access-Control-Allow-Credentials: true`؟
2. **ضربة تسميم الـ Host**: في طلبات استعادة كلمة السر أو الصفحات المخبأة في الكاش، أضف `X-Forwarded-Host: evil.com` و `X-Host: evil.com` وانظر هل يظهر `evil.com` داخل جسم الاستجابة أو في رابط الإيميل؟
3. **ضربة تجاوز `403` و `Rate Limit`**: أضف `X-Forwarded-For: 127.0.0.1` و `X-Original-URL: /target-path`.
4. **ضربة تبديل طريقة الطلب (Method Override)**: غيّر `GET` إلى `POST` وأضف `X-HTTP-Method-Override: PUT` أو `DELETE`.
5. **ضربة تبديل `Content-Type`**: غيّر `Content-Type: application/json` إلى `Content-Type: application/xml` لاختبار **XXE**، أو أرسل كائنات متداخلة لاختبار **NoSQLi** و **Prototype Pollution**.
6. **ضربة CRLF Injection**: إذا كان هناك معامل ينعكس في أي ترويسة استجابة (مثل `Location` أو `Set-Cookie`)، احقن `%0d%0aSet-Cookie:admin=true` لكسر الترويسة وحقن ترويسات جديدة (راجع [[02-edge-and-infrastructure/06-crlf-injection|ثغرة CRLF Injection]]).

---

## 🔗 روابط للانتقال السريع:
- 🌐 **العودة لملف تشريح المتصفح والتخزين المحلي**: [[0000x/browser-internals-and-storage|🌐 تشريح المتصفح الشامل (Tokens, LocalStorage, IndexedDB & Cache)]]
- 🎯 **العودة لمسارات الصيد التنفيذية**: [[0000x/README|0000x المسارات التنفيذية]]
- 🐞 **فهرس جميع الثغرات الـ 79**: [[0000x/bugs0x|bugs0x — الفهرس الشامل لجميع الثغرات]]

