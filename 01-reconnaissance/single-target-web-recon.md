> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 01. الاستطلاع والاستكشاف]] / [[01-reconnaissance/single-target-web-recon|🎯 استطلاع الهدف الفردي]]

---

# 🎯 منهجية استطلاع الهدف الفردي ونطاق الويب المحدود (Single-Target Web Reconnaissance)

> **المجال**: اختبار تطبيقات الويب المحددة بنطاق واحد أو واجهة API فقط (Single Domain / Narrow Scope).  
> **الهدف**: استخراج 100% من الروابط، المسارات، المعاملات المخفية، ملفات السورس المسربة، ونقاط النهاية (Endpoints) دون الاعتماد على النطاقات الفرعية.

---

## 📌 1. التحدي: لماذا يفشل الباحثون في النطاقات الفردية (Single Targets)؟

في معظم برامج الـ Bug Bounty، يتم تحديد النطاق كهدف فردي مثل:
`https://app.target.com` أو `https://target.com` فقط دون إتاحة نطاقات فرعية (`*.target.com` خارج النطاق).

| استطلاع النطاق العريض (Wide Scope) | استطلاع الهدف الفردي (Single Target) |
|---|---|
| البحث عن سيرفر منسي أو ضعيف بين مئات النطاقات الفرعية (`subfinder`, `naabu`). | الغوص عميقاً داخل منطق تطبيق واحد واستخراج ما نسيه المطور. |
| الاعتماد على الثغرات السهلة الجاهزة (CVEs, Subdomain Takeover). | الاعتماد على ثغرات الـ Logic، والـ IDOR، والـ API، وحقن المعاملات. |
| التخمين السطحي والعام. | استخراج كود الجافاسكريبت، وفك الـ Source Maps، واستخراج المعاملات المخفية وتاريخ الأرشيف. |

> [!IMPORTANT]
> **قاعدة النجاح في الهدف الفردي**: التطبيق الذي تراه في المتصفح هو مجرد 20% فقط من سطح الهجوم الحقيقي. الـ 80% الباقية مخبأة داخل: ملفات الجافاسكريبت المجمعة، النسخ التاريخية في الأرشيف، واجهات الـ API غير الموثقة، ومسارات المطورين التجريبية (`/staging`, `/beta`, `/v1`).

---

## 🗺️ سير عمل استطلاع الهدف الفردي (Single-Target Pipeline)

```mermaid
flowchart TD
    A["🎯 الهدف الفردي: https://app.target.com"] --> B["1. التنقيب في الأرشيف والتاريخ<br/>(waymore / gau / urlfinder)"]
    A --> C["2. الزحف الحي الموجه والمصادق<br/>(katana -headless -auth)"]
    A --> D["3. استخراج كنز الجافاسكريبت<br/>(Source Maps / Endpoints / Secrets)"]
    B --> E["تصفية وتنقية الروابط (uro / anew)"]
    C --> E
    D --> E
    E --> F["4. التخمين الذكي الموجه<br/>(ffuf -ac / kiterunner)"]
    E --> G["5. صيد المعاملات المخفية<br/>(x8 / arjun / Param Miner)"]
    F --> H["🚀 بنك أهداف متكامل جاهز للصيد في Burp Suite"]
    G --> H
```

---

## 🕰️ المرحلة 1: التنقيب في الأرشيف والتاريخ المنسي (Archive & Passive Mining)

التطبيقات تتغير وتتحدث باستمرار، ولكن السيرفرات تحتفظ بالمسارات القديمة وتدعمها في الخلفية (Legacy Endpoints). هذه المسارات غالباً ما تفتقر للتحقق الأمني.

### 1.1 استخراج الروابط بجميع المصادر التاريخية باستخدام `waymore`
أداة `waymore` لا تكتفي بـ Wayback Machine، بل تسحب من 7 محركات أرشيف كبرى (Wayback, Common Crawl, AlienVault OTX, URLScan, VirusTotal):

```bash
TARGET="app.target.com"
mkdir -p recon_$TARGET && cd recon_$TARGET

# سحب كافة الروابط التاريخية للهدف الفردي فقط
waymore -i $TARGET -mode U -oU waymore_urls.txt
```

### 1.2 تحميل وتفتيش الاستجابات التاريخية (Historical Responses Mining)
خدعة حصرية لـ `waymore`: تحميل ملفات الاستجابة القديمة التي خزنتها أرشيفات الويب، والبحث داخلها عن تعليقات المطورين، الروابط الداخلية، ومفاتيح API تم حذفها من الموقع الحي:

