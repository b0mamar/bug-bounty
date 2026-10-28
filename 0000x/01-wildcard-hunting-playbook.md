> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x مسارات الصيد]] / [[0000x/01-wildcard-hunting-playbook|🌐 01. مسار النطاق المفتوح Wildcard]]

---

# 🌐 01 — مسار الصيد الكامل لنطاق مفتوح (`*.target.com` Wildcard Playbook)

> **متى تتبع هذا المسار؟**  
> عندما يعطيك البرنامج هدفاً بنجمة مثل `*.target.com` ويسمح لك بفحص جميع النطاقات الفرعية.  
> **كيف تعمل به؟** امشِ بالترتيب من **الخطوة 1 إلى الخطوة 12**؛ في كل خطوة ستعرف ماذا تشغل، ماذا تبحث عنه في المخرجات، وأي ثغرة تفحصها فوراً!

---

## 🗺️ خريطة التدفق الكاملة لمسار الـ Wildcard

```mermaid
flowchart TD
    S1["الخطوة 1: جمع النطاقات الفرعية<br/>(subfinder + alterx + dnsx)"] --> S2["الخطوة 2: فحص النطاقات المعلقة<br/>🔥 ثغرة Subdomain Takeover"]
    S2 --> S3["الخطوة 3: فحص المنافذ والمواقع الحية<br/>(naabu + httpx)"]
    S3 --> S4["الخطوة 4: فحص المحركات وملفات السورس<br/>🔥 خدعة ..;/ و .git و actuator"]
    S4 --> S5["الخطوة 5: الزحف والأرشيف وتحليل JS<br/>(waymore + katana + SourceMaps)"]
    S5 --> S6["الخطوة 6: فرز الروابط حسب المعاملات<br/>🔥 فحص SSRF, LFI, SQLi, XSS, Redirect"]
    S6 --> S7["الخطوة 7: اختيار أهم نطاق تفاعلي<br/>والدخول لفحص المصادقة والـ IDOR والمنطق"]
```

---

## 🟢 المرحلة الأولى: اكتشاف الأصول وثغرات البنية التحتية (الأوامر الأولى)

### الخطوة 1: جمع وتوليد وتصفية جميع النطاقات الفرعية
افتح الطرفية (Terminal) ونفذ الأوامر التالية بالترتيب:
```bash
TARGET="target.com"
mkdir -p wildcard_$TARGET && cd wildcard_$TARGET

# 1. جمع النطاقات السلبية
subfinder -d $TARGET -all -silent -o subs_passive.txt

# 2. توليد التبديلات الذكية وفحص النطاقات الشغالة مع فلترة الـ Wildcard DNS
cat subs_passive.txt | alterx -silent | dnsx -wd $TARGET -silent -o resolved_domains.txt
```
- 📖 **المرجع التفصيلي**: [[01-reconnaissance/nahamsec-best-practice|🚀 منهجية NahamSec للاستطلاع الواسع]]

---

### الخطوة 2 (أول ثغرة تفحصها!): الاستيلاء على النطاقات الفرعية (Subdomain Takeover)
قبل فحص المواقع، افحص هل يوجد في `subs_passive.txt` نطاق فرعي يشير إلى خدمة سحابية محذوفة (S3, GitHub Pages, Heroku, Azure):
```bash
subzy run --targets subs_passive.txt --hide_fails
dnsx -l subs_passive.txt -cname -resp -silent > cnames.txt
```
- 🔍 **إذا وجدت**: نطاقاً يرجع `NoSuchBucket` أو `There isn't a GitHub Pages site here` أو `404 Not Found` مع CNAME خارجي:
  - 🎯 **افحص فوراً ثغرة**: [[02-edge-and-infrastructure/05-subdomain-takeover|05. الاستيلاء على النطاقات الفرعية (Subdomain Takeover)]]

---

### الخطوة 3: فحص المنافذ المفتوحة وتحديد المواقع الحية وتقنياتها
الآن نبحث عن المنافذ غير المعتادة (`8080, 8443, 3000, 8000, 9000`) ونفحص استجابات HTTP:
```bash
naabu -l resolved_domains.txt -top-ports 1000 -exclude-ports 22 -silent -o open_ports.txt
cat open_ports.txt | httpx -title -sc -cl -location -tech-detect -fr -silent -o live_websites.txt
cut -d ' ' -f1 live_websites.txt > live_urls.txt
```
- 🔍 **انظر في ملف `live_websites.txt`**:
  - ابحث عن النطاقات التي تحمل أسماء: `dev`, `staging`, `uat`, `test`, `beta`, `admin`, `internal`, `api`, `jenkins`, `jira`, `gitlab`. هذه هي أضعف الحلقات التي ستصطاد فيها أولاً!

