> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[0000x/README|🎯 0000x المسارات التنفيذية]] / [[0000x/bugs0x|🐞 فهرس جميع الثغرات (bugs0x)]] / [[01-reconnaissance/ars0n|🔥 أداة Ars0n]] / [[01-reconnaissance/nahamsec-best-practice|⚡ منهجية NahamSec]]

---

# 🚀 الدليل الشامل للاستطلاع الهجين الخفيف (Ars0n + NahamSec Lightweight Recon & ROI Engine)

> **لماذا صُمم هذا الملف خصيصاً لجهازك؟**  
> منصة [[01-reconnaissance/ars0n|Ars0n Framework v2]] فكرتها عبقرية لأنها تجمع أفضل الأدوات وترتب الأهداف حسب **العائد على الاستثمار (ROI Score)**، لكن مشكلتها القاتلة أنها تشغل **أكثر من 50 حاوية Docker + قاعدة بيانات PostgreSQL + خادم Go + متصفحات خفية في نفس اللحظة**، مما يبتلع الرام ويسبب تجمّد جهازك (Kali VM).  
>
> **الحل الذكي هنا:** دمجنا **عقل ومنهجية Ars0n** (توليد قواميس الشركة بـ `CeWL`، فحص الاستحواذ، استخراج الأسرار، وخوارزمية حساب نقاط الـ **ROI Score**) مع **خفة وسرعة منهجية [[01-reconnaissance/nahamsec-best-practice|NahamSec]]** المبنية على أدوات الـ Terminal السريعة (Go Binaries) بدون Docker نهائياً!  
> **النتيجة:** تحصل على **نفس ملفات ونتائج المنصة بنسبة 95%** باستهلاك لا يتجاوز **300MB - 500MB من الرام**، مع إخراج ملف `react_dashboard_data.json` جاهز لتبني عليه تطبيق **React** خفيف خاص بك في المستقبل!

---

## 📊 مقارنة سريعة: لماذا هذه الطريقة الهجينة أفضل لجهازك؟

| المعيار | منصة Ars0n الكاملة (Docker) | منهجيتنا الهجينة الخفيفة (`recon-full-guide`) |
|---|---|---|
| **استهلاك الرام (RAM)** | 🔴 8GB إلى 12GB (تجمّد الـ VM) | 🟢 **300MB إلى 600MB فقط!** (تعمل بسلاسة على 4GB RAM) |
| **مساحة القرص الصلب** | 🔴 25GB+ صور Docker | 🟢 **أقل من 400MB** (ملفات تنفيذية مباشرة) |
| **الأدوات المستخدمة** | 50+ حاوية ثقيلة | **أفضل 14 أداة ذهبية** مشتركة بين **Ars0n** و **NahamSec** |
| **ترتيب الأهداف والروابط (ROI Score)** | مدمج داخل قاعدة بيانات Docker | 🟢 **سكربت Python خفيف (`roi_ranker.py`) مرفق بالأسفل يحسب نفس النقاط!** |
| **الاستعداد لتطبيق React مستقبلي** | معقد ومربوط بـ Docker | 🟢 **يخرج لك ملف `react_dashboard_data.json` جاهز للعرض في React فوراً!** |

---

## 🗺️ خريطة التدفق الهجين (NahamSec Speed + Ars0n Intelligence)

```mermaid
flowchart TD
    Target["🎯 إدخال الهدف (target.com)"] --> P1["1️⃣ المرحلة الأولى: النطاقات الفرعية الهجينة\n(NahamSec: subfinder + alterx + dnsx)\n+(Ars0n: CeWL Custom Wordlist + Subzy Takeover)"]
    
    P1 --> P2["2️⃣ المرحلة الثانية: المنافذ وبصمة التقنيات\n(naabu للمنافذ غير القياسية + httpx بصيغة JSON)"]
    
    P2 --> P3["3️⃣ المرحلة الثالثة: الزحف، الأرشيف، والـ JS\n(waymore/gau + katana + uro + SecretFinder + .map)"]
    
    P3 --> P4["4️⃣ المرحلة الرابعة: تخمين المعاملات والمسارات\n(ffuf -ac + arjun للباراميترات المخفية)"]
    
    P4 --> P5["🧠 المرحلة الخامسة: محرك حساب الأولويات (roi_ranker.py)\nيحسب نقاط الـ ROI لكل نطاق فرعي ولكل رابط URL!"]
    
    P5 --> Out1["📄 TOP_ROI_LEADERBOARD.md\n(جدول مرتب بأهم النطاقات وأخطر الروابط لفحصها فوراً)"]
    P5 --> Out2["⚛️ react_dashboard_data.json\n(ملف JSON مهيأ لبناء واجهة React خفيفة مستقبلاً)"]
```

---

## 🛠️ القسم الأول: تثبيت الأدوات الخفيفة مرة واحدة فقط (Zero Docker)

هذه الأوامر تثبت لك كل الأدوات التي يعتمد عليها **NahamSec** (أدوات ProjectDiscovery المكتوبة بلغة Go السريعة جداً) + الأدوات الخاصة بـ **Ars0n** (`cewl`, `waymore`, `uro`, `arjun`, `subzy`, `ffuf`). نفّذها مرة واحدة في Kali Linux:

