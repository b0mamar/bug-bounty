بناءً على ملاحظتك السابقة والقائمة الكاملة لمختبرات PortSwigger العشرة، إليك مذكرة مراجعة شاملة تغطي **جميع الحالات**، مع التركيز على ما لم تُغطِّه ملاحظتك (مثل مختبر Apache Commons وRuby)، وتوضيح **جوهر كل حالة، وكيف تكتشفها، وما الذي ترسله، وما الذي تبحث عنه**، بالإضافة إلى الحمولة النموذجية.

---

## 🧠 الجزء المفاهيمي: ما يجب أن تفهمه قبل أي مختبر

**Insecure Deserialization** ليست ثغرة واحدة، بل هي **فئة من الثغرات** تحدث عندما:
1.  يتلقى الخادم **بيانات مُسلسلة (Serialized)** من مصدر يتحكم فيه المستخدم (كوكي، حقل مخفي، معامل طلب).
2.  يقوم **بفك تسلسلها (Deserialize)** دون التحقق من سلامتها.
3.  أثناء فك التسلسل، يتم **استدعاء دوال (Magic Methods مثل `__wakeup` أو `readObject`)** أو **بناء كائنات (Objects)** تؤدي إلى سلوك خطير (تعديل صلاحيات، تنفيذ أوامر، SQL Injection، إلخ).

**السؤال المحوري**: "هل أستطيع التحكم في البيانات المُسلسلة التي يعيد الخادم بناءها، وما هي الآثار الجانبية (side effects) التي يمكن أن تحدث أثناء عملية إعادة البناء؟"

**مؤشرات وجود Serialization**:

| التقنية | المؤشر (في الكوكي أو الطلب) |
| :--- | :--- |
| **PHP** | `O:4:"User":2:{...}`، `a:2:{...}`، `s:5:"hello"` |
| **Java** | `rO0AB...` (بعد Base64)، أو `AC ED 00 05` (Hex) |
| **Ruby** | `BAh7...` (بعد Base64، ناتج عن `Marshal.dump`) |
| **.NET** | `ViewState` أو `__VIEWSTATE` |

**قاعدة ذهبية**: لا تبحث عن `unserialize()` فقط. ابحث عن **بيانات يتحكم بها المستخدم**، ثم تتبع مسارها حتى تصل إلى **Sink** (دالة خطيرة). 

---

## 🗺️ خريطة المختبرات العشرة (حسب النوع)

| # | المختبر | جوهر الخلل | نوع البيانات | الهدف النهائي |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Modifying serialized objects | تعديل خاصية (مثل `admin`) | PHP | تصعيد صلاحيات |
| **2** | Modifying serialized data types | استغلال مقارنة نوعية (Type Juggling) | PHP | تجاوز مصادقة |
| **3** | Using application functionality | استغلال دالة موجودة (مثل `delete`) | PHP | حذف ملف |
| **4** | Arbitrary object injection in PHP | حقن كائن خبيث (Gadget) | PHP | حذف ملف (RCE) |
| **5** | Exploiting Java deserialization with Apache Commons | استخدام سلسلة Gadget جاهزة | Java | RCE |
| **6** | Exploiting PHP deserialization with a pre-built gadget chain | استخدام سلسلة Gadget جاهزة (Symfony) | PHP | RCE |
| **7** | Exploiting Ruby deserialization using a documented gadget chain | استخدام سلسلة Gadget موثقة | Ruby | RCE |
| **8** | Developing a custom gadget chain for Java deserialization | بناء سلسلة مخصصة (SQLi) | Java | SQL Injection |
| **9** | Developing a custom gadget chain for PHP deserialization | بناء سلسلة مخصصة (RCE) | PHP | RCE |
| **10** | Using PHAR deserialization to deploy a custom gadget chain | استغلال `phar://` (بدون `unserialize`) | PHP (PHAR) | RCE |

---

## 🔍 شرح كل حالة: ماذا تفعل بالضبط

### 1️⃣ Modifying serialized objects (PHP)

