> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/http-requests-responses-and-headers|📡 تشريح الطلبات والترويسات]] / [[0000x/recon-full-guide|🚀 الاستطلاع الهجين الخفيف]]

---

# 🕵️‍♂️ دليل المحترفين لتدوير الـ IP وتجنب الحظر أثناء الصيد (Pro IP Rotation & Anti-Ban Architecture)

> **لماذا يُحظر صائدو الثغرات المبتدئون بعد 5 دقائق بينما يفحص المحترفون لساعات بدون حظر؟**  
> أكبر خطأ يفعله المبتدئ هو تشغيل VPN مجاني أو شبكة Tor أو قوائم بروكسي مجانية (`free-proxy-list`)، فيتفاجأ بأن **Cloudflare** و **Akamai** و **AWS WAF** يحظرونه فوراً حتى قبل أن يرسل أي فحص!  
> السبب أن جدران الحماية الحديثة لا تحظر عنوان الـ IP فقط، بل تفحص **سمعة مزود الخدمة (ASN Reputation)**، و**بصمة اتصال الـ TLS (JA3/JA4 Fingerprint)**، ومعدل الطلبات.  
>
> في هذا الدليل الاحترافي، ستتعلم **الطرق الهندسية الـ 5 التي يستخدمها كبار الصائدين** لتغيير الـ IP تلقائياً مع كل طلب أو توجيه أدوات الفحص فقط عبر بروكسي معزول **دون أن تفصل شبكة الإنترنت الأساسية في جهازك نهائياً!**

---

## ❌ أولاً: لماذا تفشل الطرق التقليدية (Tor / Free Proxies / Full-PC VPN)؟

| الطريقة التقليدية | لماذا تفشل في صيد الثغرات الحقيقي؟ |
|---|---|
| **شبكة Tor (`tor` / `torsocks`)** | 99% من مواقع الشركات المحمية بـ Cloudflare أو Akamai تحظر جميع نقاط خروج Tor (`Tor Exit Nodes`) تلقائياً بكود `403 Forbidden` أو Captcha مستحيلة. |
| **البروكسيات المجانية العامّة** | بطيئة جداً، مكشوفة ومصنفة كـ Spam في جميع قواعد بيانات الحماية، وخطيرة لأن أصحابها يتنصتون على التوكنات وجلساتك! |
| **تشغيل VPN كامل على الجهاز** | يقطع اتصالك في الجهاز كله في كل مرة تغير فيها الدولة، وعندما يحظرك الـ WAF على سيرفر الـ VPN تضطر لإيقاف عملك وتبديل السيرفر يدوياً كل دقيقتين! |

---

## 🗺️ ثانياً: خريطة الحلول الاحترافية الـ 5 (تعمل داخل الأدوات فقط بدون قطع شبكتك!)

```mermaid
flowchart TD
    Hunter["💻 جهازك (Kali / Host PC)\nشبكتك المنزلية تبقى ثابتة ومستقرة 100%"] --> Choice{"كيف توجه طلبات Burp Suite وأدوات الـ CLI؟"}
    
    Choice -- "1️⃣ الطريقة الأولى (إلزامية)" --> M1["🏷️ ترويسة البرنامج الرسمية (Bug Bounty Header)\nإعفاء رسمي من حظر الـ WAF"]
    Choice -- "2️⃣ الطريقة الثانية (الأقوى مجاناً)" --> M2["☁️ AWS API Gateway Rotation (FireProx / IP Rotate)\nتغيير الـ IP تلقائياً مع كل Request واحد!"]
    Choice -- "3️⃣ الطريقة الثالثة (بروكسي معزول)" --> M3["🧦 SOCKS5 Split-Proxy (127.0.0.1:1080)\nعبر Cloudflare WARP Proxy أو SSH Tunnel"]
    Choice -- "4️⃣ الطريقة الرابعة (تجاوز بصمة الأداة)" --> M4["🎭 تزوير بصمة TLS (JA3/JA4 Impersonation)\nجعل أدوات الـ CLI تبدو كمتصفح Chrome حقيقي"]
    Choice -- "5️⃣ الطريقة الخامسة (في طبقة HTTP)" --> M5["🔀 ترويسات IP Spoofing + ضبط السرعة الذكي (-rl)"]
```

