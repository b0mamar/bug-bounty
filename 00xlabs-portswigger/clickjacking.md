# Clickjacking — Practical Notes (PortSwigger + Real Bug Bounty)

Study reference

Arabic

هذه مذكرة أولية تجمع المفاهيم والحالات التي درستها حتى الآن، مع منهجية عملية لاختبار Clickjacking في برامج Bug Bounty.

## 1. ما هو Clickjacking؟

Clickjacking أو UI Redressing هو هجوم يجعل الضحية تضغط على عنصر في صفحة المهاجم، بينما النقرة تصل فعلياً إلى عنصر حساس في موقع آخر داخل `iframe`.

مثلاً:

- الضحية تعتقد أنها تضغط على زر عادي.
- خلف الزر توجد صفحة حقيقية من موقع مستهدف.
- المهاجم يضبط موضع العناصر بحيث تتطابق النقرة مع زر حساس.
- المتصفح يرسل النقرة إلى الموقع الحقيقي باستخدام جلسة الضحية.

### الفكرة الأساسية

```
<iframe src="https://target.example/account"></iframe>
<div>Click me!</div>
```

نستخدم CSS للتحكم في ترتيب وموضع العناصر.

```
iframe {
    position: relative;
    opacity: 0.1;
    z-index: 2;
}

div {
    position: absolute;
    top: 300px;
    left: 60px;
    z-index: 1;
}
```

- `iframe`: يعرض الموقع الحقيقي.
- `opacity`: يجعل الإطار شفافاً.
- `z-index`: يتحكم في ترتيب الطبقات.
- `top` و`left`: يحددان مكان النص الوهمي.
- `position`: يتحكم في طريقة تحديد الموقع.

أثناء الاختبار استخدم `opacity: 0.1` لرؤية الصفحة، ثم استخدم `0.0001` في الاستغلال النهائي.

## 2. الحالات الأساسية التي يجب معرفتها

### Case 1 — Basic Clickjacking

**الفكرة:** خداع المستخدم للضغط على زر حساس، مثل حذف الحساب.

مثال:

```
<style>
iframe {
    position: relative;
    width: 500px;
    height: 700px;
    opacity: 0.1;
    z-index: 2;
}

div {
    position: absolute;
    top: 300px;
    left: 60px;
    z-index: 1;
}
</style>

<div>Test me</div>

<iframe src="https://target.example/my-account"></iframe>
```

**ما تتعلمه:**

- وضع الموقع الحقيقي داخل iframe.
- محاذاة العنصر الوهمي مع الزر الحقيقي.
- اختبار المؤشر قبل إرسال الاستغلال.

**أمثلة التأثير:**

- تغيير إعدادات الحساب.
- حذف الحساب.
- تنفيذ إجراء حساس.

### Case 2 — Clickjacking against CSRF-protected actions

**المشكلة:** الموقع يستخدم CSRF token لحماية النموذج.

**لماذا قد ينجح Clickjacking؟**

لأننا لا نرسل طلباً مزوراً من موقع المهاجم. نحن نعرض الصفحة الحقيقية داخل iframe، والضحية مسجلة الدخول بالفعل.

وبالتالي، قد يحتوي النموذج على CSRF token صالح لجلسة الضحية.

تذكّر:

| CSRF                                        | Clickjacking                                     |
| ------------------------------------------- | ------------------------------------------------ |
| يخدع المتصفح لإرسال طلب مزور                | يخدع المستخدم للضغط على عنصر حقيقي               |
| يعتمد على قبول الطلب دون تحقق كافٍ من مصدره | يعتمد على إمكانية تضمين الصفحة والتلاعب بالواجهة |
| قد يمنعه CSRF token                         | قد لا يمنعه CSRF token وحده                      |

**ملاحظة:** وجود CSRF token لا يعني تلقائياً أن Clickjacking ممكن؛ يجب أن تكون الصفحة قابلة للتضمين وأن تسمح ظروف المتصفح بإرسال الجلسة.

### Case 3 — Clickjacking with URL parameters