---

## 🟡 المرحلة الثانية: فحص المحركات والملفات المكشوفة على النطاقات الحية

### الخطوة 4: كسر منطق المحرك وفحص المسارات الحساسة (`..;/` و `static../` وملفات التهيئة)
انظر إلى التقنيات المكتشفة بجانب كل موقع في `live_websites.txt` (أو افتح أهم النطاقات في Firefox):

1. **إذا رأيت الموقع يعمل بـ Java (`Tomcat`, `Spring Boot`, `Jetty`, `JBoss`) أو يرجع `403 Forbidden`**:
   - جرب في الرابط خدعة كسر المسار:
     - `https://sub.target.com/..;/`
     - `https://sub.target.com/..;/actuator/env`
     - `https://sub.target.com/..;/manager/html`
     - `https://sub.target.com/public/..;/admin`
     - `https://sub.target.com/static/..;/WEB-INF/web.xml`
   - 🎯 **افحص فوراً**: [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/ وكشف المحرك]]

2. **إذا رأيت الموقع يعمل بـ `Nginx`**:
   - جرب خدعة غياب الشرطة المائلة (Off-by-Slash LFI):
     - `https://sub.target.com/static../.env`
     - `https://sub.target.com/assets../etc/passwd`
   - 🎯 **افحص فوراً**: [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|📂 تخطي المسارات وتضمين الملفات المحلية (LFI)]]

3. **فحص الملفات الحرجة المكشوفة على جميع النطاقات الحية دفعة واحدة**:
   - افحص وجود `/.git/HEAD`, `/.env`, `/swagger.json`, `/v2/api-docs`, `/actuator/env`, `/phpinfo.php`:
   - 🎯 **افحص فوراً**: [[01-reconnaissance/06-parameter-and-content-fuzzing|06. فحص وتخمين الملفات الحساسة عبر FFUF]]

---

## 🟠 المرحلة الثالثة: جمع كل الروابط وملفات الجافاسكريبت وتوجيهها للثغرات

### الخطوة 5: سحب روابط الأرشيف والزحف الحي وتحليل ملفات الـ JS
```bash
# 1. جمع الروابط من الأرشيف والزحف الحي
gau --subs $TARGET | uro > archive_urls.txt
katana -list live_urls.txt -depth 3 -jc -kf -fx -silent -o crawled_urls.txt
cat archive_urls.txt crawled_urls.txt | uro > all_urls.txt

# 2. استخراج ملفات الجافاسكريبت وفحص الـ Source Maps والأسرار
grep -Ei "\.js(\?.*)?$" all_urls.txt | grep -v "\.json" | sort -u > js_files.txt
```
- 🔍 **افحص في `js_files.txt`**:
  - هل يوجد ملف `.js.map` مفتوح؟ فكه فوراً بـ `unwebpack-sourcemap` لقراءة الكود المصدري كاملًا!
  - شغّل `SecretFinder` لاستخراج مفاتيح AWS و API Keys المسربة.
  - 🎯 **المرجع**: [[01-reconnaissance/05-javascript-secrets-and-apis|📜 تحليل ملفات الجافاسكريبت واستخراج الأسرار]]

---

### الخطوة 6: فلترة الروابط المستخرجة في `all_urls.txt` وفحص ثغرات المعاملات فوراً!
الآن لديك آلاف الروابط في `all_urls.txt`، نقسمها حسب نوع المعامل ونفحص كل ثغرة في مكانها الدقيق:

#### 1. إذا وجدت روابط تحتوي على معاملات روابط (`?url=`, `?redirect=`, `?next=`, `?webhook=`, `?callback=`):
```bash
grep -Ei "(\?|\&)(url|uri|link|src|dest|redirect|next|return|callback|webhook|load|fetch|proxy)=" all_urls.txt > url_params.txt
```
- 🎯 **الثغرة الأولى التي تفحصها عليها**: **SSRF وميتاداتا السحابة (`169.254.169.254` و Collaborator)**:
  - [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|☁️ استهداف ميتاداتا السحابة 169.254]]
  - [[07-server-side-vulnerabilities/01-ssrf/ip-encoding-and-dns-rebinding|🛡️ تجاوز فلاتر SSRF و DNS Rebinding]]
  - [[07-server-side-vulnerabilities/01-ssrf/blind-ssrf-collaborator|👁️ كشف واستغلال Blind SSRF]]