- **كيف تكتشف**: بعد تسجيل الدخول، افحص كوكي `session`. سترى `O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:0;}`. هذا كائن PHP مُسلسل.
- **ماذا ترسل**: غيّر `b:0` (boolean false) إلى `b:1` (boolean true) بجانب خاصية `admin`. ثم أعد ترميز القيمة بـ Base64 وضعها في الكوكي.
- **ما تبحث عنه**: بعد إرسال الطلب، هل تظهر لوحة الإدارة (`/admin`)؟ إذا ظهرت، فأنت admin. احذف `carlos`. 
- **الحمولة**: `O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:1;}` (بعد Base64).

---

### 2️⃣ Modifying serialized data types (PHP Type Juggling)

- **كيف تكتشف**: الكوكي يحتوي على كائن `User` مع `access_token`. لاحظ أن التطبيق قد يقارن `access_token` بقيمة متوقعة باستخدام `==` (مقارنة فضفاضة) بدلًا من `===`.
- **ماذا ترسل**: استغل **Type Juggling**. على سبيل المثال، إذا كان `access_token` رقمًا صحيحًا (Integer)، غيّره إلى `0` (Integer). في PHP، `0 == "any_string"` قد تكون صحيحة في سياقات معينة. أو إذا كان `access_token` نصًا، يمكنك تغييره إلى `0` (Integer) لاستغلال المقارنة الفضفاضة.
- **ما تبحث عنه**: هل يتم تجاوز المصادقة والوصول إلى حساب `administrator`؟ 
- **الحمولة**: غيّر `s:11:"access_token";s:32:"...";` إلى `s:11:"access_token";i:0;` (Integer 0).

---

### 3️⃣ Using application functionality to exploit insecure deserialization (PHP)

- **كيف تكتشف**: التطبيق لديه وظيفة "حذف الحساب" أو "حذف الصورة". عند اعتراض الطلب، لاحظ أن الكوكي يحتوي على كائن مُسلسل به مسار ملف (مثل `avatar_path`).
- **ماذا ترسل**: غيّر مسار الملف في الكائن المُسلسل من `users/wiener/avatar.jpg` إلى `/home/carlos/morale.txt`. التطبيق سيستدعي دالة `unlink()` على هذا المسار لحذف الصورة.
- **ما تبحث عنه**: هل تم حذف `/home/carlos/morale.txt`؟ (سترى رسالة نجاح أو خطأ يعتمد على وجود الملف). 
- **الحمولة**: `O:4:"User":3:{s:8:"username";s:6:"wiener";s:11:"avatar_path";s:23:"/home/carlos/morale.txt";}`

---

### 4️⃣ Arbitrary object injection in PHP (PHP Gadget)

- **كيف تكتشف**: افحص الكود المصدري (عبر ملفات النسخ الاحتياطي `~`). ستجد كلاس `CustomTemplate` له `__destruct()` يستدعي `unlink($this->lock_file_path)`. وكلاس `Blog` له `__toString()`.
- **ماذا ترسل**: أنشئ كائن `CustomTemplate` يكون فيه `lock_file_path` عبارة عن كائن `Blog` آخر. عندما يحاول `CustomTemplate::__destruct` استدعاء `unlink` على كائن `Blog`، سيتم استدعاء `Blog::__toString()`، والذي قد ينفذ كودًا.
- **ما تبحث عنه**: هل تم حذف `/home/carlos/morale.txt`؟ 
- **الحمولة**: سلسلة كائنات `CustomTemplate` -> `Blog` مع مسار الملف المستهدف.

---

### 5️⃣ Exploiting Java deserialization with Apache Commons (Java Pre-built)

- **كيف تكتشف**: الكوكي يبدأ بـ `rO0AB` (بعد Base64). هذا يعني Java Serialization. التطبيق يستخدم مكتبة Apache Commons Collections.
- **ماذا ترسل**: استخدم أداة **ysoserial** لتوليد حمولة جاهزة. الأمر:
    ```bash
    java -jar ysoserial-all.jar CommonsCollections4 'rm /home/carlos/morale.txt' | base64
    ```
    (قد تحتاج إلى إضافة `--add-opens` حسب إصدار Java). 
- **ما تبحث عنه**: ضع الناتج (بعد Base64) في الكوكي، وأرسل الطلب. هل تم حذف الملف؟
- **الحمولة**: ناتج ysoserial (Base64).

---

### 6️⃣ Exploiting PHP deserialization with a pre-built gadget chain (PHP Pre-built)