```bash
# 1. تحديث النظام وتثبيت المتطلبات الأساسية وأدوات Kali الجاهزة (CeWL + FFUF + jq + Python3)
sudo apt update && sudo apt install -y golang python3 python3-pip pipx jq curl git cewl ffuf libpcap-dev

# 2. إضافة مسارات Go و Pipx إلى ملف الـ Shell (.zshrc أو .bashrc)
export PATH=$PATH:$HOME/go/bin:$HOME/.local/bin:/root/.pdtm/go/bin:$HOME/.pdtm/go/bin
echo 'export PATH=$PATH:$HOME/go/bin:$HOME/.local/bin:$HOME/.pdtm/go/bin' >> ~/.zshrc
echo 'export PATH=$PATH:$HOME/go/bin:$HOME/.local/bin:$HOME/.pdtm/go/bin' >> ~/.bashrc

# 3. تثبيت مدير أدوات ProjectDiscovery (منهجية NahamSec) وتثبيت كل أدواته دفعة واحدة
go install -v github.com/projectdiscovery/pdtm/cmd/pdtm@latest
$HOME/go/bin/pdtm -ia

# 4. تثبيت أدوات Go الإضافية (gau + subjs + subzy لفحص Subdomain Takeover على طريقة Ars0n)
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/lc/subjs@latest
go install -v github.com/PentestPad/subzy@latest

# 5. تثبيت أدوات Python الذكية (uro لفلترة الروابط + waymore للأرشيف + arjun للمعاملات)
pipx install uro
pipx install waymore
pipx install arjun

# 6. تحميل أداة SecretFinder (لاستخراج مفاتيح الـ API والتوكنات من ملفات الـ JS)
sudo git clone https://github.com/m4ll0k/SecretFinder.git /opt/SecretFinder 2>/dev/null || true
sudo pip3 install -r /opt/SecretFinder/requirements.txt --break-system-packages 2>/dev/null || true

# 7. تحميل قوائم الرزولفرز الموثوقة (لمنع النتائج الكاذبة في DNS)
mkdir -p ~/wordlists
curl -s https://raw.githubusercontent.com/trickest/resolvers/main/resolvers-trusted.txt -o ~/wordlists/resolvers.txt
```

> [!TIP]
> **لماذا هذه الأدوات لا تبطئ جهازك؟**  
> لأن كل أداة هنا تشتغل فقط لثوانٍ أو دقائق في الـ Terminal ثم تغلق نفسها تماماً وتحرر الرام (0% استهلاك في الخلفية)، بعكس Docker الذي يبقي 50 حاوية وقاعدة بيانات مفتوحة طوال الوقت!

---

## ⚡ القسم الثاني: استراتيجية الاستطلاع الهجين خطوة بخطوة (Ars0n + NahamSec)

إذا أردت فهم ماذا يحدث في كل مرحلة (أو تشغيل كل خطوة بيدك كما يفعل [[01-reconnaissance/nahamsec-recon|NahamSec]] مع إضافات [[01-reconnaissance/ars0n|Ars0n]])، إليك المراحل الخمس بالتفصيل:

### 1️⃣ المرحلة الأولى: جمع النطاقات الفرعية + خدعة `CeWL` من Ars0n
* **ما يفعله NahamSec**: يجمع النطاقات عبر `subfinder -all` ثم يولد تحويرات ذكية عبر `alterx` ويصفيها بـ `dnsx -wd` لحذف الـ Wildcard الكاذب.
* **ما تضيفه Ars0n**: تزحف على الصفحة الرئيسية للشركة بأداة **`cewl`** لتستخرج الكلمات الخاصة بالشركة نفسها (أسماء مشاريعهم، منتجاتهم، مدنهم) وتدمجها مع النطاقات لتكتشف نطاقات فرعية مستحيل أن تكون في القواميس العامة! ثم تفحص **`subzy`** لاكتشاف ثغرة [[02-edge-and-infrastructure/05-subdomain-takeover|Subdomain Takeover]].

```bash
TARGET="example.com"
mkdir -p recon_$TARGET/{subs,http,urls,js,vulns,reports}
cd recon_$TARGET

# أ) الجمع السلبي الشامل (NahamSec)
subfinder -d $TARGET -all -silent -o subs/passive.txt

# ب) خدعة Ars0n الذهبية: صناعة قاموس كلمات خاص بالشركة من موقعها الرئيسي عبر CeWL
cewl -d 2 -m 4 https://$TARGET -w subs/company_words.txt 2>/dev/null
# دمج كلمات الشركة مع النطاق الرئيسي
awk -v domain="$TARGET" '{print tolower($0)"."domain}' subs/company_words.txt > subs/cewl_subs.txt

# ج) توليد التحويرات الذكية (NahamSec AlterX) + فحص DNS وتصفية الـ Wildcard
cat subs/passive.txt subs/cewl_subs.txt | sort -u | alterx -silent | dnsx -r ~/wordlists/resolvers.txt -wd $TARGET -silent -o subs/live_subs.txt

# د) فحص الاستيلاء على النطاقات الفرعية فوراً (Ars0n Subdomain Takeover Check)
subzy run --targets subs/live_subs.txt --hide_fails --output vulns/potential_takeovers.txt
```

---

### 2️⃣ المرحلة الثانية: فحص المنافذ غير القياسية + استخراج البصمة بصيغة JSON (`httpx`)
* **لماذا نخرج ملف JSON هنا؟**  
  لأن `httpx -json` يعطينا في ملف واحد كل شيء يجمعه **Ars0n**: (الرابط، كود الحالة `status_code`، عنوان الصفحة `title`، حجم الصفحة `content_length`، التقنيات والمحرك `tech`، المنفذ `port`، ورقم الـ IP). هذا الملف هو الذي سيقرؤه **سكربت الـ ROI** وتطبيق الـ **React** الخاص بك!

```bash
# أ) فحص أهم المنافذ غير القياسية التي ينساها المطورون (NahamSec + Ars0n)
naabu -list subs/live_subs.txt -p 80,443,8080,8443,8000,8888,3000,5000,9000,9001 -c 50 -silent -o http/open_ports.txt

# ب) فحص المواقع الحية واستخراج التقنيات بصيغة JSON الكاملة + ملف نصي للروابط الحية
httpx -l http/open_ports.txt -title -sc -cl -tech-detect -location -fr -json -silent -o http/httpx_full.json

# ج) استخراج قائمة الروابط الحية فقط للمرحلة التالية
jq -r '.url' http/httpx_full.json | sort -u > http/live_urls.txt
```

