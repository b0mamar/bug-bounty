> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 01. الاستطلاع والاستكشاف]] / [[01-reconnaissance/burp-suite-recon-guide|🛡️ استطلاع Burp Suite الشامل]]

---

# 🛡️ منهجية الاستطلاع الشامل داخل Burp Suite (Burp Suite Recon Master Workflow)

> **المجال**: تحويل Burp Suite من مجرد بروكسي اعتراض إلى **محطة رادار مركزية** لاستكشاف أسرار التطبيق، الروابط، المعاملات، وهياكل الصلاحيات.  
> **الهدف**: رسم خريطة كاملة ودقيقة لمنطق التطبيق (Application Mapping) بدون تفويت أي زر أو مسار أو باراميتر مخفي.

---

## 📌 1. لماذا يعتبر استطلاع Burp Suite أقوى من الأدوات التلقائية؟

أدوات الفحص التلقائية (`ffuf`, `nuclei`, `katana`) رائعة في السرعة، لكنها:
- تجهل **منطق الأعمال (Business Logic)** وسياق العمليات متعددة الخطوات (Multi-step flows).
- لا تستطيع التعامل مع الجلسات التفاعلية، مثل توليد CSRF Tokens أو كود التحقق 2FA أو معالجة الـ Nonce.
- تولد ضجيجاً كبيراً على السيرفر، ما قد يؤدي إلى حظر الـ IP.

> [!TIP]
> **عقلية محترفي الـ Bug Bounty**:  
> الاستطلاع عبر Burp Suite يعتمد على "السير الميداني الذكي للتطبيق" (Smart App Walking). أنت تستكشف التطبيق بشرياً، بينما تترك محركات وإضافات Burp Suite تجمع وتحلل كل طلب واستجابة في الخلفية لبناء الـ Site Map الأقوى على الإطلاق.

---

## ⚙️ 2. الإعداد الاحترافي وعزل النطاق (Environment & Scope Setup)

قبل اعتراض أول طلب، يجب حماية مشروعك من التلوث بطلبات التحديث والمتصفح وخدمات الطرف الثالث (Analytics, CDNs, Ad networks).

### 2.1 ضبط الـ Target Scope المتقدم (Advanced Scope)
1. انتقل إلى: **Target > Scope Settings**.
2. فعّل خيار **Use advanced scope control**.
3. في جدول **Include in scope**، أضف نطاق الهدف بدقة:
   - **Protocol**: `https`
   - **Host/IP range**: `^app\.target\.com$`
   - **Port**: `443`
4. في جدول **Exclude from scope**، أضف روابط تسجيل الخروج فوراً (لمنع إلغاء الجلسة أثناء الفحص التلقائي):
   - `.*logout.*`
   - `.*signout.*`
   - `.*exit.*`

```
  ┌────────────────────────────────────────────────────────┐
  │ Target > Scope Settings                                │
  ├────────────────────────────────────────────────────────┤
  │ [x] Use advanced scope control                         │
  │                                                        │
  │ Include:                                               │
  │   - https://app.target.com:443                         │
  │                                                        │
  │ Exclude:                                               │
  │   - https://app.target.com/api/auth/logout             │
  │   - https://app.target.com/user/signout                │
  └────────────────────────────────────────────────────────┘
```

### 2.2 تنقية الـ HTTP History وتصفية الضجيج
1. اذهب إلى **Proxy > HTTP history**.
2. انقر على شريط الفلتر العلوي (Filter Bar).
3. فعّل الخيارات التالية:
   - [x] **Show only in-scope items** (إخفاء كل المواقع والخدمات الخارجية تماماً).
   - [x] **Hide items without responses** (إخفاء الطلبات المعلقة أو الفاشلة).
   - [ ] قم بإلغاء تحديد ملفات الميديا الثابتة إذا كنت تريد التركيز على الـ Endpoints (الغِ تحديد `Images`, `CSS`).

---

## 🚶 المرحلة 1: منهجية السير الميداني للتطبيق (App Walking with Multi-Roles)

