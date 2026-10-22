> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/reference/README|📁 reference]]

---

## الدليل الشامل لصيد ثغرات جلسات تطبيقات الموبايل (Mobile Apps Sessions Bugs) خطوة بخطوة في Burp Suite

بعد رحلتنا مع WebSockets، نصل إلى عالم تطبيقات الموبايل. هذه الثغرات مختلفة لأنها لا تعتمد على المتصفح، بل على **نظام التشغيل (Android/iOS)** وكيفية تخزين التطبيقات للبيانات محلياً. سأشرح كل نوع بالتفصيل مع خطوات عملية.

---

### **مقدمة: لماذا تطبيقات الموبايل مختلفة؟**

في تطبيقات الويب، أنت تختبر على متصفح. في تطبيقات الموبايل، أنت تختبر على **جهاز حقيقي** أو **محاكي (Emulator)**. التحديات هنا:

| الخاصية | تطبيقات الويب | تطبيقات الموبايل |
|---------|----------------|-------------------|
| **التخزين** | Cookies, localStorage | SharedPreferences, SQLite, Keychain |
| **الوصول** | عبر المتصفح | عبر نظام الملفات |
| **الهجوم** | XSS, CSRF | الوصول المادي، Malware, Root/Jailbreak |
| **الأدوات** | Burp فقط | Burp + ADB + Frida + تحليل الملفات |

---

### **الجزء الأول: تخزين التوكنات في SharedPreferences بدون تشفير**

#### **ما الذي يحدث؟**
`SharedPreferences` هو مكان التخزين الأساسي في Android للبيانات البسيطة (key-value). إذا خُزنت التوكنات هنا بدون تشفير، يمكن لأي تطبيق آخر (إذا حصل على الصلاحيات) أو أي شخص لديه وصول للجهاز قراءتها .

#### **مثال حقيقي من AppSec Labs:**
في اختباراتهم، وجدوا أن "بيانات الاعتماد والبيانات الشخصية والتوكنات المخزنة بشكل غير صحيح يمكن الوصول إليها بواسطة تطبيقات أخرى أو مهاجمين أو حتى مستخدمين آخرين على نفس الجهاز" .

#### **في بيئة الاختبار:**

**الخطوة 1: إعداد الجهاز (Android Emulator مع Root)**
```bash
# تشغيل المحاكي
emulator -avd Pixel_6_API_30 -writable-system

# الحصول على صلاحيات root
adb root
adb remount
```

**الخطوة 2: الوصول إلى SharedPreferences**
```bash
# الانتقال إلى مجلد التطبيق
adb shell
cd /data/data/com.target.app/shared_prefs

# عرض ملفات SharedPreferences (ملفات XML)
cat com.target.app_preferences.xml
```

**النتيجة المحتملة (ثغرة):**
```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<map>
    <string name="access_token">eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...</string>
    <string name="refresh_token">rt_abc123def456...</string>
    <string name="user_id">12345</string>
</map>
```

**الخطوة 3: استخدام ADB لسحب الملف للتحليل**
```bash
adb pull /data/data/com.target.app/shared_prefs/com.target.app_preferences.xml .
```


### **الجزء الثاني: توكن في SQLite Database بدون تشفير**

#### **ما الذي يحدث؟**
SQLite هي قاعدة البيانات الافتراضية في Android. إذا خُزنت التوكنات في جداول بدون تشفير، يمكن قراءتها بسهولة .

#### **مثال حقيقي من Actual Budget (Issue #5550):**
في تطبيق Actual، كانت توكنات SimpleFIN (لمزامنة البنوك) مخزنة في ملف `.sqlite` بنص واضح. هذا يعني أن أي شخص لديه وصول للخادم (أو للتطبيق على الجهاز) يمكنه قراءة هذه التوكنات والوصول إلى حسابات البنوك المرتبطة .

```bash
# الموقع: actual-server/server-files/account.sqlite
# يمكن فتحه بأي برنامج SQLite
sqlite3 account.sqlite
SELECT * FROM secrets;
# النتيجة: SimpleFIN token مكشوف!
```