```bash
# تحميل الاستجابات التاريخية للأرشيف
waymore -i $TARGET -mode R -f -lr 500 -oR ./archived_responses/

# البحث داخل الاستجابات المخزنة عن أسرار وروابط داخلية
grep -Ero "([a-zA-Z0-9_-]{20,}==|AKIA[0-9A-Z]{16}|Bearer [a-zA-Z0-9_\-\.]+)" ./archived_responses/
grep -Ero "(https?://[a-zA-Z0-9\./?=_-]+)" ./archived_responses/ | sort -u > archived_extracted_links.txt
```

### 1.3 الدمج والتصفية مع `gau` و `uro`
```bash
# سحب الروابط عبر GAU
gau $TARGET --providers wayback,commoncrawl,otx,urlscan --threads 10 >> raw_archive.txt
cat waymore_urls.txt >> raw_archive.txt

# تنظيف التكرارات والملفات غير المفيدة (الصور، الخطوط، الفيديو) مع إبقاء المسارات الحساسة
cat raw_archive.txt | uro | grep -E "^https?://$TARGET" | sort -u > archive_clean_urls.txt
echo "[+] عدد الروابط المستخرجة من الأرشيف: $(wc -l < archive_clean_urls.txt)"
```

---

## 🕷️ المرحلة 2: الزحف الحي المتقدم والزحف بمصادقة (Active & Authenticated Crawling)

الزحف السطحي المعتاد يتوقف عند الشاشات التي تحتاج تسجيل دخول أو التي تستخدم أطر عمل حديثة (React/Vue/Angular). الزحف الحقيقي يتطلب متصفحاً حقيقياً ومصادقة نشطة.

### 2.1 الزحف الحي الخفيف والعميق عبر `katana`
```bash
# زحف متقدم مع تفعيل فك رموز JavaScript، استخراج النماذج، والتحليل التلقائي
katana -u "https://$TARGET" \
  -depth 4 \
  -jc \
  -kf \
  -fx \
  -xhr \
  -silent \
  -o live_crawled_urls.txt
```

### 2.2 الزحف باستخدام متصفح Headless (للمواقع المبنية بـ React و SPAs)
المواقع الحديثة لا تحتوي على روابط في كود الـ HTML الثابت، بل تولدها عبر جافاسكريبت أثناء التفاعل.
```bash
katana -u "https://$TARGET" \
  -headless \
  -system-chrome \
  -depth 3 \
  -js-crawl \
  -form-extraction \
  -o headless_urls.txt
```

### 2.3 الزحف بمصادقة (Authenticated Crawling) — خطوة حاسمة!
أكبر الثغرات وأعلاها مكافأة (IDOR, Mass Assignment, Privilege Escalation) تقع **خلف جدار تسجيل الدخول**.
```bash
# استخراج كوكيز الجلسة من Burp Suite وتمريرها لأداة الزحف
AUTH_COOKIE="session=s%3Axyz...; token=eyJhbGciOi..."

katana -u "https://$TARGET" \
  -H "Cookie: $AUTH_COOKIE" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -depth 4 \
  -jc \
  -form-extraction \
  -o authenticated_crawled_urls.txt
```

---

## 📜 المرحلة 3: كنز ملفات الجافاسكريبت وخرائط السورس (JS & Source Maps Mining)

تطبيقات الويب الحديثة تضع 90% من منطقها في ملفات Frontend JavaScript. التنقيب في هذه الملفات هو الطريق الأسرع للعثور على ثغرات الـ API غير الموثقة.

### 3.1 عزل وتحميل كافة ملفات الـ JS
```bash
# استخراج روابط ملفات الـ JS من جميع الروابط الحية والأرشيفية
cat archive_clean_urls.txt live_crawled_urls.txt authenticated_crawled_urls.txt \
  | grep -Ei "\.js(\?.*)?$" \
  | grep -v "\.json" \
  | sort -u > all_js_links.txt

echo "[+] تم العثور على $(wc -l < all_js_links.txt) ملف JavaScript."
```

### 3.2 التقنية الذهبية: استرجاع الكود المصدري الأصلي عبر Source Maps (`.js.map`)
عندما يبني المطورون تطبيقات (React, Next.js, Vue, TypeScript) باستخدام Webpack أو Vite، يتم ضغط الكود في ملفات مثل `main.a8f9c.js`. في كثير من الأحيان، ينسى المطورون حذف ملفات الخرائط (`.js.map`) من خوادم الإنتاج!