هذه هي المرحلة التي تفصل بين الهواة والمحترفين. الهدف هو إطعام الـ **Site Map** في Burp بكل السيناريوهات الممكنة.

### 1.1 تحضير الحسابات المتعددة (Multi-Role Accounts)
قم بإنشاء حسابين على الأقل (أو 3 إذا أمكن):
1. **Account A (المهاجم / مستخدم عادي)**: يُستخدم لإرسال الهجمات والتلاعب بالمعرفات.
2. **Account B (الضحية / مستخدم عادي آخر)**: يُستخدم كهدف لفحص ثغرات IDOR والوصول للبيانات الخاصة.
3. **Admin / Enterprise Account** (إن وجد أو كان هناك اشتراك تجريبي مجاني): لفحص ثغرات BFLA وتصعيد الصلاحيات.

### 1.2 خطوات السير الميداني الشامل (Checklist)
تصفح التطبيق يدوياً عبر المتصفح المدمج في Burp مع إنجاز كل مما يلي:
- [ ] **عملية التسجيل والدخول بالكامل**: فحص كوكيز الجلسة والتوكنات (`Authorization: Bearer`).
- [ ] **إعدادات البروفايل**: تغيير الاسم، الصورة، البريد، وتغيير كلمة السر.
- [ ] **تحفيز رسائل الخطأ (Triggering Errors)**: أرسل بيانات فارغة، نصوصاً غير متوقعة، أرقاماً سالبة، رموزاً خاصة لمعرفة شكل رسالة الخطأ في الـ Backend.
- [ ] **وظائف التصدير والاستيراد (Export / Import)**: تحميل تقرير PDF، تصدير CSV، رفع صورة رمزية (أماكن ممتازة لـ SSRF و XXE و File Upload).
- [ ] **لوحات التحكم والإدارة والبحث**: جرب حقول البحث، الفلاتر المتقدمة، الترتيب (Sort by)، والتقسيم لصفحات (Pagination).
- [ ] **الترقية والاشتراك**: تجربة زر ترقية الحساب إلى مدفوع (حتى لو لم تدفع، اعترض الطلب لتسجيل الـ Endpoints).

---

## 🧩 المرحلة 2: ترسانة إضافات الاستطلاع داخل Burp (Must-Have Recon BApps)

قم بتثبيت هذه الإضافات من متجر **Extender > BApp Store** لتعمل كأجهزة استشعار تلقائية:

| الإضافة | دورها في الاستطلاع | لماذا هي ضرورية؟ |
|---|---|---|
| **GAP (Get All Params)** | استخراج كافة الباراميترات والروابط والكلمات من استجابات السيرفر. | توليد قائمة كلمات مخصصة 100% للهدف، وكشف باراميترات مخفية تم تمريرها في جافاسكريبت. |
| **Param Miner** | تخمين الترويسات الخفية (Unkeyed Headers) والمعاملات غير الموثقة في السيرفر. | اكتشاف ترويسات مثل `X-Forwarded-Host` و `X-Original-URL` وثغرات Web Cache Poisoning. |
| **JS Miner** | فحص ملفات الـ JS آلياً في الخلفية واستخراج الـ API Keys ونقاط النهاية وملفات الـ Source Maps. | توفر ساعات من فحص الجافاسكريبت اليدوي وتكتشف مفاتيح السحابة وتفريغ خرائط الكود. |
| **Logger++** | بديل متفوق لشريط HTTP History مع قدرات بحث وفلترة متقدمة جداً. | تتيح لك البحث عن كلمات مثل `password` أو `token` أو `Bearer` في جميع الطلبات والردود بنقرة واحدة. |
| **Autorize** | فحص تلقائي خامل لصلاحيات الوصول (BOLA / IDOR / BFLA). | أثناء تصفحك بحساب المسؤول، ترسل الأداة نفس الطلبات بكوكيز المستخدم العادي لتنبيهك عند حدوث تسريب. |
| **Source Mapper** | تجاوز سياسات CORS عند ربط ملفات الـ `.js.map`. | تتيح لك فتح كود الفرونت إند الأصلي في Chrome DevTools بدون تشويه. |