---

### 3️⃣ المرحلة الثالثة: الزحف العميق، الأرشيف، وتفكيك ملفات الـ JavaScript
* هنا نجمع بين `katana` (زاحف ProjectDiscovery السريع) و `gau`، ثم ننظف الروابط المكررة بأداة **`uro`** (التي تحذف الروابط المتشابهة مثل `?id=1`, `?id=2` وتبقي واحداً فقط لكل معامل)، ثم نفحص ملفات الـ JS والـ `.js.map`!

```bash
# أ) جمع روابط الأرشيف والزحف الحي (GAU + Katana)
cat http/live_urls.txt | gau --threads 5 --o urls/gau_urls.txt
katana -list http/live_urls.txt -d 3 -jc -kf all -fx -ef woff,css,png,jpg,svg,ico -silent -o urls/katana_urls.txt

# ب) توحيد وتنظيف جميع الروابط بأداة URO (لا مزيد من ملايين الروابط المكررة!)
cat urls/gau_urls.txt urls/katana_urls.txt | uro | sort -u > urls/all_urls_clean.txt

# ج) عزل الروابط التي تحتوي على معاملات (?id=...) والروابط الخاصة بـ API
grep "=" urls/all_urls_clean.txt > urls/params_urls.txt
grep -iE "(/api/|/v1/|/v2/|/v3/|/graphql|/swagger|/openapi|/internal|/admin)" urls/all_urls_clean.txt > urls/api_and_sensitive_urls.txt

# د) عزل ملفات الـ JavaScript وفحص ملفات الـ Source Map (.js.map) والأسرار
grep -iE "\.js(\?.*)?$" urls/all_urls_clean.txt | grep -vE "jquery|bootstrap|analytics|wp-includes" | sort -u > js/js_files.txt

# فحص هل يوجد ملف .map مكشوف يعطيك الكود المصدري الأصلي للشركة!
awk '{print $0".map"}' js/js_files.txt | httpx -mc 200 -silent -o vulns/exposed_sourcemaps.txt

# استخراج المفاتيح السرية والـ Endpoints من أول 100 ملف JS رئيسي
head -n 100 js/js_files.txt | while read url; do
    python3 /opt/SecretFinder/SecretFinder.py -i "$url" -o cli 2>/dev/null >> vulns/js_secrets.txt
done
```

> [!IMPORTANT]
> **رابط ذهبي مع الدروس السابقة:**  
> عندما يظهر لك في ملف `http/httpx_full.json` أن الموقع يعمل بمحرك **Java / Spring / Tomcat** أو **Nginx**، افتح فوراً [[01-reconnaissance/browser-engine-and-url-tricks|🦊 أسرار المتصفح وخدعة ..;/ وكشف المحرك]] وجرب خدعة `/..;/` على المسارات التي ظهرت في `urls/api_and_sensitive_urls.txt`!

---

## 🧠 القسم الثالث: سكربت حاسبة الأولويات وأفضل الروابط (`roi_ranker.py`)

هذا هو **السر الأكبر في منصة Ars0n** ولكن بدون Docker!  
بدلاً من أن تضيع وسط 5,000 رابط و 300 نطاق فرعي ولا تدري بماذا تبدأ، يقوم هذا السكربت (`roi_ranker.py`) بقراءة ملفات الاستطلاع وحساب **مؤشر العائد على الاستثمار (ROI Score)** لكل نطاق فرعي ولكل رابط URL، ثم يطبع لك:
1. **أفضل النطاقات الفرعية (Top Subdomains)** مرتبة بالنقاط مع السبب والـ Tech Stack.
2. **أفضل الروابط والمعاملات (Top URLs to Hunt)** مرتبة بالنقاط مع **اسم الثغرة exact التي يجب أن تختبرها على كل رابط**!
3. ملف **`react_dashboard_data.json`** جاهز لتقراه بتطبيق **React** في المستقبل.