**الفكرة:** بعض الصفحات تسمح بملء النموذج من خلال معاملات URL.

مثال:

```
<iframe src="https://target.example/my-account?email=unique@example.net"></iframe>
```

عندما تُحمّل الصفحة، قد يظهر البريد داخل نموذج تغيير البريد.

**ما يجب اختباره:**

- هل يتم ملء النموذج تلقائياً؟
- هل الزر الحساس موجود؟
- هل يتطلب الأمر نقرة واحدة؟
- هل قيمة البريد فريدة وغير مسجلة؟

**الدرس:** معاملات URL قد تجعل هجوم Clickjacking أكثر تأثيراً لأنها تهيئ الإجراء مسبقاً.

### Case 4 — Frame Buster Script

**المشكلة:** الموقع يستخدم JavaScript لمنع عرضه داخل iframe.

مثال توضيحي:

```
if (window.top !== window.self) {
    window.top.location = window.self.location;
}
```

هذا يسمى Frame Busting.

**في مختبر PortSwigger:**

```
<iframe sandbox="allow-forms"
        src="https://target.example/my-account">
</iframe>
```

لماذا يعمل في المختبر؟

- `sandbox` يفرض قيوداً على الإطار.
- عدم إضافة `allow-scripts` يمنع JavaScript داخل الإطار من التنفيذ.
- `allow-forms` يسمح بإرسال النماذج.

**مهم:** هذا تجاوز خاص بظروف المختبر، وليس حلاً عاماً لكل وسائل الحماية. بعض المواقع تستخدم CSP أو سياسات أخرى لا يمكن تجاوزها بهذه الطريقة.

### Case 5 — Clickjacking + DOM-based XSS

**الفكرة:** ندمج Clickjacking مع DOM XSS يتم تشغيله بعد إجراء المستخدم.

مثال من المختبر:

```
<img src=1 onerror=print()>
```

يتم تمرير قيمة خبيثة إلى معامل URL:

```
/feedback?name=<img src=1 onerror=print()>&email=test@example.net&subject=test&message=test#feedbackResult
```

**تسلسل الهجوم:**

1. المهاجم يجهز رابطاً يحتوي على قيمة خبيثة.
2. صفحة Feedback تعالج القيمة في DOM بطريقة غير آمنة.
3. يظهر زر Submit feedback.
4. المهاجم يضع نصاً وهمياً فوق الزر.
5. الضحية تضغط.
6. يتم تشغيل `print()`.

**ما يجب إثباته:**

- هل توجد DOM XSS بالفعل؟
- هل يتم تنفيذها في سياق الصفحة المستهدفة؟
- هل يمكن تشغيلها من خلال نقرة الضحية؟
- هل يمكن دمجها مع Clickjacking؟

### Case 6 — Multistep Clickjacking

**الفكرة:** الهجوم يحتاج إلى نقرتين أو أكثر.

مثال المختبر:

1. النقرة الأولى: Delete account.
2. تظهر صفحة التأكيد.
3. النقرة الثانية: Yes.
4. يتم حذف الحساب.

نستخدم عنصرين منفصلين:

```
<div class="firstClick">Test me first</div>
<div class="secondClick">Test me next</div>
```

CSS:

```
.firstClick, .secondClick {
    position: absolute;
    top: 330px;
    left: 50px;
    z-index: 1;
}

.secondClick {
    top: 285px;
    left: 225px;
}
```

**الدرس المهم:** يجب أن تختبر موضع العنصر الأول، ثم تفعّل الانتقال إلى صفحة التأكيد، وبعدها تختبر موضع العنصر الثاني.

## 3. وسائل الحماية التي يجب فحصها

هذه من أهم النقاط في Bug Bounty.