---

## 🌲 المرحلة 3: حيل واستخراج أسرار شجرة الموقع (Site Map Ninja Tricks)

بعد السير الميداني، انتقل إلى علامة التبويب **Target > Site map**:

### 3.1 استخراج جميع الروابط الحساسة والـ Endpoints
انقر بزر الفأرة الأيمن على نطاق الهدف في شجرة الموقع:
- **Engagement tools > Analyze target**:  
  تعرض لك تحليلاً بيانياً دقيقاً:
  - كم عدد الـ Dynamic URLs؟
  - كم عدد المعاملات (Parameters) وأنواعها (URL, Body, Cookie, JSON)؟
  - كم عدد النماذج ومسارات الـ File Upload؟
- **Engagement tools > Find references**:  
  إذا وجدت مساراً حساساً مثل `/api/v2/admin/delete_user` وتريد معرفة أين ذُكر هذا المسار داخل أكواد الموقع، هذه الميزة تبحث في كل الاستجابات لترشدك إلى الكود أو الصفحة التي تستخدمه.

### 3.2 فلترة شجرة الموقع بحسب نوع المحتوى (MIME Types)
من شريط الفلتر أعلى الـ Site Map:
- **لعرض ملفات الجافاسكريبت فقط**: حدد `Script` فقط.
- **لعرض واجهات الـ REST API**: حدد `JSON` و `XML`.
- **لعرض المسارات المحمية**: حدد الردود التي تملك Status Codes: `401 Unauthorized` و `403 Forbidden`. (هذه المسارات هي أفضل أهداف تجاوز الصلاحيات عبر ترويسات `X-Original-URL` أو تبديل الـ Verbs).

---

## ⚖️ المرحلة 4: تقنية المقارنة بين الشجرتين (Compare Site Maps)

تعتبر ميزة **Compare site maps** من أسرار صائدي الثغرات الكبار لاكتشاف ثغرات **BFLA** و **IDOR** في دقائق:

```mermaid
sequenceDiagram
    autonumber
    actor Hunter as الباحث الأمني
    participant Burp as Burp Suite
    participant Admin as حساب المسؤول (Role A)
    participant User as حساب مستخدم عادي (Role B)

    Hunter->>Burp: تصفح التطبيق بحساب المسؤول (بناء Site Map 1)
    Hunter->>Burp: حفظ Site Map 1 كمرجع أساسي
    Hunter->>Burp: تصفح التطبيق بحساب المستخدم العادي (بناء Site Map 2)
    Hunter->>Burp: تشغيل Engagement Tools -> Compare Site Maps
    Burp-->>Hunter: تقرير الفروقات: المسارات التي استجاب فيها السيرفر بـ 200 للمستخدم العادي!
```

### خطوات تنفيذ المقارنة:
1. تصفح جميع وظائف لوحة التحكم والعمليات الحساسة باستخدام **الحساب ذو الصلاحيات العالية (Admin)**.
2. انقر بزر الفأرة الأيمن على الهدف في الـ Site map واختر **Engagement tools > Compare site maps**.
3. اختر مقارنة الشجرة الحالية مع جلسة جديدة بكوكيز **المستخدم العادي (Low Privilege)**.
4. يحلل Burp كل رابط من روابط الإدارة ويرسل طلباً موازياً باستخدام كوكيز المستخدم العادي:
   - **اللون الأخضر / تطابق الرد**: يعني أن المستخدم العادي وصل لنفس النتيجة = **ثغرة BFLA أو IDOR مؤكدة!**
   - **اللون الأحمر / 403 Forbidden**: تعني أن الصلاحيات مفروضة بشكل صحيح.

---

## ⚡ المرحلة 5: صيد المعاملات غير المرئية عبر Param Miner

تطبيقات الويب تعتمد على خوادم وسيطة (Proxies, CDNs, Load Balancers, Frameworks) تستجيب لترويسات غير مرئية في واجهة المستخدم.