### 📄 احفظ هذا السكربت باسم `~/roi_ranker.py`:

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
🎯 Ars0n + NahamSec Lightweight ROI Scorer & URL Ranker (roi_ranker.py)
يحسب نقاط الأهمية (ROI Score) للنطاقات الفرعية والروابط ويخرج:
1. TOP_ROI_LEADERBOARD.md (تقرير مرتب لأفضل الأهداف وأفضل الروابط مع الثغرات المقترحة)
2. top_urls_to_hunt.txt (أهم الروابط مرتبة من الأخطر للأقل)
3. react_dashboard_data.json (ملف JSON جاهز لبناء واجهة React خفيفة مستقبلاً)
"""

import json
import os
import re
import sys
from urllib.parse import urlparse, parse_qs

# ==============================================================================
# 1. قواعد حساب النقاط للنطاقات الفرعية (Ars0n Subdomain ROI Weights)
# ==============================================================================
SUBDOMAIN_KEYWORDS = {
    r"(dev|staging|stage|uat|test|qa|sandbox|beta|preprod|nonprod)": (25, "بيئة تطوير/اختبار (حماية أضعف)"),
    r"(admin|administrator|portal|backoffice|internal|intranet|staff|corp|manage|console)": (30, "لوحة تحكم أو بوابة داخلية (BFLA / Auth Bypass)"),
    r"(api|graphql|gql|rest|gateway|ws|webhook|oauth|sso|auth|login|id)": (25, "واجهة API أو بوابة مصادقة (BOLA / JWT / OAuth)"),
    r"(jenkins|gitlab|jira|confluence|grafana|kibana|sonar|vault|argocd|prometheus)": (35, "أداة DevOps أو بنية تحتية حرجة (RCE / CVE / Secrets)"),
    r"(old|legacy|v1|v2|backup|bak|temp|demo|poc)": (20, "إصدار قديم أو منسي (Improper Assets Management)"),
}

STATUS_WEIGHTS = {
    401: (20, "401 Unauthorized (يتطلب مصادقة - هدف ممتاز لـ Auth Bypass / Fuzzing)"),
    403: (25, "403 Forbidden (محجوب - هدف ممتاز لخدعة ..;/ و 403 Bypass و Fuzzing)"),
    500: (25, "500 Server Error (خطأ خادم - احتمال كبير لـ SQLi / SSTI / Deserialization)"),
    502: (15, "502 Bad Gateway (خلل بروكسي - هدف لـ SSRF / Host Header)"),
    302: (10, "302 Redirect (تحويل - افحص Response Manipulation أو Open Redirect)"),
    200: (10, "200 OK (متاح مباشرة)"),
}

NON_STANDARD_PORTS = {8080, 8443, 8000, 8888, 3000, 5000, 9000, 9001, 4443, 7001, 9200}

HIGH_VALUE_TECH = {
    "spring": (25, "Spring Boot (افحص ..;/ و Actuator و SSTI)"),
    "tomcat": (25, "Apache Tomcat (افحص ..;/ و Path Traversal)"),
    "jenkins": (35, "Jenkins (افحص لوحة التحكم و CVE)"),
    "php": (15, "PHP (افحص LFI و File Upload و Type Juggling)"),
    "laravel": (20, "Laravel (افحص Debug Mode و Mass Assignment)"),
    "iis": (20, "Microsoft IIS (افحص Shortname Tilting ~1 و ASPX Upload)"),
    "graphql": (25, "GraphQL (افحص Introspection و Batching)"),
    "swagger": (30, "Swagger UI مكشوف (توثيق API كامل!)"),
    "wordpress": (15, "WordPress (افحص xmlrpc.php و wpscan)"),
    "express": (15, "Node.js Express (افحص Prototype Pollution و NoSQLi)"),
}

# ==============================================================================
# 2. قواعد حساب النقاط للروابط والمعاملات (URL & Parameter Bug Matcher)
# ==============================================================================
URL_PATTERNS = [
    (r"(\?|&)(url|uri|dest|redirect|redirect_uri|next|return|returnTo|goto|out|view|file|path|doc|folder|template|load|fetch|webhook|callback)=",
     45, "🔥 SSRF / LFI / Open Redirect", "[[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|SSRF]] أو [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|LFI]] أو [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|Open Redirect]]"),
    (r"(\?|&)(id|user_id|userid|account_id|account|doc_id|order_id|invoice_id|profile_id|org_id|team_id|uuid|uid)=",
     40, "🔑 IDOR / BOLA", "[[04-authorization-and-access-control/01-idor-and-bola/bola-full-guide|IDOR / BOLA]] + [[06-api-and-modern-web/01-rest-api/secondary-context-and-cspt|CSPT]]"),
    (r"(\?|&)(cmd|exec|command|ping|query|run|code|eval|daemon|proc)=",
     50, "💣 OS Command Injection / RCE", "[[07-server-side-vulnerabilities/04-command-injection-and-ssti/os-command-injection|OS Command Injection]]"),
    (r"(\?|&)(sort|order|orderby|filter|column|field|table|from|where|select|search|q|keyword)=",
     30, "💉 SQLi / NoSQLi / XSS", "[[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|SQLi]] + [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|Reflected XSS]]"),
    (r"/(api|v1|v2|v3|v4|internal|private|graphql|gql|swagger|api-docs|openapi|actuator|env|metrics|debug|console|admin|manage)",
     35, "⚡ API / Admin / Actuator Endpoint", "[[0000x/04-api-url-hunting-playbook|مسار الـ API]] + [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|BFLA]] + خدعة `..;/`"),
    (r"(export|import|upload|download|pdf|invoice|report|csv|xml|xlsx|avatar|attachment)",
     35, "📄 File Upload / XXE / PDF SSRF", "[[07-server-side-vulnerabilities/01-ssrf/pdf-generators-headless-chrome-ssrf|PDF SSRF]] + [[07-server-side-vulnerabilities/05-xxe-injection/xxe-injection|XXE]] + [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|File Upload]]"),
    (r"(checkout|payment|pay|cart|coupon|promo|discount|wallet|transfer|balance|refund|gift)",
     35, "💰 Business Logic / Race Condition", "[[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|Business Logic]] + [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|Race Condition]]"),
    (r"(reset|forgot|otp|2fa|mfa|verify|token|oauth|sso|saml|jwt|register|signup)",
     30, "🔐 Auth / 2FA / OAuth / Password Reset", "[[03-authentication-workflow/README|مسار المصادقة والجلسات]]"),
    (r"\.(json|xml|config|env|bak|old|sql|zip|tar\.gz|yml|yaml|git|map)(\?.*)?$",
     45, "📦 Sensitive File / Source Map Exposure", "تسريب كود مصدري أو ملف إعدادات حساس"),
]


def score_subdomain(entry):
    url = entry.get("url", "")
    host = entry.get("host", "") or urlparse(url).hostname or ""
    status = entry.get("status_code", 0)
    title = entry.get("title", "")
    techs = entry.get("tech", []) or []
    port_str = str(entry.get("port", ""))
    content_length = entry.get("content_length", 0)

    score = 10
    reasons = []

    # 1. فحص الكلمات المفتاحية في اسم النطاق والعنوان
    combined_text = f"{host} {title}".lower()
    for pattern, (pts, reason) in SUBDOMAIN_KEYWORDS.items():
        if re.search(pattern, combined_text):
            score += pts
            reasons.append(reason)

    # 2. فحص كود الحالة HTTP Status
    if status in STATUS_WEIGHTS:
        pts, reason = STATUS_WEIGHTS[status]
        score += pts
        reasons.append(reason)

    # 3. فحص المنافذ غير القياسية
    try:
        port_num = int(port_str)
        if port_num in NON_STANDARD_PORTS:
            score += 25
            reasons.append(f"منفذ غير قياسي ({port_num}) غالباً خلفه خدمة تطوير أو إدارة")
    except ValueError:
        pass

    # 4. فحص التقنيات المكتشفة
    tech_lower = " ".join(techs).lower()
    for t_key, (pts, reason) in HIGH_VALUE_TECH.items():
        if t_key in tech_lower or t_key in combined_text:
            score += pts
            reasons.append(reason)

    # 5. عمق النطاق الفرعي (مثل dev.api.internal.target.com)
    if host.count(".") >= 3:
        score += 10
        reasons.append("نطاق فرعي عميق متعدد المستويات")

    return {
        "url": url,
        "host": host,
        "status_code": status,
        "title": title,
        "port": port_str,
        "tech": techs,
        "content_length": content_length,
        "roi_score": score,
        "reasons": list(dict.fromkeys(reasons)),
    }


def score_url(raw_url):
    raw_url = raw_url.strip()
    if not raw_url:
        return None

    score = 5
    matched_categories = []
    suggested_bugs = []

    parsed = urlparse(raw_url)
    query_params = parse_qs(parsed.query)

    # مكافأة لكل معامل إضافي في الرابط
    if query_params:
        score += min(len(query_params) * 8, 25)

    for pattern, pts, category, bug_link in URL_PATTERNS:
        if re.search(pattern, raw_url, re.IGNORECASE):
            score += pts
            matched_categories.append(category)
            suggested_bugs.append(bug_link)

    # إذا كان الرابط على منفذ غير قياسي
    if parsed.port and parsed.port in NON_STANDARD_PORTS:
        score += 15
        matched_categories.append(f"Port {parsed.port}")

    if score <= 10:
        return None  # تجاهل الروابط العادية الثابتة عديمة الأهمية

    return {
        "url": raw_url,
        "roi_score": score,
        "categories": list(dict.fromkeys(matched_categories)) or ["General Parameterized URL"],
        "suggested_bugs": list(dict.fromkeys(suggested_bugs)) or ["[[0000x/03-single-url-feature-playbook|مسار الرابط المحدد]]"],
    }


def main():
    base_dir = sys.argv[1] if len(sys.argv) > 1 else "."
    httpx_file = os.path.join(base_dir, "http", "httpx_full.json")
    urls_file = os.path.join(base_dir, "urls", "all_urls_clean.txt")
    reports_dir = os.path.join(base_dir, "reports")
    os.makedirs(reports_dir, exist_ok=True)

    # 1. قراءة وتقييم النطاقات الفرعية من httpx_full.json
    scored_subdomains = []
    seen_urls = set()
    if os.path.exists(httpx_file):
        with open(httpx_file, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                line = line.strip()
                if not line:
                    continue
                try:
                    data = json.loads(line)
                    u = data.get("url", "")
                    if u and u not in seen_urls:
                        seen_urls.add(u)
                        scored_subdomains.append(score_subdomain(data))
                except Exception:
                    continue

    scored_subdomains.sort(key=lambda x: x["roi_score"], reverse=True)

    # 2. قراءة وتقييم الروابط من all_urls_clean.txt
    scored_urls = []
    if os.path.exists(urls_file):
        with open(urls_file, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                item = score_url(line)
                if item:
                    scored_urls.append(item)

    scored_urls.sort(key=lambda x: x["roi_score"], reverse=True)
    top_urls = scored_urls[:150]

    # 3. حفظ أفضل الروابط في ملف نصي جاهز للفحص في Burp أو FFUF
    top_urls_txt = os.path.join(reports_dir, "top_urls_to_hunt.txt")
    with open(top_urls_txt, "w", encoding="utf-8") as f:
        for u in top_urls:
            f.write(f"{u['url']}\n")

    # 4. حفظ ملف JSON المهيأ لتطبيق React المستقبلي (react_dashboard_data.json)
    dashboard_json = os.path.join(reports_dir, "react_dashboard_data.json")
    dashboard_payload = {
        "summary": {
            "total_live_subdomains": len(scored_subdomains),
            "total_high_roi_urls": len(scored_urls),
            "top_subdomain_score": scored_subdomains[0]["roi_score"] if scored_subdomains else 0,
            "top_url_score": top_urls[0]["roi_score"] if top_urls else 0,
        },
        "subdomains_leaderboard": scored_subdomains[:100],
        "urls_leaderboard": top_urls,
    }
    with open(dashboard_json, "w", encoding="utf-8") as f:
        json.dump(dashboard_payload, f, ensure_ascii=False, indent=2)

    # 5. توليد التقرير المرئي (TOP_ROI_LEADERBOARD.md) لفتحه في Obsidian أو Terminal
    md_report = os.path.join(reports_dir, "TOP_ROI_LEADERBOARD.md")
    with open(md_report, "w", encoding="utf-8") as f:
        f.write("# 🏆 لوحة ترتيب الأهداف والروابط حسب العائد (Ars0n + NahamSec ROI Leaderboard)\n\n")
        f.write(f"- **إجمالي النطاقات الحية المفحوصة**: `{len(scored_subdomains)}`\n")
        f.write(f"- **إجمالي الروابط عالية الأهمية (High-ROI URLs)**: `{len(scored_urls)}`\n\n")
        f.write("---\n\n")

        f.write("## 🥇 أولاً: أفضل 25 نطاقاً فرعياً يجب أن تبدأ بها فوراً (Top ROI Subdomains)\n\n")
        f.write("| الترتيب | نقاط ROI | النطاق / الرابط | كود الحالة | العنوان (Title) | التقنيات (Tech) | لماذا هذا الهدف ثمين؟ |\n")
        f.write("|---|---|---|---|---|---|---|\n")
        for idx, sub in enumerate(scored_subdomains[:25], 1):
            tech_str = ", ".join(sub["tech"][:4]) if sub["tech"] else "-"
            reasons_str = " + ".join(sub["reasons"][:3]) if sub["reasons"] else "نطاق حي"
            title_clean = (sub["title"] or "-").replace("|", "/").strip()
            f.write(f"| **{idx}** | 🔥 **{sub['roi_score']}** | `{sub['url']}` | `{sub['status_code']}` | {title_clean} | `{tech_str}` | {reasons_str} |\n")

        f.write("\n---\n\n")
        f.write("## 🎯 ثانياً: أخطر 50 رابطاً ومعاملاً جاهزة للصيد (Top 50 Vulnerable-Looking URLs)\n\n")
        f.write("| الترتيب | نقاط ROI | التصنيف | الرابط المكتشف (URL) | الثغرة المقترحة للفحص فوراً |\n")
        f.write("|---|---|---|---|---|\n")
        for idx, u in enumerate(top_urls[:50], 1):
            cats = ", ".join(u["categories"])
            bugs = " ، ".join(u["suggested_bugs"])
            url_clean = u["url"].replace("|", "%7C")
            f.write(f"| **{idx}** | ⚡ **{u['roi_score']}** | {cats} | `{url_clean}` | {bugs} |\n")

    print(f"\n[✅] تم حساب نقاط الـ ROI بنجاح!")
    print(f" 📄 التقرير الكامل (Markdown): {md_report}")
    print(f" 🎯 قائمة أفضل الروابط النصية: {top_urls_txt}")
    print(f" ⚛️ ملف تطبيق الـ React (JSON): {dashboard_json}\n")


if __name__ == "__main__":
    main()
```

---

## 🚀 القسم الرابع: السكربت الشامل بضغطة زر واحدة (`hybrid_recon.sh`)

الآن بعد أن جهزت `~/roi_ranker.py`، احفظ هذا السكربت الرئيسي باسم `~/hybrid_recon.sh`.  
عندما تشغله على أي هدف (`./hybrid_recon.sh target.com`)، سيقوم بتنفيذ **خطة NahamSec + Ars0n بالتتابع** (أداة تلو الأخرى حتى لا يستهلك الرام أبداً)، وفي النهاية يشغل `roi_ranker.py` تلقائياً ليخرج لك الجداول المرتبة!

```bash
#!/bin/bash
# ==============================================================================
# 🚀 Ars0n + NahamSec Lightweight Hybrid Recon Script (Zero Docker Overhead)
# الاستخدام: ./hybrid_recon.sh example.com
# ==============================================================================

TARGET=$1
if [ -z "$TARGET" ]; then
    echo "❌ الاستخدام: ./hybrid_recon.sh <domain.com>"
    exit 1
fi

WORKDIR="recon_${TARGET}_$(date +%F)"
mkdir -p "$WORKDIR"/{subs,http,urls,js,vulns,reports}
echo "🎯 بدء الاستطلاع الهجين الخفيف على الهدف: $TARGET"
echo "📂 سيتم حفظ جميع المخرجات في: $WORKDIR"

# ------------------------------------------------------------------------------
# 1. جمع النطاقات الفرعية (NahamSec Subfinder + Ars0n CeWL + AlterX + DNSX)
# ------------------------------------------------------------------------------
echo "[1/5] 🔍 جمع النطاقات الفرعية وتوليد قاموس الشركة عبر CeWL..."
subfinder -d "$TARGET" -all -silent -o "$WORKDIR/subs/passive.txt"

# توليد كلمات مخصصة من موقع الهدف الرئيسي على طريقة Ars0n
cewl -d 2 -m 4 "https://$TARGET" -w "$WORKDIR/subs/company_words.txt" 2>/dev/null
if [ -s "$WORKDIR/subs/company_words.txt" ]; then
    awk -v domain="$TARGET" '{print tolower($0)"."domain}' "$WORKDIR/subs/company_words.txt" > "$WORKDIR/subs/cewl_subs.txt"
else
    touch "$WORKDIR/subs/cewl_subs.txt"
fi

# دمج النطاقات + توليد التحويرات بـ AlterX + فحصها وتصفية الـ Wildcard بـ DNSX
cat "$WORKDIR/subs/passive.txt" "$WORKDIR/subs/cewl_subs.txt" | sort -u | \
    alterx -silent | \
    dnsx -r ~/wordlists/resolvers.txt -wd "$TARGET" -silent -o "$WORKDIR/subs/live_subs.txt"

# تأكيد وجود النطاق الرئيسي نفسه حتى لو كان الهدف موقعاً واحداً (Single Domain)
echo "$TARGET" >> "$WORKDIR/subs/live_subs.txt"
sort -u "$WORKDIR/subs/live_subs.txt" -o "$WORKDIR/subs/live_subs.txt"
echo " ✅ تم اكتشاف $(wc -l < "$WORKDIR/subs/live_subs.txt") نطاق حي."

# فحص Subdomain Takeover (Ars0n Check)
echo " 🛡️ فحص احتمالية الاستيلاء على النطاقات (Subdomain Takeover)..."
subzy run --targets "$WORKDIR/subs/live_subs.txt" --hide_fails --output "$WORKDIR/vulns/potential_takeovers.txt" >/dev/null 2>&1

# ------------------------------------------------------------------------------
# 2. فحص المنافذ وبصمة الخوادم بصيغة JSON (Naabu + HTTPX JSON)
# ------------------------------------------------------------------------------
echo "[2/5] 🌐 فحص المنافذ المهمة واستخراج التقنيات (HTTPX JSON)..."
naabu -list "$WORKDIR/subs/live_subs.txt" -p 80,443,8080,8443,8000,8888,3000,5000,9000 -c 50 -silent -o "$WORKDIR/http/open_ports.txt"

# إذا لم يجد naabu شيئاً (بسبب حظر SYN)، نمرر النطاقات مباشرة لـ httpx
if [ ! -s "$WORKDIR/http/open_ports.txt" ]; then
    cp "$WORKDIR/subs/live_subs.txt" "$WORKDIR/http/open_ports.txt"
fi

httpx -l "$WORKDIR/http/open_ports.txt" -title -sc -cl -tech-detect -location -fr -json -silent -o "$WORKDIR/http/httpx_full.json"
jq -r '.url' "$WORKDIR/http/httpx_full.json" | sort -u > "$WORKDIR/http/live_urls.txt"
echo " ✅ تم فحص $(wc -l < "$WORKDIR/http/live_urls.txt") خدمة ويب حية."

# ------------------------------------------------------------------------------
# 3. الزحف وجمع روابط الأرشيف وتنظيفها (GAU + Katana + URO)
# ------------------------------------------------------------------------------
echo "[3/5] 🕷️ جمع الروابط من الأرشيف والزحف الحي (GAU + Katana + URO)..."
cat "$WORKDIR/http/live_urls.txt" | gau --threads 5 --o "$WORKDIR/urls/gau_urls.txt" 2>/dev/null
katana -list "$WORKDIR/http/live_urls.txt" -d 3 -jc -kf all -fx -ef woff,css,png,jpg,jpeg,gif,svg,ico,ttf -silent -o "$WORKDIR/urls/katana_urls.txt"

cat "$WORKDIR/urls/gau_urls.txt" "$WORKDIR/urls/katana_urls.txt" | uro | sort -u > "$WORKDIR/urls/all_urls_clean.txt"
grep "=" "$WORKDIR/urls/all_urls_clean.txt" > "$WORKDIR/urls/params_urls.txt"
grep -iE "(/api/|/v1/|/v2/|/v3/|/graphql|/swagger|/openapi|/internal|/admin|/actuator)" "$WORKDIR/urls/all_urls_clean.txt" > "$WORKDIR/urls/api_and_sensitive_urls.txt"
echo " ✅ تم استخراج وتصفية $(wc -l < "$WORKDIR/urls/all_urls_clean.txt") رابط فريد."

# ------------------------------------------------------------------------------
# 4. تحليل ملفات الـ JavaScript وملفات الـ Source Maps (.js.map)
# ------------------------------------------------------------------------------
echo "[4/5] 📜 فحص ملفات الـ JavaScript والبحث عن الأسرار وملفات الـ (.map)..."
grep -iE "\.js(\?.*)?$" "$WORKDIR/urls/all_urls_clean.txt" | grep -vE "jquery|bootstrap|analytics|wp-includes|fontawesome" | sort -u > "$WORKDIR/js/js_files.txt"

# فحص ملفات الـ Source Map المكشوفة
awk '{print $0".map"}' "$WORKDIR/js/js_files.txt" | httpx -mc 200 -silent -o "$WORKDIR/vulns/exposed_sourcemaps.txt"

# فحص الأسرار في أهم 50 ملف JS
head -n 50 "$WORKDIR/js/js_files.txt" | while read jsurl; do
    python3 /opt/SecretFinder/SecretFinder.py -i "$jsurl" -o cli 2>/dev/null >> "$WORKDIR/vulns/js_secrets.txt"
done

# ------------------------------------------------------------------------------
# 5. تشغيل حاسبة الـ ROI وترتيب أفضل النطاقات وأفضل الروابط!
# ------------------------------------------------------------------------------
echo "[5/5] 🧠 تشغيل محرك الـ ROI لحساب وترتيب أثمن النطاقات والروابط..."
python3 ~/roi_ranker.py "$WORKDIR"

echo "======================================================================"
echo "🎉 اكتمل الاستطلاع الهجين بنجاح! افتح الملفات التالية الآن:"
echo " 🏆 1. لوحة الترتيب (الأولويات): $WORKDIR/reports/TOP_ROI_LEADERBOARD.md"
echo " 🎯 2. أخطر الروابط جاهزة للفحص: $WORKDIR/reports/top_urls_to_hunt.txt"
echo " ⚛️ 3. بيانات تطبيق الـ React:   $WORKDIR/reports/react_dashboard_data.json"
echo " 🔑 4. أسرار الـ JS والـ Takeover: $WORKDIR/vulns/"
echo "======================================================================"
```

### طريقة التشغيل في سطرين فقط:
```bash
chmod +x ~/hybrid_recon.sh ~/roi_ranker.py
~/hybrid_recon.sh target.com
```

---

## 📂 القسم الخامس: ماذا ستجد في مجلد المخرجات بعد انتهاء السكربت؟ وكيف تصطاد بها؟

بعد انتهاء السكربت، لن تحتاج للبحث العشوائي أبداً؛ افتح مجلد `reports/` ومجلد `vulns/` واتبع هذا الجدول المباشر المربوط بـ [[0000x/bugs0x|فهرس جميع الثغرات (bugs0x)]]:

| الملف الناتج | ماذا يحتوي؟ | ماذا تفعل به فوراً؟ |
|---|---|---|
| **`reports/TOP_ROI_LEADERBOARD.md`** | **أهم ملف على الإطلاق!** جدول مرتب بأعلى 25 نطاقاً فرعياً + أخطر 50 رابطاً مع نقاط الـ ROI والثغرة المقترحة أمام كل رابط. | افتحه في Obsidian، وابدأ بأول 5 نطاقات فرعية وأول 20 رابطاً بالترتيب! |
| **`reports/top_urls_to_hunt.txt`** | قائمة نصية نظيفة ومرتبة بأعلى الروابط خطورة (تحتوي على `url=`, `id=`, `cmd=`, `/api/`, إلخ). | أرسلها إلى **Burp Suite** أو افحصها يدوياً باتباع [[0000x/03-single-url-feature-playbook\|مسار الرابط المحدد]]. |
| **`vulns/potential_takeovers.txt`** | النطاقات الفرعية القابلة للاستيلاء عليها. | إذا وجدت فيها نتيجة، طبّق خطوات [[02-edge-and-infrastructure/05-subdomain-takeover\|Subdomain Takeover]] فوراً! |
| **`vulns/exposed_sourcemaps.txt`** | ملفات `.js.map` التي أرجعت `200 OK`. | فكها بأداة `unwebpack-sourcemap` كما شرحنا في [[01-reconnaissance/single-target-web-recon\|استطلاع الهدف الفردي]] لتحصل على الكود المصدري الكامل للموقع! |
| **`vulns/js_secrets.txt`** | مفاتيح API وتوكنات مسربة داخل ملفات الجافاسكريبت. | افحص صلاحيات المفاتيح كما في [[01-reconnaissance/05-javascript-secrets-and-apis\|أسرار ملفات الجافاسكريبت]]. |
| **`urls/api_and_sensitive_urls.txt`** | جميع مسارات `/api/v1/`, `/graphql`, `/swagger`, `/admin`. | افتح [[0000x/04-api-url-hunting-playbook\|مسار واجهات الـ API]] + جرب عليها `arjun -i urls/api_and_sensitive_urls.txt` لاكتشاف المعاملات المخفية! |

---

## ⚛️ القسم السادس: كيف تبني تطبيق React خفيف في المستقبل يعرض هذه النتائج؟

بما أن السكربت يولّد لك تلقائياً ملف **`reports/react_dashboard_data.json`** بهذا الشكل النظيف والمنظم:

```json
{
  "summary": {
    "total_live_subdomains": 48,
    "total_high_roi_urls": 120,
    "top_subdomain_score": 85,
    "top_url_score": 90
  },
  "subdomains_leaderboard": [
    {
      "url": "https://staging-api.target.com:8443",
      "host": "staging-api.target.com",
      "status_code": 403,
      "title": "Spring Boot Application",
      "port": "8443",
      "tech": ["Spring", "Java", "Tomcat"],
      "roi_score": 85,
      "reasons": [
        "بيئة تطوير/اختبار (حماية أضعف)",
        "واجهة API أو بوابة مصادقة (BOLA / JWT / OAuth)",
        "403 Forbidden (محجوب - هدف ممتاز لخدعة ..;/ و 403 Bypass و Fuzzing)",
        "منفذ غير قياسي (8443) غالباً خلفه خدمة تطوير أو إدارة",
        "Spring Boot (افحص ..;/ و Actuator و SSTI)"
      ]
    }
  ],
  "urls_leaderboard": [
    {
      "url": "https://staging-api.target.com/api/v1/export?url=https://internal/invoice&id=104",
      "roi_score": 90,
      "categories": ["🔥 SSRF / LFI / Open Redirect", "🔑 IDOR / BOLA", "⚡ API / Admin / Actuator Endpoint"],
      "suggested_bugs": ["SSRF", "IDOR / BOLA", "مسار الـ API"]
    }
  ]
}
```

### 💡 فكرة تطبيق الـ React الخفيف مستقبلاً (بدون خادم ولا Docker!):
عندما تقرر بناء واجهة React خاصة بك مستقبلاً:
1. ستحتاج فقط إلى تطبيق **React (Vite)** بسيط من صفحة واحدة يحتوي على زر `<input type="file" accept=".json" />` لرفع ملف `react_dashboard_data.json`.
2. بمجرد اختيار الملف في المتصفح (`FileReader API`)، يعرض لك التطبيق:
   * **تبويب 1 (Subdomains ROI Cards)**: بطاقات ملونة مرتبة حسب `roi_score` مع فلاتر سريعة حسب الكود (`200`, `403`, `401`) أو التقنية (`Spring`, `PHP`, `GraphQL`).
   * **تبويب 2 (Top URLs Hunter)**: جدول تفاعلي لأخطر الروابط مع مربع اختيار (`Checkbox`) بجانب كل رابط (`[✓] Tested`) يحفظ تقدمك في `localStorage` داخل المتصفح دون الحاجة لأي قاعدة بيانات أو Docker يثقل جهازك!

---

## 🔗 روابط سريعة للانتقال الفوري بعد انتهاء السكربت:
- 🐞 **تريد تذكر جميع الثغرات الـ 79؟** ⬅️ [[0000x/bugs0x|bugs0x — الفهرس الشامل لجميع الثغرات]]
- 🌐 **الهدف نطاق مفتوح `*.target.com`؟** ⬅️ [[0000x/01-wildcard-hunting-playbook|01. مسار النطاق المفتوح (Wildcard Playbook)]]
- 🏢 **الهدف موقع واحد `target.com`؟** ⬅️ [[0000x/02-single-domain-hunting-playbook|02. مسار النطاق الواحد (Single Domain Playbook)]]
- 🔗 **اخترت رابطاً من جدول الـ ROI وتريد فحصه بالكامل؟** ⬅️ [[0000x/03-single-url-feature-playbook|03. مسار الرابط المحدد (Single URL Playbook)]]
- ⚡ **اخترت رابط API من جدول الـ ROI؟** ⬅️ [[0000x/04-api-url-hunting-playbook|04. مسار واجهات الـ API (API URL Playbook)]]