---

## 🏷️ الطريقة الأولى: استخدام ترويسة الصائد الرسمية (The #1 Official WAF Whitelist)

قبل أن تفكر في إخفاء الـ IP، تذكر أنك في **Bug Bounty قانوني**:
* معظم البرامج على **HackerOne** و **Bugcrowd** و **Intigriti** تطلب منك في صفحة القوانين (Scope Page) إضافة ترويسة مخصصة، مثل:
  * `X-Bug-Bounty: HackerOne-<username>`
  * `User-Agent: Mozilla/5.0 ... Bugcrowd-<username>`
* **لماذا يفعلون ذلك؟** ليس فقط لمراقبة الترافيك، بل لأن كثيراً من الشركات تضيف قاعدة في **Cloudflare / WAF** تقول: *"إذا كان الطلب يحتوي على ترويسة `X-Bug-Bounty`، ارفع عنه الحظر التلقائي (Rate Limit Exemption)!"*.

### كيف تضبطها في Burp Suite مرة واحدة لتضاف لكل طلب تلقائياً؟
1. افتح **Burp Suite** ⬅️ اذهب إلى **`Settings`** ⬅️ **`Tools`** ⬅️ **`Proxy`**.
2. انزل إلى قسم **`Match and Replace rules`** واضغط **`Add`**:
   * **Type**: `Request header`
   * **Match**: *(اتركه فارغاً لإضافة ترويسة جديدة)*
   * **Replace**: `X-Bug-Bounty: HackerOne-YourUsername`
3. وفي أدوات الـ Terminal أضف دائماً علم `-H`:
   ```bash
   httpx -l urls.txt -H "X-Bug-Bounty: HackerOne-YourUsername" -rl 30
   ffuf -u https://target.com/FUZZ -w wordlist.txt -H "X-Bug-Bounty: HackerOne-YourUsername"
   ```

---

## ☁️ الطريقة الثانية (سلاح المحترفين السري): تدوير الـ IP مع كل طلب عبر AWS API Gateway (`FireProx` & `IP Rotate`)

هذه هي **أقوى طريقة احترافية في عالم الـ Bug Bounty على الإطلاق**:
* **كيف تعمل الفكرة؟**  
  بدلاً من إرسال الطلب من جهازك إلى `https://api.target.com` مباشرة، تقوم بإنشاء نقطة نهاية على خدمة **Amazon API Gateway** (مجاناً ضمن الـ **AWS Free Tier** الذي يعطيك **مليون طلب مجاني شهرياً**!).  
  عندما ترسل طلبك إلى رابط AWS API Gateway، تقوم سحابة أمازون بإعادة توجيه الطلب إلى `api.target.com`، ولكن **المفاجأة:** أمازون تمتلك آلاف عناوين الـ IP في مراكز بياناتها، ومع **كل طلب جديد (Every Single Request)** يخرج الطلب إلى الهدف من **عنوان IP مختلف تماماً**!
* **النتيجة:** لو أرسلت 1,000 طلب لتخمين مسارات أو فحص OTP/Rate-Limit، يراها السيرفر الهدف وكأنها قادمة من **1,000 جهاز مختلف حول العالم**، بينما أنت جالس على نفس شبكتك بدون أي VPN!

```mermaid
sequenceDiagram
    participant You as 💻 Burp Suite / FFUF (جهازك)
    participant AWS as ☁️ AWS API Gateway (FireProx)
    participant Target as 🎯 السيرفر الهدف (api.target.com)
    
    You->>AWS: Request #1 (تخمين مسار أو كود)
    AWS->>Target: يخرج من IP: 54.210.11.42
    You->>AWS: Request #2
    AWS->>Target: يخرج من IP: 3.88.149.105 (IP جديد تلقائياً!)
    You->>AWS: Request #3
    AWS->>Target: يخرج من IP: 18.204.99.12 (IP جديد تلقائياً!)
```