#### **في بيئة الاختبار:**

**الخطوة 1: البحث عن ملفات قاعدة البيانات**
```bash
adb shell
cd /data/data/com.target.app/databases
ls -la
# ابحث عن ملفات .db أو .sqlite
```

**الخطوة 2: سحب قاعدة البيانات وتحليلها**
```bash
adb pull /data/data/com.target.app/databases/app.db .
sqlite3 app.db
.tables
SELECT * FROM users;
SELECT * FROM tokens;
SELECT * FROM sessions;
```

**الخطوة 3: تحليل المحتوى**
إذا رأيت:
```sql
sqlite> SELECT * FROM tokens;
1|eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...|user@example.com
```
هذه ثغرة.


### **الجزء الثالث: توكن في ملفات التطبيق (Internal Storage)**

#### **ما الذي يحدث؟**
التطبيقات قد تخزن بيانات في ملفات عادية داخل مجلدها الخاص. وفقاً لـ OWASP، البيانات المخزنة في internal storage محمية افتراضياً ولا يمكن لتطبيقات أخرى الوصول إليها **ما لم يكن الجهاز Root** أو هناك ثغرة في الصلاحيات .

#### **الجدل الأمني (من OWASP MAS)**
هناك نقاش حول ما إذا كان التخزين بدون تشفير في internal storage يعتبر ثغرة:
- **لـ MASVS L1**: التخزين بدون تشفير في internal storage مقبول (يكفي) 
- **لـ MASVS L2**: التشفير مطلوب باستخدام مفاتيح في Android KeyStore 

#### **متى تكون ثغرة؟**
1. إذا كان الجهاز **Root/Jailbroken** (يمكن لأي شخص الوصول)
2. إذا كان هناك **Backup** غير آمن (يتم نسخ الملفات مع التوكنات)
3. إذا كانت **صلاحيات الملفات** خاطئة (غير `MODE_PRIVATE`)

#### **في بيئة الاختبار مع جهاز Root:**
```bash
adb shell
# عرض كل الملفات
find /data/data/com.target.app -type f -name "*.txt" -o -name "*.json"
cat /data/data/com.target.app/files/token.json
```


### **الجزء الرابع: توكن في Logs النظام**

#### **ما الذي يحدث؟**
المطورون يستخدمون Logs للتصحيح (debugging) وينسون إزالتها في الإصدار النهائي. في Android، الـ logs هي مورد مشترك ويمكن الوصول إليها بواسطة تطبيقات لديها صلاحية `READ_LOGS` .

#### **مثال حقيقي من Netguru:**
"كل معلومة نسجلها في logs يمكن أن تكون مصدراً للثغرات الأمنية. إذا تركنا logs مع بيانات حساسة (مثل Authorization Token)، فإن الشخص الذي يريد العبث بخادمنا لديه بالفعل كل المعلومات التي يحتاجها" .

#### **في بيئة الاختبار:**

**الخطوة 1: مراقبة Logs أثناء استخدام التطبيق**
```bash
# مراقبة كل logs التطبيق
adb logcat --pid=$(adb shell pidof -s com.target.app)

# البحث عن كلمات محددة
adb logcat | grep -E "token|auth|jwt|password"
```

**النتيجة المحتملة (ثغرة):**
```
D/OkHttp: --> POST /api/login
D/OkHttp: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
D/LoginActivity: Login successful! Token: eyJhbGciOiJIUzI1NiIs...
```

**الخطوة 2: اختبار الوصول من تطبيق آخر (لأندرويد قديم)**
في أندرويد قبل 4.1، أي تطبيق مع صلاحية `READ_LOGS` يمكنه قراءة كل logs. بعد 4.1، تحتاج صلاحيات خاصة، لكن يمكن استخدام ADB .

```bash
# حتى بدون root، يمكن رؤية logs عبر ADB
adb logcat
```