| الحماية                       | وظيفتها                                            |
| ----------------------------- | -------------------------------------------------- |
| `X-Frame-Options: DENY`       | يمنع تضمين الصفحة داخل iframe                      |
| `X-Frame-Options: SAMEORIGIN` | يسمح بالتضمين من نفس الأصل فقط                     |
| `CSP frame-ancestors`         | يحدد المواقع المسموح لها بتضمين الصفحة             |
| Frame Busting                 | JavaScript يحاول منع التضمين                       |
| `SameSite` Cookies            | يتحكم في إرسال Cookies ضمن سياقات المواقع المختلفة |
| CSRF Token                    | يحمي العمليات الحساسة من طلبات CSRF                |

### مثال على CSP

```
Content-Security-Policy: frame-ancestors 'none'
```

هذا يمنع تضمين الصفحة داخل أي iframe.

ومثال آخر:

```
Content-Security-Policy: frame-ancestors 'self'
```

يسمح بالتضمين من نفس الأصل فقط.

**نقطة مهمة:** `frame-ancestors` هو الدفاع الأساسي المخصص للتحكم في الجهات التي تستطيع تضمين الصفحة.

## 4. منهجية اختبار Clickjacking في Bug Bounty

اتبع هذه الخطوات عند اختبار موقع داخل النطاق المسموح.

## Clickjacking checklist

**التقدم**

0/9

تأكد أن صفحة الحساب أو العملية الحساسة داخل Scope.

افحص Response Headers بحثاً عن X-Frame-Options.

افحص CSP وابحث عن frame-ancestors.

اختبر إمكانية تضمين الصفحة داخل iframe من أصل مختلف.

حدد العمليات الحساسة المتاحة للمستخدم.

تحقق من إمكانية تهيئة النموذج عبر URL parameters.

اختبر ما إذا كانت النقرة تصل إلى الزر الحقيقي.

تحقق من متطلبات تسجيل الدخول وSameSite Cookies.

وثّق التأثير دون حذف حسابات أو إحداث ضرر حقيقي.

إعادة تعيين القائمة

### فحص Headers باستخدام curl

```
curl -I https://target.example/account
```

ابحث عن:

```
X-Frame-Options:
Content-Security-Policy:
Set-Cookie:
```

ثم افحص قيمة `frame-ancestors` في CSP، إن وجدت.

## 5. متى تكون الثغرة ذات تأثير حقيقي؟

ليس كل موقع يسمح بتضمينه يحتوي على ثغرة Clickjacking مؤثرة.

| الحالة                        | التقييم                   |
| ----------------------------- | ------------------------- |
| تضمين صفحة عامة فقط           | غالباً لا يوجد تأثير أمني |
| تضمين صفحة تتطلب تسجيل الدخول | تحتاج اختباراً إضافياً    |
| تنفيذ إجراء غير حساس          | تأثير محدود               |
| تغيير بريد الحساب             | تأثير مهم حسب السياق      |
| حذف الحساب                    | تأثير مرتفع               |
| تغيير إعدادات الأمان          | قد يكون تأثيراً مرتفعاً   |
| دمج Clickjacking مع XSS       | قد يرفع التأثير بشكل كبير |

لا تحدد Severity بناءً على اسم الثغرة وحده؛ قيّم التأثير الفعلي ومتطلبات استغلالها.

## 6. أخطاء شائعة أثناء المختبرات

1. وضع `top` و`left` دون التأكد من موضع الزر.
2. استخدام `opacity: 0.0001` قبل اختبار المحاذاة.
3. الاعتماد على Firefox رغم أن المختبر يحدد Chrome للضحية.
4. عدم التمييز بين تحميل صفحة Exploit وبين تنفيذ النقرة.
5. استخدام بريد إلكتروني مسجل مسبقاً.
6. نسيان أن صفحة التأكيد تحتاج إلى محاذاة مستقلة.
7. افتراض أن CSRF token يمنع Clickjacking دائماً.
8. افتراض أن Frame Buster هو وسيلة الحماية الوحيدة.

## 7. ماذا تكتب في تقرير Bug Bounty؟

# Clickjacking Vulnerability in [Target Page]

## Summary

The application allows a sensitive authenticated page to be embedded in a cross-origin iframe, enabling an attacker to trick authenticated users into interacting with sensitive account functionality.