### أ) كيف تشغلها داخل Burp Suite بضغطة زر؟ (إضافة `IP Rotate`)
1. أنشئ حساب **AWS Free Tier** واستخرج مفتاحي (`Access Key ID` و `Secret Access Key`) بصلاحية `AmazonAPIGatewayAdministrator`.
2. داخل **Burp Suite** ⬅️ افتح تبويب **`Extensions`** ⬅️ **`BApp Store`**.
3. ابحث عن إضافة **`IP Rotate`** وثبتها (تتطلب Jython).
4. افتح تبويب **`IP Rotate`** الجديد في Burp:
   * ضع `Access Key` و `Secret Key`.
   * اختر الهدف (`Target Host`) واضغط **`Enable`**.
5. الآن، أي طلب يخرج من **Burp Repeater / Intruder / Scanner** إلى هذا الهدف سيمر عبر AWS API Gateway بـ **IP جديد لكل طلب تلقائياً**!

### ب) كيف تشغلها من الـ Terminal لأدوات مثل `ffuf` و `nuclei`؟ (أداة `FireProx`)
```bash
# 1. تثبيت أداة FireProx الخفيفة بلغة Python
git clone https://github.com/ustayready/fireprox /opt/fireprox
pip3 install -r /opt/fireprox/requirements.txt --break-system-packages 2>/dev/null || true

# 2. إنشاء رابط API Gateway مؤقت يوجه إلى موقع الهدف (مثلاً https://api.target.com)
python3 /opt/fireprox/fire.py --access_key YOUR_AWS_KEY --secret_access_key YOUR_AWS_SECRET \
    --region us-east-1 --command create --url https://api.target.com

# سيطبع لك رابطاً مثل: https://abc123xyz.execute-api.us-east-1.amazonaws.com/fireprox/
# 3. الآن استخدم هذا الرابط في ffuf وستحصل على IP جديد في كل طلب!
ffuf -u https://abc123xyz.execute-api.us-east-1.amazonaws.com/fireprox/FUZZ -w wordlist.txt -mc 200,403

# 4. بعد انتهاء الفحص، احذف الـ Gateway بضغطة زر:
python3 /opt/fireprox/fire.py --access_key YOUR_AWS_KEY --secret_access_key YOUR_AWS_SECRET \
    --region us-east-1 --command delete --api_id abc123xyz
```

---

## 🧦 الطريقة الثالثة: البروكسي المعزول (`SOCKS5 Split-Proxy`) — غيّر IP أدواتك فقط بدون لمس شبكة جهازك!

إذا كنت لا تريد أن تتأثر سرعة تصفحك أو اتصال الـ VM، **لا تشغل VPN على النظام كله أبداً!**  
بدلاً من ذلك، افتح **منفذ SOCKS5 محلي (`127.0.0.1:1080` أو `127.0.0.1:40000`)** على جهازك، واجعل **Burp Suite** أو أداة الـ CLI فقط هي التي تمر عبره!

إليك أفضل 3 طرق لفتح منفذ SOCKS5 نظيف وسريع في ثوانٍ:

### 1️⃣ استخدام Cloudflare WARP في وضع البروكسي المعزول (`warp-cli proxy mode` — مجاني ونظيف جداً!)
خدمة **Cloudflare WARP** مجانية وتعطيك عناوين IP تابعة لشبكة Cloudflare نفسها (لذلك نادراً ما تحظرها مواقع Cloudflare!). والأجمل أنه يمكنك تشغيلها **كبروكسي SOCKS5 محلي فقط** بدون تغيير شبكة جهازك:

```bash
# 1. بعد تثبيت cloudflare-warp على اللينكس، سجّل الجهاز مرة واحدة:
warp-cli registration new

# 2. حوله إلى وضع البروكسي فقط (وليس VPN كامل للنظام!) وحدد المنفذ 40000:
warp-cli mode proxy
warp-cli proxy port 40000
warp-cli connect

# 3. اختبر الآن: الإنترنت العادي في جهازك هو شبكتك الحقيقية،
# بينما أي أداة توجهها للمنفذ 40000 ستخرج بـ IP جديد من Cloudflare!
curl -s https://ifconfig.me                        # يطبع IP منزلك الحقيقي
curl -s -x socks5://127.0.0.1:40000 https://ifconfig.me  # يطبع IP Cloudflare WARP!

# 💡 وإذا حُظر هذا الـ IP، غيّره في ثانية واحدة بأمر:
warp-cli disconnect && sleep 1 && warp-cli connect
```