### **الجزء الخامس: توكن في Crash Reports**

#### **ما الذي يحدث؟**
عندما ينهار التطبيق (crash)، يتم إرسال تقرير يحتوي على **stack trace**. إذا كان التوكن موجوداً في الذاكرة وقت الانهيار، قد يظهر في التقرير.

#### **سيناريو من OWASP:**
تطبيق يستخدم مكتبة تحليل أعطال (مثل Firebase Crashlytics) ويرسل التقارير للخادم. إذا كانت التقارير تحتوي على توكنات، فإن موظفي الشركة (أو أي شخص يخترق خادم التحليلات) يمكنه رؤيتها.

#### **في بيئة الاختبار:**
1. تسبب في انهيار التطبيق (مثلاً بإدخال بيانات خاطئة)
2. افحص تقارير الأعطال في لوحة تحكم Crashlytics (إذا كان لديك وصول)
3. ابحث عن التوكنات في stack trace


### **الجزء السادس: توكن في Backups**

#### **ما الذي يحدث؟**
Android يقوم تلقائياً بعمل Backup للتطبيقات (Auto Backup). إذا لم يستبعد المطور البيانات الحساسة من backup، فإن التوكنات تُنسخ إلى Google Drive أو إلى جهاز الكمبيوتر .

#### **توصيات Android الرسمية:**
- نظام Android القياسي للـ Backup يقوم بتشفير البيانات أثناء النقل وأثناء التخزين 
- إذا كان الجهاز مقفلاً (lock screen)، فإن بيانات الـ backup مشفرة بمفتاح غير معروف لـ Google (end-to-end encryption) 
- لكن! المطور يجب أن يستبعد البيانات الحساسة يدوياً 

#### **في بيئة الاختبار:**

**الخطوة 1: تفعيل Backup**
```bash
# تشغيل backup للتطبيق
adb backup -f backup.ab com.target.app
```

**الخطوة 2: استخراج بيانات backup**
```bash
# استخدام أداة Android Backup Extractor
java -jar abe.jar unpack backup.ab backup.tar
tar -xvf backup.tar
```

**الخطوة 3: البحث عن التوكنات**
```bash
grep -r "token" ./ -a
grep -r "jwt" ./ -a
grep -r "eyJ" ./ -a  # أنماط JWT
```

#### **كيف يستبعد المطور البيانات؟**
في `AndroidManifest.xml`:
```xml
<application android:allowBackup="true" 
    android:fullBackupContent="@xml/backup_rules">
</application>
```

في `res/xml/backup_rules.xml`:
```xml
<full-backup-content>
    <exclude domain="sharedpref" path="tokens.xml"/>
    <exclude domain="database" path="app.db"/>
</full-backup-content>
```


### **الجزء السابع: توكن يبقى بعد حذف التطبيق**

#### **ما الذي يحدث؟**
في iOS، عند حذف التطبيق، يتم حذف جميع بياناته تلقائياً. لكن في Android، قد تبقى بعض البيانات في المجلدات المشتركة أو في `SharedPreferences` إذا لم يتم تنظيفها بشكل صحيح.

#### **مثال من Apple Developer Forums:**
حتى Apple تؤكد أن معرفات الجهاز (device tokens) قد تتغير عند إعادة تثبيت التطبيق، لكن هذا ليس ضماناً . التوكنات القديمة قد تبقى صالحة على الخادم حتى بعد الحذف.

#### **في بيئة الاختبار:**

**الخطوة 1: تسجيل الدخول والحصول على توكن**
1. سجل دخولك في التطبيق
2. اعترض حركة المرور في Burp وسجل التوكن

**الخطوة 2: حذف التطبيق**
```bash
adb uninstall com.target.app
```

**الخطوة 3: إعادة تثبيت التطبيق**
```bash
adb install app.apk
```

**الخطوة 4: اختبار التوكن القديم**
1. في Burp Repeater، أرسل طلباً بالتوكن القديم
2. إذا نجح (`200 OK`)، هذا يعني أن الخادم لم يبطل التوكن رغم حذف التطبيق!