- 🎯 **الثغرة الثانية التي تفحصها عليها**: **إعادة التوجيه المفتوح (Open Redirect) وسرقة توكنات OAuth**:
  - [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|↪️ Open Redirect ودمجها مع OAuth]]
- 🎯 **الثغرة الثالثة التي تفحصها عليها**: **حقن ترويسات الاستجابة (CRLF Injection)**:
  - [[02-edge-and-infrastructure/06-crlf-injection|06. حقن CRLF وتسميم الاستجابة]]

---

#### 2. إذا وجدت روابط تحتوي على معاملات ملفات أو قوالب (`?file=`, `?path=`, `?doc=`, `?page=`, `?lang=`, `?template=`):
```bash
grep -Ei "(\?|\&)(file|path|doc|folder|pg|pdf|template|page|lang|view|include)=" all_urls.txt > file_params.txt
```
- 🎯 **الثغرة الأولى التي تفحصها عليها**: **Path Traversal & LFI (`../../../../etc/passwd` و `php://filter`)**:
  - [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|📂 تخطي المسارات وتضمين الملفات المحلية (LFI)]]
- 🎯 **الثغرة الثانية التي تفحصها عليها**: **حقن محركات القوالب (SSTI `{{7*7}}` و `${7*7}`)**:
  - [[07-server-side-vulnerabilities/04-command-injection-and-ssti/template-injection-jinja-twig|🧬 حقن محركات القوالب SSTI للوصول لـ RCE]]

---

#### 3. إذا وجدت روابط تحتوي على معاملات بحث أو فلترة أو ترتيب (`?q=`, `?search=`, `?sort=`, `?order=`, `?category=`, `?id=`):
```bash
grep -Ei "(\?|\&)(q|search|query|keyword|sort|order|order_by|filter|category|id|item)=" all_urls.txt > query_params.txt
```
- 🎯 **الثغرة الأولى التي تفحصها عليها**: **حقن قواعد البيانات (SQL Injection & NoSQL Injection)**:
  - [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|📊 الحقن المباشر والقائم على الأخطاء (Union & Error SQLi)]]
  - [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/blind-and-time-based-sqli|⏱️ الحقن الأعمى والزمني (Blind & Time-Based SQLi)]]
  - [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/nosql-json-operator-injection|🍃 حقن مشغلات NoSQL و MongoDB]]
- 🎯 **الثغرة الثانية التي تفحصها عليها**: **حقن النصوص البرمجية المنعكس والـ DOM (XSS)**:
  - [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|⚡ منهجية Reflected XSS]]
  - [[08-client-side-vulnerabilities/01-xss/dom-xss-sources-and-sinks|🎯 ثغرات DOM XSS (Sources & Sinks)]]
  - [[08-client-side-vulnerabilities/01-xss/waf-bypass-and-payloads|🛡️ تجاوز الجدران النارية WAF وحمولات XSS]]

---

## 🔴 المرحلة الرابعة: التعمق داخل المواقع والتطبيقات التفاعلية (الانتقال للمسارات الأخرى)

بعد أن تنتهي من الفحص الواسع، اختر من `live_websites.txt` **أهم المواقع التي تحتوي على تسجيل دخول أو لوحة تحكم أو API**:

- **إذا اخترت موقع ويب تفاعلياً (مثل `app.target.com` أو `portal.target.com`)**:
  - ➡️ انتقل فوراً لإكمال الفحص من الخطوة 3 في: [[0000x/02-single-domain-hunting-playbook|🏢 02. مسار النطاق الواحد (Single Domain Playbook)]] (ليفحص معك الكاش، التسجيل، الدخول، 2FA، استعادة كلمة المرور، IDOR، BFLA، الأسعار، رفع الملفات، XXE، و PostMessage).
- **إذا اخترت نطاق API (مثل `api.target.com` أو `graphql.target.com`)**:
  - ➡️ انتقل فوراً إلى: [[0000x/04-api-url-hunting-playbook|⚡ 04. مسار واجهات الـ API (API URL Playbook)]].

