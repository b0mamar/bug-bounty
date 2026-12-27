# DOM-based Vulnerabilities — Brief for Bug Bounty

## 🧠 الفكرة الأساسية
DOM XSS يحدث عندما تأخذ JavaScript بيانات من **Source** (مثل `location.search`، `location.hash`، `document.cookie`، `event.data`) وتضعها في **Sink** خطير (مثل `innerHTML`، `document.write`، `location.href`، `eval`) دون تنقية مناسبة. الفرق عن Reflected/Stored أن الخادم لا يرى البيانات؛ كل شيء يحدث في المتصفح.

**السلسلة**: Source → تدفق البيانات → Validation → Sink → التأثير.

---

## 🔍 الأنواع الرئيسية وعلامات الاكتشاف

**1. Web Message XSS**
- **ابحث عن**: `window.addEventListener('message', ...)` و `e.data`.
- **اختبر**: هل يتم التحقق من `event.origin`؟ هل تصل `e.data` إلى `innerHTML` أو `location.href` أو `eval`؟
- **مثال**: `<iframe onload="this.contentWindow.postMessage('<img src=1 onerror=alert(1)>','*')">`

**2. JavaScript URL Injection (عبر Web Message أو رابط)**
- **ابحث عن**: `location.href = e.data` مع فلترة نصية مثل `indexOf('http:')`.
- **اختبر**: هل يمكن استخدام `javascript:print()//http:` لتجاوز الفلتر؟
- **الدرس**: الفلترة النصية للـ URL غير كافية.

**3. JSON.parse + Sink**
- **ابحث عن**: `JSON.parse(e.data)` ثم استخدام خصائص مثل `d.url` في `iframe.src` أو `location`.
- **اختبر**: هل يمكن إرسال JSON صالح يصل إلى Sink خطير؟
- **تذكّر**: `JSON.parse` لا ينظف البيانات.

**4. DOM-based Open Redirect**
- **ابحث عن**: معاملات `url`, `redirect`, `next`, `returnUrl` تُستخدم في `location.href`.
- **اختبر**: هل يمكن توجيه المستخدم إلى نطاق خارجي؟
- **الأثر**: تصيد، سرقة بيانات اعتماد (إذا كان هناك أثر إضافي).

**5. Cookie Manipulation**
- **ابحث عن**: `document.cookie` تُستخدم لاحقًا في Sink (مثل `innerHTML`).
- **اختبر**: هل يمكن تخزين قيمة ضارة في Cookie عبر رابط، ثم تحميل صفحة تستخدمها؟
- **مثال**: حقن `'><script>print()</script>` في قيمة تُخزن في `lastViewedProduct`.

**6. DOM Clobbering**
- **ابحث عن**: `window.someVar || default` أو `window.config` في JavaScript.
- **اختبر**: هل يمكنك إنشاء عنصر HTML بـ `id` أو `name` يغير قيمة المتغير العام؟
- **مثال**: `<a id=defaultAvatar><a id=defaultAvatar name=avatar href="cid:&quot;onerror=alert(1)//">`
- **تذكّر**: DOM Clobbering ليس XSS تلقائيًا؛ يحتاج Gadget لاحق.

**7. Attribute Clobbering (تجاوز HTML Filter)**
- **ابحث عن**: منقّي HTML يعتمد على خاصية `attributes`.
- **اختبر**: هل يمكنك حقن `<input id=attributes>` للتلاعب بآلية الفحص؟
- **مثال**: `<form id=x tabindex=0 onfocus=print()><input id=attributes>`

**8. document.write + مدخلات**
- **ابحث عن**: `document.write(location.search)`.
- **اختبر**: هل يمكن كسر سياق HTML وإدخال عنصر جديد؟
- **مثال**: `"></select><img src=1 onerror=alert(1)>`

**9. Custom-tag XSS**
- **ابحث عن**: وسوم مخصصة مسموحة، مع `onfocus` و `tabindex`.
- **اختبر**: `<custom-tag id=x tabindex=0 onfocus=alert(1)>` ثم زيارة `#x`.

**10. Stored DOM XSS**
- **ابحث عن**: بيانات مخزنة (تعليقات، ملف شخصي) تُقرأ وتوضع في Sink.
- **اختبر**: هل يمكن حقن حمولة تُنفذ عند عرض الصفحة لاحقًا؟

---

## 🧭 منهجية سريعة في البug Bounty

1. **اكتشف Sources**: افحص JavaScript وDevTools بحثًا عن `location`, `document.cookie`, `postMessage`, `event.data`.
2. **اكتشف Sinks**: ابحث عن `innerHTML`, `document.write`, `location.href`, `eval`, `element.src`.
3. **تتبع التدفق**: هل تصل البيانات من Source إلى Sink دون تنقية كافية؟
4. **اختبر التحقق**: هل يوجد `origin` check، أو `indexOf`، أو منقّي HTML؟ هل يمكن تجاوزه؟
5. **أثبت التأثير**: استخدم `alert(1)` أو `print()` فقط. لا تجمع بيانات حقيقية.
6. **قيّم الأثر**: هل يحتاج تفاعل الضحية؟ هل يؤثر على نفس النطاق؟ هل يمكن استهداف مستخدم آخر؟

---

## ⚠️ نقاط مهمة
- `innerHTML` لا ينفذ `<script>`، لكنه ينفذ `<img onerror>`.
- `JSON.parse` ليس تنقية.
- الفلترة النصية للـ URL (`indexOf('http:')`) قابلة للتجاوز.
- DOM Clobbering يحتاج Gadget لاحقًا.
- Attribute Clobbering يتجاوز منقّيات HTML التي تعتمد على `attributes`.
- اختبر دائمًا في **Chrome** إذا كان المختبر يتطلب ذلك.

---

## ✅ Checklist سريعة
- [ ] هل وجدت Source يتحكم به المستخدم؟
- [ ] هل تتبعته حتى Sink خطير؟
- [ ] هل هناك Validation؟ هل يمكن تجاوزها؟
- [ ] هل أثبتت التنفيذ (alert/print)؟
- [ ] هل حددت نوع الثغرة (Reflected/Stored/DOM)؟
- [ ] هل وثقت الخطوات والمتصفح والإصدار؟
- [ ] هل تجنبت جمع بيانات حقيقية؟

**القاعدة الذهبية**: ابحث عن **تدفق البيانات**، وليس مجرد وجود `innerHTML` أو `location.href`.

---

## ✅ حد التوقف وإثبات الضرر للتقرير (Safe PoC & When to Stop)

* **متى تتوقف فوراً (Stop Condition):**
  * توقف بمجرد إثبات وصول مدخلات غير موثوقة إلى DOM sink غير آمن داخل متصفحك وحسابك الاختباري فقط (دون سرقة بيانات أو التلاعب بجلسات).
* **أقل دليل مطلوب لقبول التقرير (Minimal Proof for Triage):**
  * تحديد الـ Source والـ Sink واسم ملف JS ورقم السطر إن أمكن.
  * خطوات إعادة الإنتاج الدقيقة ولقطة شاشة تُظهر الأثر غير الضار.
* **ملاحظة لإغلاق التقرير (Impact & Fix):**
  * اقترح استبدال Sinks غير الآمنة ببدائل نصية آمنة (مثل `textContent`)، والتحقق من أصل `postMessage`، وتطبيق CSP صارمة.