#### كيف تتحقق من وجود الخريطة؟
ابحث في نهاية ملف الجافاسكريبت عن تعليق التوجيه:
```http
//# sourceMappingURL=main.a8f9c.js.map
```

#### فك وتنزيل شجرة المشروع الأصلية (Reconstructing Source Tree):
باستخدام أداة `unwebpack-sourcemap` أو `unmapjs`:

```bash
# تثبيت unwebpack-sourcemap
# git clone https://github.com/rarecoil/unwebpack-sourcemap.git

# تفكيك ملف الخريطة واسترجاع كود السورس بالكامل مع التعليقات وملفات .ts/.vue
python3 unwebpack_sourcemap.py https://$TARGET/static/js/main.js.map ./extracted_source_code/

# أو استخدام unmapjs
npx unmapjs https://$TARGET/static/js/main.js.map -o ./unpacked_source/
```

> [!TIP]
> **ماذا تجد داخل الكود الأصلي المفكوك؟**
> - شجرة ملفات المشروع الأصلية كاملة كما كتبت في VS Code (`src/pages/admin/`, `src/api/auth.ts`).
> - جميع مسارات الـ API المخفية والـ Routes غير المعلنة في الموقع.
> - أسماء المعاملات والمتغيرات الأصلية (قبل الـ Minification).
> - مفاتيح API داخلية، تعليقات المطورين، وروابط السيرفرات التجريبية (Staging).

### 3.3 استخراج المسارات المخفية من كود الـ JS العادي (Regex Parsing)
إذا لم تكن ملفات الـ `.map` متوفرة، نقوم بالتنقيب في كود الجافاسكريبت المضغوط باستخدام تعبيرات Regex:

```bash
# تنزيل ملفات الـ JS محلياً
mkdir -p js_files
cat all_js_links.txt | while read js_url; do
  curl -s -k "$js_url" -o "js_files/$(echo "$js_url" | md5sum | cut -d' ' -f1).js"
done

# استخراج الروابط ومسارات الـ API
grep -Eroh "(\"|')(\/[a-zA-Z0-9_\-\.\/]{2,}|https?://[a-zA-Z0-9_\-\.\/]{2,})(\"|')" js_files/ \
  | tr -d "\"'" \
  | grep -vE "\.(png|jpg|jpeg|gif|css|svg|woff|woff2)$" \
  | sort -u > js_discovered_endpoints.txt
```

### 3.4 البحث عن الأسرار والمفاتيح المسربة
```bash
# فحص الملفات المجمعة باستخدام SecretFinder
cat all_js_links.txt | while read url; do
  python3 SecretFinder.py -i "$url" -o cli >> js_secrets.txt
done

# فلترة سريعة للمفاتيح والتوكنات الحساسة
grep -Ei "(api[_-]?key|secret|token|password|auth|bearer|aws|firebase)" js_secrets.txt
```

---

## ⚡ المرحلة 4: التخمين الذكي للمحتوى والمسارات (Smart Fuzzing)

في فحص الهدف الفردي، التخمين العشوائي بقائمة 200,000 كلمة يؤدي إلى حظر الـ IP بواسطة Cloudflare أو WAF (429 Too Many Requests أو 403 Forbidden).  
**الحل هو التخمين المتكيف والموجه (Smart Contextual Fuzzing):**

### 4.1 التخمين الذكي باستخدام `ffuf` مع المعايرة التلقائية (`-ac`)
خيار `-ac` يختبر الموقع مسبقاً لمعرفة الردود الافتراضية للروابط غير الموجودة، ويقوم تلقائياً بتجاهل صفحات الخطأ الزائفة (False Positives):

```bash
ffuf -u "https://$TARGET/FUZZ" \
  -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt \
  -ac \
  -rate 80 \
  -recursion \
  -recursion-depth 2 \
  -e .json,.xml,.bak,.old,.php,.action \
  -o ffuf_discovered_dirs.json
```

### 4.2 استهداف ملفات التهيئة والسورس الأكثر خطورة
افحص هذه الملفات ذات الأثر العالي فوراً:

