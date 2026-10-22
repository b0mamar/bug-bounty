> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# ⚡ منهجية الاستطلاع الشاملة (NahamSec Recon Methodology)

> **المصدر**: ورشة وسير عمل NahamSec & ProjectDiscovery  
> **الهدف**: بناء سير عمل (Workflow) متكامل وسريع لاكتشاف الأصول (Asset Discovery) والمحتوى (Content Discovery) باستخدام أدوات Project Discovery الحديثة.

---

## 🧭 فهرس المنهجية
1. [المرحلة 1: الإعداد الأولي للبيئة والسيرفر (VPS Setup)](#المرحلة-1-الإعداد-الأولي)
2. [المرحلة 2: اكتشاف الأصول (Asset & Subdomain Discovery)](#المرحلة-2-اكتشاف-الأصول)
3. [المرحلة 3: اكتشاف المحتوى والزحف (Content Discovery & Crawling)](#المرحلة-3-اكتشاف-المحتوى)
4. [المرحلة 4: التصفية والتحليل (Filtering & Analysis)](#المرحلة-4-التصفية-والتحليل)
5. [سير العمل الفوري (The Pipeline One-Liner)](#سير-العمل-المتكامل-one-liner)
6. [السكربت الإنتاجي الآمن (Production Bash Script)](#السكربت-الإنتاجي-الآمن-بديل-الـ-one-liner)
7. [التقييم الفني: نقاط القوة وما ينقص المنهجية لتصبح خارقة (Expert Elevation)](#التقييم-الفني-والتحسينات-المتقدمة)

---

## المرحلة 1: الإعداد الأولي

### 1. تجهيز الـ VPS
- يفضل استخدام سيرفر VPS خارجي (مثل Hostinger أو DigitalOcean أو Hetzner) بنظام **Ubuntu 22.04 / 24.04 LTS** لتفادي حظر الـ IP المنزلي والاستفادة من سرعة اتصال الخوادم (1Gbps+).

### 2. تثبيت الحزم الأساسية و Oh-My-Zsh:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install zsh git build-essential nmap curl jq -y
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 3. تثبيت لغة Go وضبط المسارات:
```bash
sudo apt install golang-go -y
echo 'export GOPATH=$HOME/go' >> ~/.zshrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.zshrc
source ~/.zshrc
```

### 4. تثبيت حزمة أدوات Project Discovery كاملة عبر `pdctl`:
```bash
go install -v github.com/projectdiscovery/pdctl/cmd/pdctl@latest
pdctl install -all
```
*(يقوم تلقائياً بتثبيت: subfinder, httpx, naabu, katana, dnsx, alterx, tlsx, asnmap, nuclei, chaos).*

### 5. تثبيت أداة `massdns` لحل الـ DNS فائق السرعة:
```bash
git clone https://github.com/blechschmidt/massdns.git
cd massdns
make
sudo cp bin/massdns /usr/local/bin/
cd .. && rm -rf massdns
```

---

## المرحلة 2: اكتشاف الأصول (Asset Discovery)

```mermaid
flowchart LR
    A["النطاق المستهدف<br>(target.com)"] --> B["subfinder + shuffledns"]
    B --> C["alterx<br>(تبديل الكلمات)"]
    C --> D["dnsx<br>(فلترة النطاقات الحية)"]
    D --> E["naabu<br>(فحص المنافذ المفتوحة)"]
```

### الخطوة 1: جمع النطاقات الفرعية (Subdomains)
- **البحث السلبي الشامل بـ `subfinder`:**
  > **تنبيه مهم**: أضف مفاتيح الـ API المجانية (مثل Chaos, Censys, Shodan, VirusTotal, SecurityTrails) داخل ملف `~/.config/subfinder/provider-config.yaml` لمضاعفة النتائج 5 أضعاف!
  ```bash
  subfinder -d target.com -all -o domains.txt
  ```

- **التخمين والقوة الغاشمة بـ `shuffledns` (Brute-Force):**
  ```bash
  shuffledns -d target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -r resolvers.txt -o shuffledns_domains.txt -silent
  ```

### الخطوة 2: توليد تبديلات النطاقات (Permutations) بـ `alterx`:
تأخذ النطاقات المكتشفة وتخمن احتمالات إضافية (مثل تحويل `api.target.com` إلى `api-dev.target.com` و `api-staging.target.com`):
```bash
cat domains.txt | alterx -o permutations.txt
```

### الخطوة 3: التحقق من النطاقات الحية بـ `dnsx`:
حل أسماء النطاقات واستبعاد النطاقات الميتة:
```bash
cat permutations.txt | dnsx -o resolved.txt
```

### الخطوة 4: فحص المنافذ المفتوحة بـ `naabu`:
```bash
naabu -l resolved.txt -top-ports 100 -exclude-ports 22 -o open_ports.txt
```

---

## المرحلة 3: اكتشاف المحتوى (Content Discovery)

```mermaid
flowchart LR
    A["open_ports.txt"] --> B["httpx<br>(فحص خدمات الويب)"]
    B --> C["katana<br>(الزحف الحي والجافاسكريبت)"]
    B --> D["urlfinder<br>(الأرشيف والبحث السلبي)"]
    C & D --> E["all_urls.txt<br>(قاعدة بيانات الروابط)"]
```

### الخطوة 1: استكشاف عناوين الويب واستخراج التقنيات بـ `httpx`:
```bash
cat open_ports.txt | httpx -title -status-code -content-length -follow-redirects -o httpx_info.txt
```
أو الأمر المختصر:
```bash
cat open_ports.txt | httpx -title -sc -cl -location -fr -o httpx_summary.txt
```

### الخطوة 2: الزحف الحي (Live Crawling) بـ `katana`:
- **الزحف العادي:**
  ```bash
  katana -u https://target.com -o crawled.txt
  ```
- **الزحف مع تحليل الجافاسكريبت العميق (`-js`):**
  ```bash
  katana -u https://target.com -js -o crawled_js.txt
  ```
- **الزحف الموثق (Authenticated Crawling باشتراك/كوكي جلسة):**
  *(يكشف 80% من المسارات المحمية التي لا يراها الزائر العادي)*:
  ```bash
  katana -u https://target.com -H "Cookie: session=xxx; token=yyy" -o crawled_auth.txt
  ```

### الخطوة 3: البحث السلبي عن الروابط القديمة بـ `urlfinder`:
```bash
urlfinder -l domains.txt -o passive_urls.txt
```

---

## المرحلة 4: التصفية والتحليل (Filtering & Analysis)

### 1. دمج الروابط وحذف التكرار:
```bash
cat crawled.txt passive_urls.txt | sort -u > all_urls.txt
```

### 2. فحص حالة الروابط بـ `httpx`:
```bash
cat all_urls.txt | httpx -status-code -content-type -o filtered_urls.txt
```

---

## سير العمل المتكامل (One-Liner Workflow)

> تشغيل خط الاستطلاع كاملاً عبر الـ Pipes بأمر واحد:

```bash
subfinder -d target.com -all | alterx | dnsx | naabu -top-ports 100 | httpx -title -status-code | katana -js -o recon_results.txt
```

---

## السكربت الإنتاجي الآمن (بديل الـ One-Liner)

> [!WARNING]
> تشغيل الأمر كـ **One-Liner عبر الـ Pipes** في الأهداف الكبيرة يحمل مخاطر: إذا سقطت أداة واحدة أو انقطع الاتصال أو أردت إعادة فحص الروابط دون إعادة جمع النطاقات من الصفر ستفقد كل شيء!  
> **الحل الاحترافي**: استخدم هذا السكربت البسيط الذي يحفظ مخرجات كل مرحلة في ملف منفصل:

```bash
#!/bin/bash
TARGET=$1
if [ -z "$TARGET" ]; then
    echo "Usage: ./recon.sh target.com"
    exit 1
fi

OUT="recon_$TARGET"
mkdir -p "$OUT"
echo "[+] Starting Recon for $TARGET at $(date)"

echo "[+] 1. Subdomain Discovery..."
subfinder -d "$TARGET" -all -silent > "$OUT/subfinder.txt"

echo "[+] 2. Permutations..."
alterx -l "$OUT/subfinder.txt" -silent > "$OUT/permutations.txt"

echo "[+] 3. DNS Resolution..."
cat "$OUT/subfinder.txt" "$OUT/permutations.txt" | sort -u | dnsx -wd "$TARGET" -silent > "$OUT/resolved.txt"

echo "[+] 4. Port Scanning..."
naabu -l "$OUT/resolved.txt" -top-ports 100 -exclude-ports 22 -silent > "$OUT/open_ports.txt"

echo "[+] 5. HTTP Probing..."
httpx -l "$OUT/open_ports.txt" -title -sc -cl -location -fr -silent > "$OUT/httpx_info.txt"

echo "[+] 6. Web Crawling & JS Analysis..."
httpx -l "$OUT/open_ports.txt" -silent | katana -js -depth 3 -silent > "$OUT/katana_urls.txt"

echo "[+] 7. Extracting APIs & IDs for Testing..."
cat "$OUT/katana_urls.txt" | grep -Ei "(\/api\/|\/v[0-9]\/|id=|user=)" | sort -u > "$OUT/high_value_endpoints.txt"

echo "[✓] Recon Complete! Results saved in $OUT/"
```

---

## التقييم الفني والتحسينات المتقدمة (Expert Opinion & Elevation)

### 🌟 1. ما رأينا في هذه المنهجية؟ (The Good)
1. **تناغم وسرعة فائقة**: جميع الأدوات مبنية بلغة Go من فريق **ProjectDiscovery**، مما يعني أنها تستهلك القليل من الذاكرة وتدعم معمارية الـ Pipeline (`stdin` / `stdout`).
2. **استخدام `alterx` (توليد التبديلات)**: خطوة ذكية جداً يغفل عنها 70% من المبتدئين. اكتشاف نطاقات مثل `api-dev` و `internal-qa` يعطي صيداً ثميناً جداً.
3. **الزحف مع الجافاسكريبت والمصادقة (`katana -js` & Authenticated)**: هذه النقطة بالتحديد هي الفارق بين صائد يكتشف مسارات عامة يراها الجميع، وصائد يكتشف واجهات API داخلية لا يراها أحد.

---

### ⚠️ 2. ما هي الثغرات والعيوب في هذا السير؟ (The Missing Gaps)

1. **فخ الـ Wildcard DNS (الخطر الأكبر)**:
   - عند تشغيل `alterx` على هدف مفعل فيه Wildcard DNS (مثل `*.target.com` يرجع `200 OK` لأي نطاق عشوائي)، فإن `dnsx` بدون خيار Wildcard Detection سينتج لك **50,000 نطاق وهمي**!
   - **الترقية اللازمة**: استخدم دائماً: `dnsx -wd target.com`.

2. **قوائم الـ Resolvers**:
   - الاعتماد على الـ DNS الافتراضي للـ VPS سيؤدي لحظر السيرفر من Cloudflare و Google بعد 5 دقائق من التخمين المكثف.
   - **الترقية اللازمة**: استخدام أداة `dnsvalidator` لتوليد قائمة `resolvers.txt` نظيفة وموثوقة.

3. **غياب استخراج أسرار الجافاسكريبت (Secrets Mining)**:
   - المنهجية زحفت واستخرجت ملفات الـ JS عبر `katana -js`، لكنها **توقفت هنا** ولم تقم بفحص محتوى الـ JS لاستخراج مفاتيح AWS، ومفاتيح Stripe، وتوكنات JWT المسربة!
   - **الترقية اللازمة**: تمرير ملفات الـ JS لأداة `SecretFinder` أو `mantra`.

4. **غياب فحص الباراميترات المخفية (Hidden Parameters)**:
   - روابط الـ API المستخرجة من الكاتانا غالباً ما ينقصها معرفة الباراميترات المخفية.
   - **الترقية اللازمة**: دمج أداة `arjun` للبحث عن المعاملات غير الموثقة في روابط الـ API.

---

### 🚀 الخلاصة والتوصية:
منهجية NahamSec ممتازة جداً كـ **Recon Core** (نواة استطلاع صلبة وسريعة)، ولكن بدمج:
1. **فلترة الـ Wildcard بـ `dnsx -wd`**
2. **استخراج الأسرار من ملفات الـ JS بـ `SecretFinder`**
3. **التنظيف بـ `uro` و `gau`**

تتحول من مجرد "أوامر استطلاع تقليدية" إلى **ماكينة صيد أوتوماتيكية متقدمة** تصنع أهدافاً جاهزة للاستغلال المباشر في باقي مراحل المستودع!