### 2️⃣ نفق SSH السريع عبر سيرفر VPS خارجي (`ssh -D`)
إذا كان لديك أي سيرفر VPS رخيص (بـ \$3 أو \$5 شهرياً على Hetzner أو DigitalOcean أو AWS Lightsail):
```bash
# يفتح منفذ SOCKS5 على جهازك (127.0.0.1:1080) يوجه الطلبات عبر الـ VPS في الخلفية!
ssh -D 1080 -q -C -N user@your-vps-ip &
```

### 3️⃣ كيف تربط هذا الـ SOCKS5 داخل Burp Suite وأدوات الـ CLI؟
* **في Burp Suite**:
  * افتح **`Settings`** ⬅️ **`Network`** ⬅️ **`Connections`**.
  * انزل إلى **`SOCKS Proxy`**:
    * ضع **`SOCKS proxy host`**: `127.0.0.1`
    * ضع **`SOCKS proxy port`**: `40000` (أو `1080`)
    * فعّل خيار **`Use SOCKS proxy`** و **`Do DNS lookups over SOCKS proxy`**.
  * الآن يمكنك إيقاف وتشغيل البروكسي بضغطة زر من داخل Burp بدون لمس إعدادات شبكة الكالي!
* **في جميع أدوات الاستطلاع والـ Fuzzing**:
  ```bash
  # في httpx و katana و nuclei و subfinder:
  httpx -l urls.txt -proxy socks5://127.0.0.1:40000

  # في ffuf:
  ffuf -u https://target.com/FUZZ -w wordlist.txt -x socks5://127.0.0.1:40000

  # أو لأي أداة لا تدعم علم البروكسي، استخدم proxychains4:
  proxychains4 -q arjun -u https://target.com/api/v1/users
  ```

---

## 🎭 الطريقة الرابعة: لماذا يحظرك Cloudflare حتى لو غيرت الـ IP؟ (خدعة بصمة `TLS JA3/JA4`)

كثير من الصائدين يغيرون الـ IP ويضعون `User-Agent: Mozilla/5.0...` خاص بمتصفح Chrome، ومع ذلك يحظرهم Cloudflare أو Akamai من **أول طلب**! لماذا؟
* **السر الهندسي (TLS Fingerprinting - JA3/JA4)**:
  عندما يبدأ اتصال `HTTPS` (قبل أن تُرسل أي ترويسة `User-Agent` أصلاً!)، يرسل برنامجك حزمة اسمها **`TLS Client Hello`** تحتوي على قائمة خوارزميات التشفير وترتيبها (`Cipher Suites & Extensions`).
  * مكتبة `Go-http-client` (في `ffuf` و `nuclei`) ومكتبة `python-requests` لها بصمة `TLS Client Hello` مميزة ومختلفة تماماً عن متصفح Chrome أو Firefox الحقيقي!
  * جدار الحماية يرى أنك تدعي أنك Chrome في الـ `User-Agent`، لكن بصمة الـ TLS الخاصة بك تقول أنك `python-requests`، فيحظرك فوراً!

### ✅ كيف تتجاوز حظر بصمة الـ TLS في أدواتك؟
1. **في أداة `httpx` و `katana` الحديثة**:
   أضافت ProjectDiscovery ميزة سحرية اسمها **`-tlsi` (`-tls-impersonate`)** تقلد بصمة TLS الخاصة بمتصفح Chrome/Firefox الحقيقي!
   ```bash
   httpx -l urls.txt -tlsi -random-agent
   ```
2. **في Burp Suite**:
   من `Settings` ⬅️ `Network` ⬅️ `TLS` ⬅️ يمكنك تغيير إعدادات `TLS Negotiation` إذا كان الهدف يحظر بصمة الجافا الافتراضية.
3. **في سكربتات Python الخاصة بك**:
   بدلاً من استخدام `import requests` العادية التي يحظرها Cloudflare فوراً، استخدم مكتبة **`curl_cffi`** التي تنتحل بصمة متصفح Chrome الحقيقي (`chrome120`):
   ```python
   from curl_cffi import requests
   # يرسل الطلب ببصمة TLS مطابقة 100% لمتصفح Chrome الحقيقي فلا يحظرك Cloudflare!
   r = requests.get("https://target.com/api/v1/data", impersonate="chrome120")
   ```