```bash
# قائمة سريعة لأهم الملفات الحساسة
cat << 'EOF' > critical_files.txt
.git/HEAD
.git/config
.env
.env.local
.env.production
.dockerenv
docker-compose.yml
swagger.json
swagger/v1/swagger.json
openapi.json
api-docs
v2/api-docs
v3/api-docs
actuator/health
actuator/env
actuator/mappings
graphql
console
admin
dashboard
metrics
server-status
elmah.axd
web.config
phpinfo.php
EOF

ffuf -u "https://$TARGET/FUZZ" \
  -w critical_files.txt \
  -mc 200,301,302,401,403 \
  -o critical_hits.txt
```

### 4.3 كشف مسارات الـ API باستخدام `kiterunner`
تختلف واجهات الـ REST API في تسمياتها (`/api/v1/users`, `/api/v2/auth`). أداة `kiterunner` تستخدم ملفات مسارات مبنية من دراسة ملايين تطبيقات الويب (Assetnote Datasets):

```bash
# فحص مسارات الـ API التفاعلية
kr scan "https://$TARGET" -w /usr/share/kiterunner/routes-large.kite --max-connection-per-host 20 -o text > kiterunner_api_routes.txt
```

---

## 🎯 المرحلة 5: صيد المعاملات والمتحولات المخفية (Hidden Parameter Mining)

وجود معامل غير موثق (مثل `?admin=true` أو `?debug=1` أو `?redirect_url=`) يفتح الباب لثغرات حاسمة مثل:
- **Mass Assignment**
- **SSRF**
- **IDOR**
- **SQLi & XSS**

### 5.1 اكتشاف المعاملات باستخدام أداة `x8` (الأسرع والأحدث)
أداة `x8` (مكتوبة بلغة Rust) متفوقة في سرعتها وتفادي الفلاتر مقارنة بالأدوات القديمة:

```bash
# فحص معاملات GET لنقطة نهاية محددة
x8 -u "https://$TARGET/api/user/profile" -W /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -o x8_get_params.txt

# فحص معاملات POST بصيغة JSON
x8 -u "https://$TARGET/api/user/update" -X POST -W /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt --as-body --body '{"test":"1"}' -o x8_json_params.txt
```

### 5.2 اكتشاف المعاملات باستخدام `arjun`
```bash
# استخراج معاملات GET
arjun -u "https://$TARGET/products" -m GET -oT arjun_get.txt

# استخراج معاملات JSON Body
arjun -u "https://$TARGET/api/order/create" -m JSON -oT arjun_json.txt

# استخراج معاملات XML (ممتاز لثغرات XXE)
arjun -u "https://$TARGET/api/xml/process" -m XML -oT arjun_xml.txt
```

### 5.3 أهم المعاملات الخفية التي يجب تجربتها يدوياً (Golden Hidden Parameters)
عند إرسال أي طلب تعديل بيانات أو استعلام، جرب إضافة هذه المعاملات:

```http
?debug=true
?debug=1
?test=1
?admin=true
?isAdmin=true
?role=admin
?role_id=1
?internal=true
?preview=true
?show_hidden=1
?env=dev
?format=json
?enable_debug=1
```

---

## 🛠️ سكريبت الأتمتة الشامل لاستطلاع الهدف الفردي (`single_target_recon.sh`)

احفظ هذا السكريبت لتشغيله بنقرة واحدة عند استلام أي هدف ويب محدد بنطاق واحد:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script: single_target_recon.sh
# Purpose: Comprehensive Single-Target Web Reconnaissance Engine
# Usage: ./single_target_recon.sh app.target.com [Optional_Cookie]
# ==============================================================================

set -eo pipefail

if [ -z "$1" ]; then
    echo "Usage: $0 <target_domain_or_url> [cookie_string]"
    echo "Example: $0 app.target.com \"session=xyz; token=abc\""
    exit 1
fi

RAW_TARGET="$1"
TARGET=$(echo "$RAW_TARGET" | sed -e 's|^[^/]*//||' -e 's|/.*$||')
COOKIE="${2:-}"
OUT_DIR="recon_$TARGET"

mkdir -p "$OUT_DIR"
cd "$OUT_DIR"

echo "========================================================"
echo "🎯 STARTING DEEP RECON ON SINGLE TARGET: $TARGET"
echo "========================================================"

# 1. Historical Archive Mining
echo "[+] Step 1: Mining Historical Archives (waymore & gau)..."
waymore -i "$TARGET" -mode U -oU waymore_urls.txt > /dev/null 2>&1 || true
gau "$TARGET" --providers wayback,commoncrawl,otx,urlscan --threads 10 >> gau_urls.txt 2>/dev/null || true
cat waymore_urls.txt gau_urls.txt 2>/dev/null | uro | grep -E "^https?://$TARGET" | sort -u > archive_urls_clean.txt
echo "    [*] Extracted $(wc -l < archive_urls_clean.txt) clean archive URLs."

