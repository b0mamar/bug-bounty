سأقدم لك ملاحظة منظمة عن مختبرات **OAuth 2.0 Authentication** في PortSwigger (6 مختبرات)، مصنفة حسب **جوهر الخلل الأمني وآلية تجاوز الحماية**، مع شرح مبسط لكل حالة حتى تتمكن من مراجعتها بسرعة وفهم المنطق وراء كل مختبر.

---

### 📝 ملاحظاتك الكاملة عن مختبرات OAuth 2.0 في PortSwigger

**1. Authentication bypass via OAuth implicit flow (تجاوز المصادقة عبر Implicit Flow)**
* **الجوهر**: التطبيق يعتمد في `Implicit Flow` على البيانات التي يرسلها **المتصفح (العميل)** مباشرة إلى نقطة نهاية `POST /authenticate` (مثل `email` و`username` و`token`) دون أن يتحقق الخادم من أن `email` يطابق فعلاً التوكن الصادر من مزود OAuth.
* **المفهوم الأساسي**: عندما يصدق الخادم حقلاً يتحكم فيه المستخدم (مثل البريد الإلكتروني) بجانب `access_token` صالح لحساب آخر، يمكن استبدال البريد الإلكتروني ببريد الضحية للدخول إلى حسابه.
* **الدرس الدفاعي**: يجب على الخادم استخراج هوية المستخدم مباشرة من مزود OAuth باستخدام التوكن الموثق (أو `id_token` الموقّع)، وليس من حقول يرسلها العميل.

**2. Forced OAuth profile linking (ربط حساب OAuth قسرياً — OAuth CSRF)**
* **الجوهر**: ميزة "ربط حساب السوشيال ميديا" لا تستخدم معامل `state` عشوائي ومرتبط بجلسة المستخدم للحماية من CSRF.
* **المفهوم الأساسي**: يبدأ المهاجم عملية الربط بحسابه، يوقف الطلب قبل إكمال `callback` الذي يحمل `code`، ثم يجعل الضحية يزور رابط `callback` الخاص به، مما يربط حساب الضحية بحساب المهاجم.
* **الدرس الدفاعي**: فرض معامل `state` عشوائي، فريد، قصير العمر، ومرتبط بالجلسة عند بدء وإكمال كل تدفق OAuth.

**3. OAuth account hijacking via redirect_uri (الاستيلاء على الحساب عبر `redirect_uri`)**
* **الجوهر**: مزود OAuth لا يتحقق بشكل صارم من تطابق معامل `redirect_uri` مع قائمة العناوين المسجلة مسبقاً (Allowlist).
* **المفهوم الأساسي**: بتغيير `redirect_uri` إلى نطاق خارجي يتحكم فيه المهاجم، يُرسل `authorization code` أو `access_token` الخاص بالضحية إلى ذلك النطاق، ويمكن استخدامه لإكمال تسجيل الدخول كالضحية.
* **الدرس الدفاعي**: مطابقة `redirect_uri` مطابقة حرفية كاملة (Exact match) مع العناوين المسجلة لدى مزود OAuth دون قبول Wildcards أو نطاقات غير معروفة.

**4. Stealing OAuth access tokens via an open redirect (سرقة التوكن عبر Open Redirect)**
* **الجوهر**: مزود OAuth يتحقق من `redirect_uri` بشكل صحيح، لكن تطبيق العميل نفسه يحتوي على ثغرة **Open Redirect** (أو يقبل التلاعب بالمسار مثل `../` داخل النطاق المسموح).
* **المفهوم الأساسي**: حتى مع قائمة سماح صارمة لـ `redirect_uri`، يمكن تمرير مسار يحتوي على إعادة توجيه مفتوحة على النطاق الموثوق لإيصال التوكن أو `code` (خاصة عند وجوده في URL fragment `#access_token=...`) إلى صفحة خارجية.
* **الدرس الدفاعي**: منع Path Traversal في `redirect_uri`، وإغلاق ثغرات Open Redirect على النطاقات الموثوقة، وتفضيل `Authorization Code Flow` مع `PKCE` بدلاً من `Implicit Flow`.

**5. SSRF via OpenID dynamic client registration (SSRF عبر تسجيل عميل OpenID ديناميكي)**
* **الجوهر**: في OpenID Connect، إذا كان مسار التسجيل الديناميكي (`/reg`) مفعلاً ويسمح بتحديد حقول تحتوي على روابط (مثل `logo_uri`)، فقد يقوم الخادم بجلب تلك الروابط من جانب الخادم دون قيود.
* **المفهوم الأساسي**: هذه الثغرة تقع في **خادم مزود الهوية نفسه (OAuth/OIDC provider)** حيث يتحول حقل بيانات العميل (`logo_uri`) إلى مدخل لـ SSRF.
* **الدرس الدفاعي**: تقييد أو تعطيل Dynamic Client Registration عند عدم الحاجة، وتطبيق قوائم سماح صارمة وحظر العناوين الداخلية/Metadata على أي جلب خارجي للروابط.