---

## 🔀 الطريقة الخامسة: تجاوز حظر الـ API من داخل بروتوكول HTTP نفسه (بدون تغيير IP جهازك!)

في كثير من الأحيان، لا يكون الحظر من جدار حماية خارجي (Cloudflare)، بل يكون **مكتوباً في كود الـ API نفسه** (مثلاً مكتبة `express-rate-limit` في Node.js أو `django-ratelimit`).  
هنا يمكنك خداع الـ Backend ليظن أن كل طلب قادم من IP جديد عبر **ترويسات البروكسي العكسي** التي شرحناها في [[0000x/http-requests-responses-and-headers|مرجع الترويسات]]!

### 1. تدوير ترويسة `X-Forwarded-For` تلقائياً:
إذا كان الـ Backend يقرأ عنوان الـ IP من ترويسة `X-Forwarded-For` أو `X-Real-IP` أو `True-Client-IP` لحساب عدد المحاولات، أضف هذه الترويسات مع رقم عشوائي يتغير في كل طلب (أو استخدم إضافة **`Bypass WAF`** في Burp):
```http
X-Forwarded-For: 10.0.0.§1§
X-Real-IP: 10.0.0.§1§
Client-IP: 10.0.0.§1§
True-Client-IP: 10.0.0.§1§
```
*(راجع جميع الطرق الإضافية مثل إضافة أحرف `%00` أو تغيير حالة الأحرف `/api/v1/Login` في [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|دليل تجاوز Rate Limit]]).*

### 2. القاعدة الذهبية لعدم التعرض للحظر أصلاً (Smart Rate Limiting `-rl`):
أغلب جدران الحماية (WAFs) تضبط عتبة الحظر التلقائي عند **50 إلى 100 طلب في الثانية الواحدة** من نفس الـ IP.  
إذا ضبطت سرعة أدواتك على **15 إلى 30 طلباً في الثانية** فقط، ستفحص الموقع بالكامل دون أن يشعر بك الـ WAF نهائياً:
```bash
# في naabu و httpx و katana و nuclei: استخدم دائماً -rl 25
httpx -l urls.txt -rl 25

# في ffuf: استخدم -rate 25 (25 طلباً في الثانية) أو -p 0.1 (تأخير 0.1 ثانية)
ffuf -u https://target.com/FUZZ -w wordlist.txt -rate 25 -ac
```

---

## 📋 جدول القرار السريع: ماذا تستخدم في كل موقف؟

| المشكلة التي تواجهك الآن | الحل الأسرع والأكثر احترافية |
|---|---|
| **بدأت فحص برنامج جديد وأخشى أن يحظرني الـ WAF** | 1. أضف ترويسة البرنامج الرسمية في Burp.<br>2. اضبط سرعة أدواتك على `-rl 25`. |
| **أريد تغيير الـ IP بنقرة واحدة لأدواتي فقط بدون قطع شبكتي الأساسية** | شغّل **Cloudflare WARP Proxy Mode** (`warp-cli mode proxy` على المنفذ `40000`) واربطه بـ Burp Suite! |
| **أفحص نقطة نهاية حساسة (`/login`, `/otp`, `/api/`) تحظر الـ IP بعد 5 طلبات** | استخدم **AWS API Gateway (`IP Rotate` في Burp أو `FireProx` في الـ CLI)** ليعطيك عنوان IP جديداً مع كل طلب! |
| **أداة الـ CLI أو سكربت الـ Python يُحظر فوراً (`403 Cloudflare`) بينما المتصفح يفتح الموقع عادي!** | المشكلة ليست في الـ IP بل في **بصمة الـ TLS (`JA3/JA4`)**! استخدم `httpx -tlsi` أو مكتبة `curl_cffi` (`impersonate="chrome120"`). |
| **الـ API يرجع `429 Too Many Requests` على عملية تسجيل الدخول أو الـ OTP** | جرب ترويسات تزوير الـ IP (`X-Forwarded-For: 127.0.0.1`) + حيل [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses\|تجاوز Rate Limit]]. |