- **كيف تكتشف**: الكوكي مُسلسل (PHP) وموقع باستخدام إطار عمل **Symfony** (اكتشف الإصدار من رسائل الخطأ أو `phpinfo`).
- **ماذا ترسل**: استخدم أداة **PHPGGC** (PHP Generic Gadget Chains) لتوليد حمولة جاهزة لـ Symfony:
    ```bash
    ./phpggc Symfony/RCE4 exec 'rm /home/carlos/morale.txt' | base64
    ```
- **ما تبحث عنه**: ضع الناتج في الكوكي (مع التوقيع إذا لزم الأمر). هل تم حذف الملف؟ 
- **الحمولة**: ناتج PHPGGC (Base64).

---

### 7️⃣ Exploiting Ruby deserialization using a documented gadget chain (Ruby Documented)

- **كيف تكتشف**: الكوكي يبدأ بـ `BAh7` (بعد Base64). هذا هو `Marshal.dump` في Ruby. التطبيق يستخدم Ruby on Rails.
- **ماذا ترسل**: ابحث عن "Ruby deserialization gadget chain" (مثل بحث vakzz). استخدم السكريبت الموثق لتوليد كائن `Gem::Requirement` أو `Gem::Installer` ينفذ الأمر:
    ```ruby
    # ... (تعديل السكريبت لتنفيذ الأمر)
    puts Base64.encode64(payload)
    ```
    
- **ما تبحث عنه**: ضع الناتج (Base64) في الكوكي، وأرسل الطلب. هل تم حذف الملف؟
- **الحمولة**: ناتج السكريبت (Base64).

---

### 8️⃣ Developing a custom gadget chain for Java deserialization (Java Custom → SQLi)

- **كيف تكتشف**: الكوكي `rO0AB`. لا يوجد مصدر للكود، لكن يمكنك العثور على ملفات `.java` في `/backup/` (مثل `ProductTemplate.java`).
- **ماذا ترسل**: الكلاس `ProductTemplate` يحتوي على `readObject()` يبني استعلام SQL باستخدام `id` (غير آمن). أنشئ كائن `ProductTemplate` بقيمة `id` تحتوي على SQL Injection:
    ```
    ' UNION SELECT NULL, NULL, NULL, CAST(password AS numeric), NULL, NULL, NULL, NULL FROM users--
    ```
    استخدم مشروع `serialization-examples` من PortSwigger لإنشاء الكائن المُسلسل. 
- **ما تبحث عنه**: استخرج كلمة مرور `administrator` من نتيجة الاستعلام. ثم سجل الدخول كمدير واحذف `carlos`.
- **الحمولة**: كائن `ProductTemplate` مع `id` ضار (Base64).

---

### 9️⃣ Developing a custom gadget chain for PHP deserialization (PHP Custom → RCE)

- **كيف تكتشف**: الكوكي `O:...`. افحص الكود المصدري (ملفات النسخ الاحتياطي `~`). ستجد كلاسات `CustomTemplate`، `Product`، `DefaultMap`.
- **ماذا ترسل**: `Product::__construct()` يقرأ خاصية من كائن. إذا لم تكن موجودة، يستدعي `DefaultMap::__get()`، والذي ينفذ `call_user_func($this->callback, $name)`. أنشئ سلسلة: `CustomTemplate` -> `Product` -> `DefaultMap` مع `callback=exec` و `name=rm /home/carlos/morale.txt`. استخدم Reflection لتعيين الخصائص الخاصة، ثم `serialize()`.
- **ما تبحث عنه**: ضع الناتج (Base64) في الكوكي. هل تم حذف الملف؟ 
- **الحمولة**: `O:...` (سلسلة الكائنات).

---

### 🔟 Using PHAR deserialization to deploy a custom gadget chain (PHP PHAR)

- **كيف تكتشف**: لا يوجد `unserialize()` صريح. لكن التطبيق يستخدم دوال الملفات (مثل `file_exists`) على مسار يتحكم به المستخدم (مثل `avatar`). إذا كان المسار يبدأ بـ `phar://`، فإن PHP سيقوم بفك تسلسل **Metadata** الخاص بملف PHAR.
- **ماذا ترسل**:
    1.  ابحث عن الكود المصدري في `/cgi-bin/` (ملفات `Blog.php` و `CustomTemplate.php`).
    2.  أنشئ ملف **PHAR-JPG Polyglot** (صورة JPEG صالحة تحتوي على بيانات PHAR). استخدم أداة مثل `phar-jpg-polyglot`.
    3.  ضع في Metadata كائن `CustomTemplate` (الذي يستدعي `__wakeup` -> `Blog::__toString` -> Twig -> RCE).
    4.  ارفع الملف كصورة رمزية.
    5.  اطلب `GET /cgi-bin/avatar.php?avatar=phar://wiener` (حيث `wiener` هو اسم الملف المرفوع).