## Affected Endpoint

`https://target.example/account`

## Preconditions

- The victim must be authenticated.
- The affected page must be frameable by the attacker's origin.
- The victim must interact with the deceptive page.

## Steps to Reproduce

1. Create a proof-of-concept page on an attacker-controlled origin.
2. Embed the affected target page inside an iframe.
3. Align a decoy element with the sensitive control.
4. Open the proof of concept in a test browser with an authorized test account.
5. Verify that the intended action is triggered.

## Security Impact

An attacker may trick authenticated users into performing unintended account actions, depending on the functionality exposed by the affected page.

## Evidence

- Screenshot of the aligned interface.
- Relevant response headers.
- Video or screenshots demonstrating the impact with a test account.

## Remediation

- Set an appropriate Content-Security-Policy `frame-ancestors` directive.
- Use `X-Frame-Options` as a legacy fallback where appropriate.
- Require appropriate server-side authorization and confirmation for sensitive operations.

## 8. أهم الفروقات التي يجب أن تحفظها

| المصطلح           | تذكّر                                          |
| ----------------- | ---------------------------------------------- |
| Clickjacking      | خداع المستخدم للنقر                            |
| UI Redressing     | إعادة ترتيب واجهة المستخدم لخداعه              |
| iframe            | عرض موقع داخل صفحة أخرى                        |
| Frame Busting     | JavaScript يحاول منع التضمين                   |
| `sandbox`         | تقييد قدرات محتوى iframe                       |
| DOM XSS           | تنفيذ JavaScript نتيجة معالجة غير آمنة للـ DOM |
| Multistep         | خداع المستخدم لتنفيذ عدة نقرات                 |
| `frame-ancestors` | تحديد من يستطيع تضمين الصفحة                   |

## 9. خلاصة عملية

عندما تواجه موقعاً في Bug Bounty، لا تبدأ بكتابة Payload مباشرة.

ابدأ بثلاثة أسئلة:

1. هل يمكن تضمين الصفحة الحساسة داخل iframe من أصل خارجي؟
2. هل الصفحة تحتوي على إجراء مهم يستطيع المستخدم تنفيذه؟
3. هل يمكن خداع المستخدم لتنفيذ هذا الإجراء دون أن يدرك ذلك؟

إذا كانت الإجابة نعم، ابدأ باختبار محاذاة بسيط بحساب تجريبي، ثم وثّق التأثير.

**قاعدة ذهبية:** قابلية التضمين وحدها ليست ثغرة كافية. يجب إثبات أن المهاجم يستطيع خداع المستخدم لتنفيذ إجراء له تأثير أمني حقيقي.

*هذه مذكرة تأسيسية للحالات التي تناولناها حتى الآن. بعد إنهاء بقية مختبرات Clickjacking، يمكننا إضافة أي حالات جديدة إليها دون تكرار المحتوى.*

---

## ✅ حد التوقف وإثبات الضرر للتقرير (Safe PoC & When to Stop)

* **متى تتوقف فوراً (Stop Condition):**
  * اختبر تضمين الصفحة في إطار (Frame) مع **حسابك الاختباري فقط** وفي إجراء قابل للتراجع.
  * تذكّر أن غياب ترويسات `X-Frame-Options` / `frame-ancestors` وحده غالباً غير كافٍ ما لم يُثبت وجود إجراء حساس داخل الصفحة.
* **أقل دليل مطلوب لقبول التقرير (Minimal Proof for Triage):**
  * الترويسات المفقودة في استجابة HTTP للصفحة الحساسة.
  * دليل بصري واضح يُظهر تحميل الصفحة الحساسة فعلياً داخل إطار مع إثبات عدم وجود حماية JS فعالة.
* **ملاحظة لإغلاق التقرير (Impact & Fix):**
  * اقترح إضافة `Content-Security-Policy: frame-ancestors 'self'` (أو `'none'`) مع `X-Frame-Options: DENY/SAMEORIGIN`.