### 5.1 فحص ترويسات البروكسي (Unkeyed Headers)
1. في الـ Proxy History أو Repeater، انقر بالزر الأيمن على أي طلب مهم (مثل الصفحة الرئيسية أو صفحة تسجيل الدخول).
2. اختر **Extensions > Param Miner > Guess params > Guess headers**.
3. اترك الإعدادات الافتراضية واضغط **OK**.
4. راقب تبويب **Extender > Extensions > Param Miner > Output**:
   - إذا ظهرت ترويسات مثل:
     - `X-Forwarded-Host`
     - `X-Original-URL`
     - `X-Rewrite-URL`
     - `X-Host`
     - `Fastly-Debug`
   - فهذا يفتح الباب فوراً لـ:
     - [[02-edge-and-infrastructure/02-web-cache-poisoning|تسميم الكاش (Web Cache Poisoning)]]
     - [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم استعادة كلمة المرور]]
     - [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|تجاوز مسارات الإدارة عبر ترويسات المسار الأصلية]]

### 5.2 فحص معاملات الـ GET و JSON غير الموثقة
1. انقر بالزر الأيمن على طلب POST للـ API.
2. اختر **Extensions > Param Miner > Guess params > Guess JSON parameter**.
3. تفحص الأداة مئات الكلمات في حزمة واحدة وتخبرك إذا تغير سلوك السيرفر (مثل اكتشاف معامل `role` أو `admin` أو `balance`).

---

## 🔄 المرحلة 6: استخدام Auto-Repeater و Match & Replace للتجربة المستمرة

أثناء تصفحك العادي، يمكنك جعل Burp يحقن اختبارات أمنية تلقائياً في كل طلب ترسله:

### إعداد قاعدة Match and Replace لتخطي فلاتر الـ IP:
1. انتقل إلى **Proxy > Proxy settings > Match and replace**.
2. انقر **Add** وأنشئ القاعدة التالية:
   - **Rule type**: `Request header`
   - **Match**: `^User-Agent:.*`
   - **Replace**: `User-Agent: Mozilla/5.0 ...\r\nX-Forwarded-For: 127.0.0.1\r\nX-Real-IP: 127.0.0.1`
3. هذا يجعل جميع طلبات التصفح تحمل ترويسات الـ Localhost تلقائياً لاختبار ثغرات تجاوز حظر الـ IP أو تصعيد الصلاحيات الداخلية.

---

## 🎯 ملخص سير عمل Burp Suite اليومي (Cheat Sheet)

```
1. ضبط Scope الهدف الفردي بدقة وإخفاء النطاقات الخارجية.
2. السير الميداني للتطبيق (App Walking) بحسابين مختلفين وتسجيل كافة العمليات.
3. مراجعة نتائج إضافة JS Miner لتفريغ Source Maps واكتشاف الـ API Keys.
4. مراجعة نتائج إضافة GAP وتصدير قائمة الـ Endpoints والمعاملات المكتشفة.
5. تشغيل Compare Site Maps لكشف ثغرات BFLA فوراً.
6. تشغيل Param Miner على الروابط الرئيسية لاكتشاف Unkeyed Headers.
7. نقل الروابط المثيرة للاهتمام إلى Repeater و Intruder للبدء في الهجوم الموجه.
```

---

## 🔗 روابط هامة للمتابعة
- للانتقال إلى فحص الثغرات ذات الصلة:
  - [[04-authorization-and-access-control/01-idor-and-bola/path-and-numeric-id-tampering|📖 فحص ثغرات IDOR و BOLA]]
  - [[04-authorization-and-access-control/02-bfla-broken-function-level/admin-endpoint-access|📖 فحص ثغرات BFLA وتجاوز صلاحيات الإدارة]]
  - [[06-api-and-modern-web/01-rest-api/mass-assignment-json-injection|📖 فحص ثغرات Mass Assignment في الـ APIs]]
  - [[00-MASTER-CHECKLIST|⚡ العودة لقائمة الفحص السريعة الموحدة]]