# 2. Live Crawling
echo "[+] Step 2: Live Crawling (Katana)..."
if [ -n "$COOKIE" ]; then
    echo "    [*] Crawling with Authentication Cookie..."
    katana -u "https://$TARGET" -H "Cookie: $COOKIE" -depth 3 -jc -kf -fx -silent -o live_urls.txt 2>/dev/null || true
else
    katana -u "https://$TARGET" -depth 3 -jc -kf -fx -silent -o live_urls.txt 2>/dev/null || true
fi
echo "    [*] Extracted $(wc -l < live_urls.txt) live crawled URLs."

# 3. Combine and Extract JS Files
echo "[+] Step 3: Isolating JavaScript Files..."
cat archive_urls_clean.txt live_urls.txt | sort -u > all_discovered_urls.txt
grep -Ei "\.js(\?.*)?$" all_discovered_urls.txt | grep -v "\.json" | sort -u > js_links.txt || true
echo "    [*] Found $(wc -l < js_links.txt) JavaScript files."

# 4. Check for Source Maps
echo "[+] Step 4: Checking for Exposed Source Maps (.js.map)..."
mkdir -p sourcemaps
while read -r js_url; do
    map_url="${js_url%%?*}.map"
    status_code=$(curl -s -k -o /dev/null -w "%{http_code}" "$map_url" || true)
    if [ "$status_code" = "200" ]; then
        echo "    [🔥 JACKPOT] Found Exposed Source Map: $map_url"
        echo "$map_url" >> sourcemaps/found_maps.txt
    fi
done < js_links.txt

# 5. Extract Endpoints from JS
echo "[+] Step 5: Extracting Endpoints from JS Files..."
mkdir -p downloaded_js
while read -r js_url; do
    curl -s -k "$js_url" -o "downloaded_js/$(echo "$js_url" | md5sum | cut -d' ' -f1).js" 2>/dev/null || true
done < js_links.txt

grep -Eroh "(\"|')(\/[a-zA-Z0-9_\-\.\/]{2,}|https?://[a-zA-Z0-9_\-\.\/]{2,})(\"|')" downloaded_js/ 2>/dev/null \
  | tr -d "\"'" \
  | grep -vE "\.(png|jpg|jpeg|gif|css|svg|woff|woff2)$" \
  | sort -u > js_endpoints.txt || true
echo "    [*] Discovered $(wc -l < js_endpoints.txt) hidden endpoints from JS."

# 6. Categorize URLs for Exploitation
echo "[+] Step 6: Categorizing targets for Burp Suite..."
cat all_discovered_urls.txt js_endpoints.txt | sort -u > master_target_list.txt

# APIs
grep -Ei "(\/api\/|\/v[0-9]\/|\/graphql|\/rest\/|\/internal\/)" master_target_list.txt > targets_api.txt || true
# IDOR targets (with IDs in path or query)
grep -Ei "(\/[0-9]{1,8}(\/|\?|$)|id=|user=|account=|order=|doc=)" master_target_list.txt > targets_idor.txt || true
# Sensitive files
grep -Ei "(\.env|\.git|\.json|\.xml|\.bak|\.config|\.yaml|\.yml)" master_target_list.txt > targets_sensitive.txt || true

echo "========================================================"
echo "✅ RECON COMPLETE! Results saved in $OUT_DIR/"
echo "   - Master URLs: $(wc -l < master_target_list.txt)"
echo "   - API Endpoints: $(wc -l < targets_api.txt)"
echo "   - IDOR Candidates: $(wc -l < targets_idor.txt)"
echo "   - Sensitive Files: $(wc -l < targets_sensitive.txt)"
echo "👉 Next Step: Import master_target_list.txt into Burp Suite Site Map!"
echo "========================================================"
```

---

## 🔗 الخطوة التالية
انتقل الآن إلى:
- [[01-reconnaissance/burp-suite-recon-guide|🛡️ دليل الاستطلاع المتقدم داخل Burp Suite (Burp Suite Recon)]] لتحويل هذه النتائج إلى أهداف مفحوصة بدقة.
- [[00-MASTER-CHECKLIST|⚡ قائمة الفحص السريعة الموحدة (60-Second Master Checklist)]] للبدء المباشر في فحص الثغرات.

