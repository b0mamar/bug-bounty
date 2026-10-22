> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🧭 خارطة ربط مخرجات الاستطلاع بالأقسام التسعة (Recon-to-Modules Attack Matrix)

> **الهدف**: دليلك المباشر الذي يجيب عن السؤال الحاسم:  
> **"لدي الآن نتائج الاستطلاع وملفات الـ txt... إلى أي ملف وأي قسم في المستودع أذهب فوراً لأبدأ صيد الثغرات؟"**

---

## 🗺️ الجدول التفاعلي: من ملف الاستطلاع ➡️ إلى قسم الثغرة في المستودع

| ملف المخرجات من الاستطلاع | ماذا يحتوي الملف؟ | القسم والملف المستهدف في المستودع | ما نوع الهجوم الذي تبدأ به في Burp؟ |
|---|---|---|---|
| `idor_targets.txt` | روابط تحتوي على أرقام ومعرفات (`/user/102`, `?order_id=`) | [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|04. BOLA & IDOR]] | استبدال رقم الـ ID برقم مستخدم آخر (مستخدم B) |
| `api_endpoints.txt` | مسارات الـ REST (`/api/v1/`, `/internal/`, Swagger) | [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|06. REST API & Mass Assignment]] | إضافة حقول إدارية في JSON (`"role":"admin"`, `"is_verified":true`) |
| `graphql_endpoints.txt` | روابط `/graphql` أو `/api/graphql` | [[06-api-and-modern-web/02-graphql/introspection-and-schema-leaks|06. GraphQL Introspection]] | إرسال استعلام Introspection وسحب كود قاعدة البيانات كاملاً |
| `auth_urls.txt` | صفحات الدخول والتسجيل ونسيت كلمة السر | [[03-authentication-workflow/01-registration/role-parameter-tampering|03. ثغرات التسجيل]] و [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|تجاوز 2FA]] | تلاعب معاملات التسجيل، وتعديل استجابة OTP إلى `200 OK` |
| `reset_pass_urls.txt` | روابط `/forgot-password`, `/reset-password` | [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|03. تسميم استعادة كلمة السر]] | إضافة `X-Forwarded-Host` لسرقة رابط التعيين عبر Collaborator |
| `ssrf_params.txt` | معاملات تقبل روابط (`url=`, `pdf=`, `feed=`, `image=`) | [[07-server-side-vulnerabilities/01-ssrf/cloud-metadata-169-254|07. ثغرات SSRF والميتاداتا]] | حقن رابط السحابة `http://169.254.169.254/latest/meta-data/` |
| `file_params.txt` | معاملات مسارات ملفات (`file=`, `path=`, `doc=`, `page=`) | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/path-traversal-and-lfi|07. تخطي المسارات LFI]] | حقن `../../../../etc/passwd` والتجاوزات المزدوجة |
| `upload_forms.txt` | نقاط رفع الملفات (صور البروفايل، السيرة، المرفقات) | [[07-server-side-vulnerabilities/03-file-upload-and-traversal/extension-and-mime-bypasses|07. تجاوز فلاتر رفع الملفات]] | رفع شل PHP/PHTML أو ملف SVG محقون بـ XSS |
| `search_inputs.txt` | معاملات بحث ونصوص تنعكس في الصفحة (`q=`, `search=`) | [[08-client-side-vulnerabilities/01-xss/reflected-xss-methodology|08. Reflected XSS]] و [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/union-and-error-based-sqli|SQL Injection]] | حقن وسوم XSS وفحص خطأ علامة الاقتباس `' OR sleep(10)--` |
| `redirect_params.txt` | معاملات إعادة التوجيه (`next=`, `redirect=`, `return_to=`) | [[08-client-side-vulnerabilities/03-open-redirect-and-clickjacking/open-redirect-oauth-stealing|08. Open Redirect و OAuth]] | سرقة توكنات OAuth عبر الدمج مع رابط إعادة التوجيه |
| `checkout_urls.txt` | صفحات الدفع والشراء والسلة (`/cart`, `/checkout`) | [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|05. السعر السالب والدفع]] | تعديل السعر إلى `0.00`، تخطي خطوات الدفع، والتلاعب بالكميات |
| `coupon_urls.txt` | خانات إدخال كود الخصم والمكافآت | [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|05. إعادة استخدام الكوبون]] | تطبيق نفس الكود 5 مرات متتالية أو الصرف المزدوج |
| `wallet_actions.txt` | سحب الرصيد، التحويلات، صرف بطاقات الهدايا | [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|05. سباق التزامن HTTP/2]] | إرسال طلبي صرف متزامنين في حزمة شبكية واحدة (Parallel Request) |
| `secrets_found.txt` | توكنات ومفاتيح سحابة مستخرجة من الجافاسكريبت | [[09-reporting-and-templates/01-hackerone-bugcrowd-templates|09. كتابة التقرير فوراً]] | توثيق تسريب مفاتيح AWS أو Stripe وإرسال تقرير عاجل |
| `httpx_403.txt` | لوحات تحكم تظهر `403 Forbidden` | [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|02. ترويسات Hop-by-Hop]] و [[04-authorization-and-access-control/02-bfla-broken-function-level/http-verb-and-header-override|BFLA]] | إضافة `X-Original-URL: /admin` أو `Connection: close` لتجاوز WAF |
| `cached_urls.txt` | استجابات تحتوي على ترويسة `X-Cache: HIT` | [[02-edge-and-infrastructure/02-web-cache-poisoning|02. تسميم وخداع الكاش]] | إضافة ترويسات غير مفتاحية `X-Forwarded-Host` أو لاحقة `/test.css` |
| `ws_endpoints.txt` | قنوات اتصال حي (`ws://`, `wss://`, `/socket.io/`) | [[06-api-and-modern-web/03-websockets/cross-site-websocket-hijacking|06. اختطاف جلسات الويب سوكيت]] | فحص التحقق من رأس `Origin` لاختطاف المحادثات الحية |