- **ما تبحث عنه**: هل تم تنفيذ أمر `rm /home/carlos/morale.txt`؟ 
- **الحمولة**: ملف PHAR-JPG (يحتوي على Metadata خبيث).

---

## ✅ قائمة تحقق سريعة (Checklist)

- [ ] هل البيانات في الكوكي/الطلب مُسلسلة؟ (PHP: `O:`, `a:`, Java: `rO0AB`, Ruby: `BAh7`).
- [ ] هل يمكنني تعديل البيانات دون كسر التوقيع (إذا كان موجودًا)؟
- [ ] هل هناك Magic Methods (`__wakeup`, `__destruct`, `readObject`) يمكن استغلالها؟
- [ ] هل يوجد Gadget Chain جاهز (ysoserial, PHPGGC, Ruby)؟
- [ ] إذا لم يوجد، هل يمكنني بناء سلسلة مخصصة من الكود المصدري (ملفات `.java` أو `.php` أو `.bak`)؟
- [ ] هل يوجد `phar://` أو دوال ملفات يمكن استغلالها (PHAR Deserialization)؟
- [ ] **أثبتت الأثر**: هل حذفت `morale.txt`؟ هل وصلت إلى `/admin`؟ هل نفذت أمرًا؟

---

## 💡 خلاصة: كيف تفكر في Bug Bounty الحقيقي

1.  **لا تبدأ بالحمولة**، بل بفهم **دورة البيانات**: من ينشئها؟ هل يمكنك تعديلها؟ هل يعيد الخادم بناءها؟
2.  **افحص الكوكيز والمدخلات** بحثًا عن مؤشرات Serialization.
3.  **ابحث عن Magic Methods** في الكود المصدري (إذا كان متاحًا) أو استخدم أدوات مثل `PHPGGC` و `ysoserial` (إذا لم يكن).
4.  **إذا لم يوجد Gadget جاهز**، ابحث عن `__wakeup` أو `readObject` أو `__destruct` التي تستدعي دوالًا خطيرة (`unlink`, `exec`, `file_get_contents`, SQL).
5.  **تحقق دائمًا من التوقيع** إذا كان الكوكي موقعًا (Signed Cookie). قد تحتاج إلى مفتاح سري (من `phpinfo` أو تسريب).
6.  **أثبت الأثر**: لا تكتفِ بتعديل الكائن، بل أثبت أنك حذفت ملفًا، أو وصلت إلى `/admin`، أو نفذت أمرًا.

بهذه المذكرة، يمكنك مراجعة **جميع مختبرات Insecure Deserialization العشرة** في PortSwigger بسرعة، وفهم **لماذا** يعمل كل حل، وليس فقط **ماذا** تفعل.

---

## ✅ حد التوقف وإثبات الضرر للتقرير (Safe PoC & When to Stop)

* **متى تتوقف فوراً (Stop Condition):**
  * توقف فور إثبات أن الخادم يفك تسلسل بيانات غير موثوقة ويستجيب لتعديلها أو يُصدر تفاعلاً غير ضار لنطاق تملكه (دون تنفيذ أوامر مدمرة أو الوصول لملفات حساسة).
* **أقل دليل مطلوب لقبول التقرير (Minimal Proof for Triage):**
  * طلب واستجابة HTTP تُظهر قبول الكائن المعدّل أو رسالة خطأ تفك التسلسل تثبت المعالجة غير الآمنة، مع تنقيح التوكنات.
  * توضيح لغة/إطار العمل المحتمل والأثر الأمني.
* **ملاحظة لإغلاق التقرير (Impact & Fix):**
  * اقترح تجنب فك تسلسل الكائنات القادمة من مدخلات غير موثوقة، واستخدام صيغ بيانات آمنة مثل JSON، مع التحقق من التوقيع/السلامة (HMAC) وقوائم السماح للأنواع.