### **الجزء الثامن: توكن يمكن نسخه لجهاز آخر**

#### **ما الذي يحدث؟**
إذا كان التوكن غير مرتبط بمعرف الجهاز (Device ID)، يمكن نسخه من جهاز إلى آخر واستخدامه.

#### **في بيئة الاختبار:**

**الخطوة 1: استخراج التوكن من الجهاز الأول**
```bash
adb shell
cat /data/data/com.target.app/shared_prefs/tokens.xml
# سجل قيمة التوكن
```

**الخطوة 2: إدخال التوكن في الجهاز الثاني**
في جهاز آخر (محاكي جديد أو هاتف آخر):
```bash
adb shell
# إنشاء الملفات يدوياً
echo '<?xml...' > /data/data/com.target.app/shared_prefs/tokens.xml
```

**الخطوة 3: فتح التطبيق**
إذا سجل الدخول تلقائياً (بدون إدخال كلمة مرور)، التوكن قابل للنسخ!


### **الجزء التاسع: توكن مرتبط بـ Device ID يمكن تغييره**

#### **ما الذي يحدث؟**
بعض التطبيقات تربط التوكن بـ Device ID للحماية. لكن إذا كان Device ID يمكن تغييره (spoofing)، يمكن تجاوز هذه الحماية.

#### **مثال من DeviceSpoofer Framework:**
هناك أدوات كاملة مخصصة لتزوير (spoofing) معرفات الأجهزة :
- تزوير Machine ID
- تزوير CPU و OS و hostname
- تزوير UUIDs المستخدمة في تتبع الجلسات

```javascript
// مثال من DeviceSpoofer: تزوير machineId
const frida = require('frida');
frida.hook('machineIdSync', () => 'fake-machine-id-12345');
```

#### **في بيئة الاختبار مع Frida:**

**الخطوة 1: تثبيت Frida**
```bash
pip install frida-tools
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell /data/local/tmp/frida-server &
```

**الخطوة 2: كتابة سكربت Frida لتزوير Device ID**
```javascript
// spoof.js
Java.perform(function() {
    var TelephonyManager = Java.use("android.telephony.TelephonyManager");
    TelephonyManager.getDeviceId.overload().implementation = function() {
        console.log("[*] Device ID spoofed");
        return "123456789012345"; // Device ID مزور
    };
    
    var Build = Java.use("android.os.Build");
    Build.SERIAL.value = "FAKE_SERIAL_123";
});
```

**الخطوة 3: تشغيل السكربت**
```bash
frida -U -f com.target.app -l spoof.js
```

**الخطوة 4: اختبار التوكن**
إذا استمر التطبيق في قبول التوكن رغم تغيير Device ID، الربط غير فعال!


### **الجزء العاشر: حالة خاصة - تطبيق Flutter مع Supabase**

#### **ما الذي يحدث؟**
تطبيقات Flutter تستخدم مكتبة `supabase-flutter` للمصادقة. هناك مشكلات أمنية شائعة في هذا السياق .

#### **أمثلة من Issues حقيقية:**

**1. Auth Methods not working on Android Emulator** 
هذا ليس ثغرة، لكنه يشير إلى أن بعض طرق المصادقة قد تكون مختلفة بين المحاكي والجهاز الحقيقي. تحتاج لاختبار على جهاز حقيقي أيضاً.

**2. Users are not getting logged out across tabs on web** 
في الإصدارات القديمة، تسجيل الخروج من تبويب لا يبطل الجلسة في التبويبات الأخرى (ثغرة في إدارة الجلسات).

**3. Auth Exception: Bad ID Token** 
قد يشير إلى مشكلات في التحقق من التوكنات.

**4. Realtime connection failing when custom JWT is used** 
استخدام JWTs مخصصة قد يسبب مشكلات في الاتصال، لكنه أيضاً قد يكون مؤشراً على سوء إدارة التوكنات.