---

## 🛠️ أدوات إضافية خارقة لتوسيع سطح الهجوم والوصول لثغرات لا يراها أحد (Beyond NahamSec)

إذا أردت التفوق على 90% من الصيادين الذين يستخدمون نفس أوامر NahamSec الأساسية، أضف هذه الأسلحة لترسانتك:

### 1. كشف الـ Origin IP الحقيقي وتجاوز Cloudflare WAF
كثير من الشركات تضع حماية Cloudflare WAF على النطاقات، لكن الخادم الأصلي (Origin Server) مكشوف على الإنترنت بدون أي حماية!
- **الأداة**: **FavFreak** + Shodan
- **الفكرة**: استخراج الـ Favicon Hash الخاص بالهدف، ثم البحث عنه في Shodan:
```bash
# حساب تجزئة الأيقونة Favicon
curl -s "https://target.com/favicon.ico" | python3 -c "import mmh3,sys,codecs; print(mmh3.hash(codecs.encode(sys.stdin.buffer.read(), 'base64')))"
# ابحث في Shodan عن: http.favicon.hash:NUMBER
```
إذا وجدت عنوان IP مباشر يرجع نفس الأيقونة، يمكنك مهاجمته مباشرة بدون WAF وبدون قيود Rate Limit!

---

### 2. تخمين النطاقات الافتراضية الداخلية (Virtual Host Fuzzing - VHost)
الشركات تستضيف لوحات تحكم داخلية على نفس الـ IP لكن بدون تسجيلها في الـ Public DNS (تفتح فقط لمن يرسل ترويسة Host محددة):
- **الأداة**: **FFUF**:
```bash
ffuf -u "http://TARGET_IP" \
  -H "Host: FUZZ.target.com" \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt \
  -fs 1520 -mc 200,301,302
```
*(حيث `fs 1520` هو حجم الصفحة الافتراضية لاستبعاد الردود المكررة).*

---

### 3. تنقيب الباراميترات التاريخية (ParamSpider)
الزواحف العادية تزحف الصفحات الحالية فقط، لكن **ParamSpider** تستخرج كل الروابط بالباراميترات من أرشيف الإنترنت المظلم على مدار 10 سنوات:
```bash
python3 paramspider.py -d target.com --level high -o params_history.txt
```
النتيجة: آلاف الروابط المحقونة بمعاملات جاهزة للفحص فوراً بـ SQLi و XSS و SSRF.

---

### 4. الفحص التلقائي للثغرات سهلة القطف (Nuclei Rapid Triage)
بعد تشغيل `httpx_info.txt`، لا تضيع الوقت في فحص الـ CVEs المعروفة يدوياً؛ دع Nuclei يفحصها خلال 60 ثانية:
```bash
nuclei -l httpx_info.txt \
  -tags cve,misconfig,exposure,takeover \
  -severity medium,high,critical \
  -rate-limit 150 \
  -silent -o nuclei_critical_findings.txt
```

---

### 5. فحص استيلاء النطاقات (Subdomain Takeover - Subzy)
عندما تحذف الشركة خدمة على AWS S3 أو GitHub Pages أو Heroku وتنسى حذف سجل CNAME في الـ DNS:
```bash
subzy run --targets resolved.txt --hide_fails
```
إذا ظهرت كلمة `VULNERABLE`، يمكنك حجز الخدمة باسمك والاستيلاء على النطاق الفرعي بالكامل خلال 3 دقائق!

---

### 6. البحث في مستودعات GitHub المسربة (Git Recon)
المبرمجون يرفعون أحياناً ملفات تحتوي على روابط داخلية وتوكنات في حساباتهم الشخصية:
- ابحث في GitHub Search عن:
  - `"target.com" password`
  - `"target.com" api_key`
  - `"target.com" Authorization: Bearer`
  - `"target.com" AWS_SECRET_ACCESS_KEY`

---

## ⚡ خط سير العمل المقترح لكل جلسة صيد (Action Plan)

```text
[1] شغّل سكربت الاستطلاع:
    ./ultimate_recon.sh target.com

[2] أثناء عمل الاستطلاع (10 دقائق):
    - ابحث في GitHub عن تسريبات: "target.com" API_KEY
    - افحص استيلاء النطاقات: subzy run --targets subfinder.txt

[3] فور انتهاء السكربت، ابدأ الفحص بالترتيب حسب العائد المالي (ROI):
    1. افتح idor_targets.txt       -> توجه إلى [04-authorization-and-access-control]
    2. افتح api_endpoints.txt      -> توجه إلى [06-api-and-modern-web]
    3. افتح httpx_info.txt         -> توجه إلى [03-authentication-workflow]
    4. افتح params_found.txt       -> توجه إلى [07-server-side] و [08-client-side]
    5. اختبر مسار الشراء والسلة    -> توجه إلى [05-business-logic-and-workflows]
```