**6. Stealing OAuth access tokens via a proxy page (سرقة التوكن عبر صفحة وسيطة و`postMessage`)**
* **الجوهر**: عندما لا تتوفر ثغرة Open Redirect مباشرة، قد توجد صفحة أخرى على النطاق المسموح (مثل صفحة تعليقات أو أداة مشاركة) تتواصل مع النافذة الأصلية أو `iframe` عبر `window.postMessage` دون التحقق من `event.origin` أو تستخدم `targetOrigin` عام (`'*'`).
* **المفهوم الأساسي**: الجمع بين `redirect_uri` يشير إلى تلك الصفحة (باستخدام Path Traversal مثلاً) مع سلوك `postMessage` غير الآمن قد يسرب `location.href` (وبداخله `#access_token=...`) إلى صفحة خارجية.
* **الدرس الدفاعي**: فرض مطابقة دقيقة لـ `redirect_uri`، وتحديد `targetOrigin` بدقة في `postMessage` (تجنب `'*'`)، والتحقق دائماً من `event.origin` قبل قراءة أو إرسال بيانات حساسة.

---

### 💡 ملخص سريع لمختبرات OAuth 2.0

| المختبر | مكان الخلل | الفكرة الأساسية |
| :--- | :--- | :--- |
| **1. Implicit flow bypass** | تطبيق العميل (`POST /authenticate`) | الثقة بالبريد المرسل من المتصفح دون ربطه بالتوكن |
| **2. Forced profile linking** | تطبيق العميل (`callback`) | غياب أو ضعف معامل `state` (OAuth CSRF) |
| **3. Hijacking via `redirect_uri`** | مزود OAuth | غياب المطابقة الحرفية لقائمة `redirect_uri` |
| **4. Token theft via Open Redirect** | تطبيق العميل + مزود OAuth | استغلال Open Redirect أو `../` مع قائمة سماح |
| **5. SSRF via dynamic registration** | مزود OpenID (`/reg`) | جلب رابط `logo_uri` من الخادم دون تحقق |
| **6. Token theft via proxy page** | صفحة داخل النطاق المسموح | تسريب `fragment`/URL عبر `postMessage` غير آمن |

---

### 🔗 مراجع مرتبطة في المستودع
* [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|🌐 ثغرات OAuth والتلاعب بـ State و Redirect URI]]
* [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-sso-full-guide|📘 الدليل العملي لصيد ثغرات OAuth و SSO]]

---

## ✅ حد التوقف وإثبات الضرر للتقرير (Safe PoC & When to Stop)

* **متى تتوقف فوراً (Stop Condition):**
  * اختبر جميع تدفقات OAuth/OIDC على **حساباتك الاختبارية فقط** (مهاجم اختباري + ضحية اختباري تملكهما أنت).
  * توقف فور إثبات قبول `redirect_uri` غير موثوق، أو قبول `callback` بدون `state` صحيح، أو قبول بيانات هوية معدّلة لحسابك الاختباري، أو استلام تفاعل DNS/HTTP غير ضار (في حالة SSRF).
  * **لا** تستخدم أي `code` أو `access_token` أو `id_token` يعود لمستخدم حقيقي، ولا تحفظ توكنات حية داخل التقرير أو Git.
* **أقل دليل مطلوب لقبول التقرير (Minimal Proof for Triage):**
  * خطوات إعادة الإنتاج الدقيقة من بدء التدفق حتى نقطة الخلل (مع تحديد ما إذا كان `Implicit Flow` أو `Authorization Code Flow`).
  * طلبات واستجابات HTTP (مع **طمس** `client_secret` و`code` و`access_token` و`id_token` والكوكيز).
  * لقطة شاشة أو سجل OAST يوضح الأثر على حسابك الاختباري فقط.
* **ملاحظة لإغلاق التقرير (Impact & Fix):**
  * وضّح هل الأثر هو **Account Takeover** أم **Forced Account Linking (CSRF)** أم **SSRF**.
  * اقترح استخدام `Authorization Code Flow` مع `PKCE`، والمطابقة الحرفية لـ `redirect_uri`، وتطبيق `state` مرتبط بالجلسة، والتحقق من هوية المستخدم على الخادم مباشرة من المزود الموثق.