**5. Custom LocalStorage logs out user instead of refreshing session** 
مشكلة في تحديث التوكن (refresh token) - إذا فشل التحديث، يخرج المستخدم.

#### **كيف تختبر تطبيق Flutter مع Supabase:**

**الخطوة 1: تحليل حركة المرور**
1. إعداد Burp كوكيل لجهاز الموبايل
2. تصفية حركة المرور إلى `*.supabase.co`
3. ابحث عن طلبات المصادقة والتوكنات

**الخطوة 2: اختبار Refresh Token**
1. سجل دخولك واعترض `refresh_token`
2. استخدمه في طلب منفصل:
```http
POST /auth/v1/token?grant_type=refresh_token HTTP/1.1
Host: project.supabase.co
apikey: <public_anon_key>

{
  "refresh_token": "rt_abc123..."
}
```

**الخطوة 3: اختبار تخزين التوكن في التطبيق**
في Flutter، التوكنات تخزن عادة في `SharedPreferences`:
```bash
adb shell
cat /data/data/com.example.app/shared_prefs/flutter_secure_storage.xml
```

**الخطوة 4: اختبار Logout**
1. سجل دخولك من جهازين
2. سجل خروجك من جهاز واحد
3. استخدم التوكن القديم من الجهاز الآخر - هل لا يزال صالحاً؟


### **قائمة مرجعية سريعة للاختبار**

| الثغرة | الاختبار | الأداة |
|--------|----------|--------|
| SharedPreferences | `adb shell cat /data/data/.../*.xml` | ADB |
| SQLite | `adb pull .../*.db` + sqlite3 | SQLite Browser |
| Internal Storage | `adb shell find ... -type f` | ADB |
| Logs | `adb logcat \| grep -i token` | ADB |
| Crash Reports | افحص لوحة تحليل الأعطال | Firebase |
| Backups | `adb backup` + Android Backup Extractor | ABE |
| بعد حذف التطبيق | اختبر التوكن القديم بعد reinstall | Burp |
| نسخ لجهاز آخر | انقل التوكن يدوياً | ADB |
| Device ID Spoofing | Frida hooks | Frida |
| Supabase | اعترض حركة المرور | Burp |


### **المراجع المهمة من التقارير الحقيقية**

| المصدر | الثغرة |
|--------|--------|
| **AppSec Labs**  | SharedPreferences بدون تشفير  |
| **OWASP MAS**  | نقاش حول تخزين البيانات في internal storage  |
| **Actual Budget #5550**  | توكنات SimpleFIN في SQLite بدون تشفير  |
| **Netguru Blog**  | مخاطر ترك logs في الإصدار النهائي  |
| **Android Developers**  | توصيات أمنية حول Backups  |
| **Apple Forums**  | سلوك APNs عند حذف التطبيق  |
| **DeviceSpoofer**  | إطار عمل لتزوير معرفات الأجهزة  |
| **Supabase Flutter Issues**  | مشكلات مصادقة شائعة  |


### **الخلاصة النهائية**

تطبيقات الموبايل تقدم سطح هجوم مختلف تماماً عن الويب:

1. **ابدأ بتحليل التخزين المحلي** - SharedPreferences, SQLite, ملفات
2. **راقب logs** - قد تكون كنزاً من التوكنات
3. **اختبر backups** - هل البيانات الحساسة تُنسخ؟
4. **جرب نقل التوكن لجهاز آخر** - هل هو مرتبط بالجهاز؟
5. **استخدم Frida لتجاوز حماية Device ID** - قد تكون غير فعالة
6. **لتطبيقات Flutter/Supabase** - ركز على refresh token وآلية التخزين

**تذكر:** في تطبيقات الموبايل، الوصول المادي للجهاز (أو الوصول عبر ADB) غالباً ما يكون كافياً لاختراق التطبيق. ثغرات التخزين المحلي هي الأسهل اكتشافاً والأكثر خطورة.