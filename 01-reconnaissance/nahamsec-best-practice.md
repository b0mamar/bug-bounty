> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🚀 منهجية الاستطلاع المتكاملة وفق أفضل الممارسات (NahamSec Best Practice Recon)

> **الهدف**: المرجع الثابت والشامل لكل عمليات الاستطلاع (Recon) في مسيرتك في الـ Bug Bounty.  
> تجمع هذه المنهجية بين سرعة أدوات **ProjectDiscovery** من ورشة **NahamSec**، وأقوى التحسينات لتجنب الأخطاء القاتلة (مثل الـ Wildcard DNS وحظر الـ Resolvers وفقدان البيانات عبر الـ Pipes).

---

## 🧭 فهرس المحتويات
1. [المرحلة 0: التجهيز السريع للسيرفر والأدوات (VPS Setup)](#المرحلة-0-التجهيز-السريع-للسيرفر-والأدوات)
2. [المرحلة 1: اكتشاف الأصول والنطاقات الحية (Asset Discovery)](#المرحلة-1-اكتشاف-الأصول-والنطاقات-الحية)
3. [المرحلة 2: فحص المنافذ وخدمات الويب (Port Scanning & HTTPX)](#المرحلة-2-فحص-المنافذ-وخدمات-الويب)
4. [المرحلة 3: اكتشاف المحتوى والزحف الذكي (Content Discovery & Crawling)](#المرحلة-3-اكتشاف-المحتوى-والزحف-الذكي)
5. [المرحلة 4: التنقيب في الجافاسكريبت والباراميترات المخفية (Secrets & Parameters)](#المرحلة-4-التنقيب-في-الجافاسكريبت-والباراميترات-المخفية)
6. [السكربت الشامل التلقائي (The Ultimate Production Bash Script)](#السكربت-الشامل-التلقائي-ultimate_reconsh)
7. [📦 ماذا تُنتج هذه المنهجية؟ (Output Artifacts)](#-ماذا-تنتج-هذه-المنهجية-ملفات-المخرجات)
8. [🎯 ماذا تفعل فوراً بعد انتهاء الاستطلاع؟ (What Next?)](#-ماذا-تفعل-فورا-بعد-انتهاء-الاستطلاع-خارطة-الانتقال-للصيد)

---

## المرحلة 0: التجهيز السريع للسيرفر والأدوات

> يُفضل تنفيذ هذا الإعداد على سيرفر **VPS خارجي (Ubuntu)** بذاكرة 2GB فما فوق.

### 1. تثبيت الحزم الأساسية ولغة Go:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install zsh git build-essential nmap curl jq python3-pip -y

# تثبيت Go وضبط المسارات
sudo apt install golang-go -y
echo 'export GOPATH=$HOME/go' >> ~/.bashrc && echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc
```

### 2. تثبيت أدوات ProjectDiscovery كاملة بـ `pdctl`:
```bash
go install -v github.com/projectdiscovery/pdctl/cmd/pdctl@latest
pdctl install -all
```
*(يثبت: subfinder, httpx, naabu, katana, dnsx, alterx, tlsx, asnmap, nuclei).*

### 3. تثبيت الأدوات المساندة (MassDNS + Uro + Arjun + SecretFinder):
```bash
# تثبيت massdns السريع
git clone https://github.com/blechschmidt/massdns.git
cd massdns && make && sudo cp bin/massdns /usr/local/bin/ && cd .. && rm -rf massdns

# تثبيت أداة تنظيف الروابط Uro وأداة تخمين الباراميترات Arjun
pip3 install uro arjun

# تثبيت مستخرج أسرار الـ JS
git clone https://github.com/m4ll0k/SecretFinder.git
cd SecretFinder && pip3 install -r requirements.txt && cd ..
```

---

## المرحلة 1: اكتشاف الأصول والنطاقات الحية

```mermaid
flowchart LR
    A["النطاق الجذر (target.com)"] --> B["subfinder (سلبي مع APIs)"]
    B --> C["alterx (توليد الاحتمالات)"]
    C --> D["dnsx -wd (فلترة الحية وتجاوز Wildcard)"]
    D --> E["final_subdomains.txt"]
```

### الخطوة 1.1: جمع النطاقات بـ `subfinder` (مع تفعيل الـ APIs)
تأكد من وضع مفاتيح API المجانية (Chaos, Censys, Shodan, VirusTotal) في `~/.config/subfinder/provider-config.yaml`:
```bash
subfinder -d target.com -all -silent -o subfinder.txt
```

### الخطوة 1.2: توسيع القائمة بتبديلات `alterx`:
توليد احتمالات مثل (`api-staging`, `dev-admin`, `internal-vpn`):
```bash
cat subfinder.txt | alterx -silent -o permutations.txt
```

### الخطوة 1.3: الفحص والحل مع حماية Wildcard DNS الحتمية:
> [!IMPORTANT]
> **قاعدة ذهبية**: تشغيل `dnsx` بدون خيار `-wd target.com` (Wildcard Detection) سينتج آلاف النطاقات الوهمية إذا كان الهدف مفعل فيه Wildcard DNS!
```bash
cat subfinder.txt permutations.txt | sort -u | dnsx -wd target.com -silent -o resolved.txt
```

---

## المرحلة 2: فحص المنافذ وخدمات الويب

### الخطوة 2.1: فحص المنافذ السريع بـ `naabu`:
```bash
# فحص أهم 100 منفذ شائع مع استبعاد SSH
naabu -l resolved.txt -top-ports 100 -exclude-ports 22 -silent -o open_ports.txt
```

### الخطوة 2.2: استخراج معلومات وعناوين الويب بـ `httpx`:
```bash
# فحص العناوين، التقنيات، أكواد الحالة، وحجم الاستجابة
httpx -l open_ports.txt \
  -title -tech-detect -status-code -content-length -follow-redirects \
  -silent -o httpx_info.txt
```

---

## المرحلة 3: اكتشاف المحتوى والزحف الذكي

```mermaid
flowchart LR
    A["httpx_info.txt"] --> B["katana (زحف عادي + JS)"]
    A --> C["katana مع Cookies (زحف بمصادقة)"]
    A --> D["urlfinder / GAU (أرشيف سلبي)"]
    B & C & D --> E["uro (تنظيف الروابط وحذف التكرار)"]
```

### الخطوة 3.1: الزحف الشامل بـ `katana`:
- **زحف مع تحليل الجافاسكريبت العميق:**
```bash
cat open_ports.txt | httpx -silent | katana -js -depth 3 -silent -o katana_urls.txt
```
- **الزحف بالمصادقة (Authenticated Crawling باشتراك/كوكي جلسة):**
  *(يكشف لك مسارات لوحة التحكم والـ API التي لا يراها الزوار)*:
```bash
katana -u https://target.com -H "Cookie: session=ACTUAL_COOKIE" -depth 3 -silent -o katana_auth.txt
```

### الخطوة 3.2: جمع روابط الأرشيف والبحث السلبي:
```bash
urlfinder -l resolved.txt -o archive_urls.txt
```

### الخطوة 3.3: دمج الروابط وتنظيفها بـ `uro`:
```bash
cat katana_urls.txt katana_auth.txt archive_urls.txt | uro > all_urls_clean.txt
```

---

## المرحلة 4: التنقيب في الجافاسكريبت والباراميترات المخفية

### الخطوة 4.1: استخراج مفاتيح الـ API والأسرار من ملفات الـ JS:
```bash
# استخراج روابط ملفات الـ JS فقط
cat all_urls_clean.txt | grep -E "\.js(\?.*)?$" | sort -u > js_files.txt

# فحص كل ملف لاكتشاف مفاتيح AWS، Stripe، و JWT
cat js_files.txt | while read js_url; do
  python3 SecretFinder/SecretFinder.py -i "$js_url" -o cli >> secrets_found.txt
done
```

### الخطوة 4.2: فرز نقاط الـ API والـ IDOR الجاهزة للاختبار:
```bash
# روابط الـ API
cat all_urls_clean.txt | grep -Ei "(\/api\/|\/v[0-9]\/|\/graphql|\/rest\/)" | sort -u > api_endpoints.txt

# روابط تحتوي على معرّفات (أهداف BOLA / IDOR المؤكدة)
cat all_urls_clean.txt | grep -Ei "(\/[0-9]{1,8}(\/|\?|$)|(\?|&)(id|user|user_id|order|account|file)=)" | sort -u > idor_targets.txt
```

---

## السكربت الشامل التلقائي (`ultimate_recon.sh`)

> احفظ هذا السكربت وشغله بـ `./ultimate_recon.sh target.com`. سيقوم بتنفيذ كامل المراحل وحفظ كل ملف بمكانه بدقة.

```bash
#!/bin/bash
TARGET=$1
if [ -z "$TARGET" ]; then
    echo "Usage: ./ultimate_recon.sh target.com"
    exit 1
fi

OUT="recon_$TARGET"
mkdir -p "$OUT"
echo "[+] =========================================="
echo "[+] Starting Ultimate Recon on: $TARGET"
echo "[+] Time: $(date)"
echo "[+] Output Directory: $OUT/"
echo "[+] =========================================="

echo "[*] [1/6] Passive Subdomain Discovery..."
subfinder -d "$TARGET" -all -silent > "$OUT/subfinder.txt"

echo "[*] [2/6] Generating Permutations (alterx)..."
alterx -l "$OUT/subfinder.txt" -silent > "$OUT/permutations.txt"

echo "[*] [3/6] Resolving with Wildcard Protection (dnsx -wd)..."
cat "$OUT/subfinder.txt" "$OUT/permutations.txt" | sort -u | dnsx -wd "$TARGET" -silent > "$OUT/resolved.txt"
echo "    -> Total Live Hosts: $(wc -l < "$OUT/resolved.txt")"

echo "[*] [4/6] Port Scanning Top 100 Web Ports (naabu)..."
naabu -l "$OUT/resolved.txt" -top-ports 100 -exclude-ports 22 -silent > "$OUT/open_ports.txt"

echo "[*] [5/6] Probing Web Services (httpx)..."
httpx -l "$OUT/open_ports.txt" -title -tech-detect -sc -cl -location -fr -silent > "$OUT/httpx_info.txt"

echo "[*] [6/6] Deep Crawling & URL Extraction (katana)..."
httpx -l "$OUT/open_ports.txt" -silent | katana -js -depth 3 -silent > "$OUT/raw_crawled.txt"

echo "[*] Cleaning and Categorizing Endpoints with uro..."
cat "$OUT/raw_crawled.txt" | uro > "$OUT/all_urls_clean.txt"

# استخراج ملفات الاستهداف الفوري
cat "$OUT/all_urls_clean.txt" | grep -Ei "(\/api\/|\/v[0-9]\/|\/graphql)" | sort -u > "$OUT/api_endpoints.txt"
cat "$OUT/all_urls_clean.txt" | grep -Ei "(\/[0-9]{1,8}(\/|\?|$)|(\?|&)(id|user|order|account)=)" | sort -u > "$OUT/idor_targets.txt"
cat "$OUT/all_urls_clean.txt" | grep -E "\.js(\?.*)?$" | sort -u > "$OUT/js_files.txt"

echo "[✓] =========================================="
echo "[✓] RECON COMPLETED SUCCESSFULLY!"
echo "[✓] Key Targets Generated:"
echo "    - Live Hosts:    $OUT/resolved.txt"
echo "    - HTTP Info:     $OUT/httpx_info.txt"
echo "    - API Endpoints: $OUT/api_endpoints.txt"
echo "    - IDOR Targets:  $OUT/idor_targets.txt"
echo "    - JS Files:      $OUT/js_files.txt"
echo "[✓] =========================================="
```

---

## 📦 ماذا تُنتج هذه المنهجية؟ (ملفات المخرجات)

بنهاية تشغيل هذا الاستطلاع، سيكون لديك مجلد منظم يحتوي على هذه الملفات الدقيقة:

| اسم الملف | المحتوى | فائدته في الصيد |
|---|---|---|
| `resolved.txt` | قائمة النطاقات الفرعية الحية فقط | معرفة كامل نطاق وحجم الهدف بدون أهداف وهمية |
| `httpx_info.txt` | عناوين الصفحات، أكواد الحالة، والتقنيات | صيد لوحات الإدارة والخدمات القديمة فوراً |
| `all_urls_clean.txt` | جميع روابط ومسارات التطبيق بعد تنظيف التكرار | فحص ثغرات XSS وحقن SQL |
| `api_endpoints.txt` | مسارات الـ REST و GraphQL فقط | فحص ثغرات Mass Assignment و BFLA |
| `idor_targets.txt` | مسارات تحتوي على أرقام ومعرفات مستخدمين | صيد ثغرات BOLA / IDOR المباشرة |
| `js_files.txt` | روابط جميع ملفات الجافاسكريبت | استخراج مفاتيح الـ API والـ Endpoints المخفية |
| `secrets_found.txt` | التوكنات ومفاتيح السحابة المستخرجة | تسريب مفاتيح AWS / Stripe / JWT |

---

## 🎯 ماذا تفعل فوراً بعد انتهاء الاستطلاع؟ (خارطة الانتقال للصيد)

> **لا تقف تائهاً أمام الملفات! إليك بالضبط إلى أي قسم في المستودع تذهب بناءً على مخرجاتك:**

```mermaid
flowchart TD
    A["انتهى الاستطلاع ولديك ملفات النتائج"] --> B{"أي ملف تفتحه أولاً؟"}
    
    B -->|ملف idor_targets.txt| C["اذهب إلى: 04-authorization-and-access-control<br>ابدأ باختبار ثغرات BOLA وتغيير المعرفات"]
    B -->|ملف api_endpoints.txt| D["اذهب إلى: 06-api-and-modern-web<br>ابدأ باختبار Mass Assignment و Excessive Data"]
    B -->|ملف httpx_info.txt (لوحات دخول/تسجيل)| E["اذهب إلى: 03-authentication-workflow<br>ابدأ باختبار 2FA Bypass و Brute-Force و Registration"]
    B -->|ملف all_urls_clean.txt (حقول بحث/إدخال)| F["اذهب إلى: 08-client-side (XSS)<br>و 07-server-side (SQLi & SSRF)"]
    B -->|ملف secrets_found.txt (مفاتيح مسربة)| G["اذهب إلى: 09-reporting-and-templates<br>وثق تسريب المفاتيح وأبلغ عنها فوراً!"]
```

### 1. الخطوة الأولى (High-Value API & IDOR):
افتح ملف `idor_targets.txt`. خذ الروابط وضعها في Burp Repeater، ثم اتبع خطوات:
👉 [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|دليل فحص BOLA والتلاعب بالمعرفات]]

### 2. الخطوة الثانية (صفحات التسجيل والدخول المكتشفة):
افحص في `httpx_info.txt` عن صفحات `/login`, `/register`, `/forgot-password`، ثم اتبع خطوات:
👉 [[03-authentication-workflow/01-registration/role-parameter-tampering|دليل ثغرات التسجيل وتلاعب الصلاحيات]]  
👉 [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|دليل تجاوز التحقق بخطوتين 2FA]]

### 3. الخطوة الثالثة (نقاط الـ API الحديثة):
افتح `api_endpoints.txt` وجرب إضافة حقول سرية في طلبات الـ PUT و POST:
👉 [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|دليل ثغرات Mass Assignment]]

