> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/02-login-and-sessions/README|📁 02-login-and-sessions]]

---

## الدليل الشامل لصيد ثغرات معدل الطلب (Rate Limiting Bugs) خطوة بخطوة

ثغرات معدل الطلب (Rate Limiting) من أكثر الثغرات التي تُمكّن الهجمات الآلية. تخيل أن باباً يقفل بعد 5 محاولات خاطئة، لكن المهاجم يستطيع تغيير قناعه في كل مرة ويواصل المحاولة! هذه الثغرات قد لا تمنحك مكافأة ضخمة بمفردها في 2025 ، لكنها **تمهد الطريق لثغرات أكثر خطورة** مثل تخمين كلمة المرور (Brute Force) والاستيلاء على الحسابات (Account Takeover). سأشرح كل نوع بالتفصيل مع أمثلة حقيقية وخطوات عملية.

---

### **مقدمة: ما هي ثغرات معدل الطلب؟**

معدل الطلب (Rate Limiting) هو آلية تتحكم في عدد المرات التي يمكن فيها لمستخدم تنفيذ إجراء معين خلال فترة زمنية محددة . بدونها، يمكن للمهاجم إرسال آلاف الطلبات في الدقيقة لـ:
- تخمين كلمات المرور 
- تخمين رموز التحقق (OTP) 
- إنشاء آلاف الحسابات الوهمية
- استنزاف موارد الخادم (DoS)

---

### **1. تسجيل الدخول بدون Rate Limiting**

#### ما الذي يحدث؟
هذه أبسط أنواع الثغرة وأكثرها شيوعاً. نقطة نهاية `/login` تقبل عدد غير محدود من المحاولات، مما يسمح بهجمات القوة الغاشمة (Brute Force) على كلمات المرور .

#### في Burp Suite:
1. اعترض طلب تسجيل الدخول
2. أرسله إلى Intruder
3. ضع Payload على حقل `password`
4. استخدم قائمة كلمات مرور شائعة (مثل rockyou.txt)
5. راقب الاستجابات - إذا لم تحصل على `429 Too Many Requests` بعد 100 محاولة، الثغرة موجودة

```http
POST /login HTTP/1.1
Host: target.com
Content-Type: application/json

{
  "username": "admin",
  "password": "§123456§"  // موضع التخمين
}
```


### **2. تسجيل الدخول مع Rate Limiting قابل للتجاوز (X-Forwarded-For)**

#### ما الذي يحدث؟
هذه ثغرة شائعة جداً في تطبيقات Python (مثل Litestar) التي تثق في `X-Forwarded-For` بدون تحقق . الخادم يحدد المستخدم بناءً على هذا الرأس، والمهاجم يمكنه تغييره في كل طلب.

#### مثال حقيقي من Litestar (CVE-2025-59152):
في إطار Litestar، كان RateLimitMiddleware يثق في `X-Forwarded-For` unconditionally. المهاجم يرسل رأساً مختلفاً في كل طلب، فيحصل على سعة تخزين جديدة (bucket) لكل IP مزيف .

```bash
# طلب عادي - بعد محاولتين يتم الحظر
curl http://localhost:8000/api/data  # 200 OK
curl http://localhost:8000/api/data  # 200 OK  
curl http://localhost:8000/api/data  # 429 Too Many Requests

# باستخدام X-Forwarded-For - لا حدود!
curl -H "X-Forwarded-For: 192.168.1.100" http://localhost:8000/api/data  # 200 OK
curl -H "X-Forwarded-For: 192.168.1.101" http://localhost:8000/api/data  # 200 OK
curl -H "X-Forwarded-For: 192.168.1.102" http://localhost:8000/api/data  # 200 OK
```

#### كيف تختبر في Burp Suite:
1. اعترض طلب تسجيل الدخول
2. أضف رأس `X-Forwarded-For` بقيمة متغيرة
3. استخدم Intruder مع Payload على قيمة الرأس

```http
POST /login HTTP/1.1
Host: target.com
X-Forwarded-For: §192.168.1.100§
Content-Type: application/json

{
  "username": "admin",
  "password": "password123"
}
```

4. إذا استمرت الاستجابات بـ 200 OK بعد 100 محاولة، الثغرة موجودة

#### رؤوس أخرى للتجربة :
- `X-Forwarded-Host`
- `X-Host`
- `X-Originating-IP`
- `X-Remote-IP`
- `X-Client-IP`
- `X-Remote-Addr`


### **3. Forget Password بدون Rate Limiting**

#### ما الذي يحدث؟
نقطة "نسيت كلمة المرور" يجب أن تكون محمية بشدة. بدون Rate Limiting، يمكن للمهاجم:
- إرسال آلاف طلبات إعادة التعيين لبريد واحد (إزعاج)
- تعداد المستخدمين (User Enumeration) عبر مراقبة الاستجابات 

#### في Burp Intruder:
1. اعترض طلب استعادة كلمة المرور
2. أرسل 100 طلب متتالي بنفس البريد
3. إذا لم يظهر `429 Too Many Requests`، الثغرة موجودة

#### التأثير:
هجوم إزعاج (Email Flooding) قد يصل لبريد الضحية 1000 رسالة في دقائق .


### **4. إعادة إرسال التحقق بدون Rate Limiting**

نفس المبدأ، نقطة `/resend-verification` يجب أن تكون محدودة. بدونها، يمكن إغراق البريد برسائل التحقق.


### **5. تغيير كلمة المرور بدون Rate Limiting**

نقطة تغيير كلمة المرور قد تكون مستهدفة لتخمين كلمة المرور القديمة. بدون Rate Limiting، يمكن للمهاجم تجربة آلاف الاحتمالات.


### **6. 2FA بدون Rate Limiting**

#### ما الذي يحدث؟
هذه من أخطر الثغرات. تخيل أن رمز 2FA مكون من 6 أرقام (1,000,000 احتمال). بدون Rate Limiting، يمكن تخمينه في ساعتين فقط بمعدل 100 محاولة في الثانية .

#### مثال حقيقي 1: شركة ناضجة دفعت $5,000 
باحث اكتشف نقطة OTP بدون Rate Limiting. استخدم سكربتاً آلياً لتخمين الرمز المكون من 6 أرقام. في ساعتين ونصف، تم تخمين الرمز والاستيلاء على الحساب .

#### مثال حقيقي 2: GitHub - $15,000 
تانييا أغاروال اكتشفت أن GitHub يقسم OTP إلى 6 حقول منفصلة (`digit1=1&digit2=2`...). استخدمت Burp Intruder مع Cluster Bomb لتخمين كل خانة على حدة، مما قلل التعقيد بشكل كبير .

```http
POST /2fa/verify HTTP/1.1
Host: github.com

digit1=§1§&digit2=§2§&digit3=§3§&digit4=§4§&digit5=§5§&digit6=§6§
```

#### كيف تختبر في Burp:
1. حدد إذا كان OTP في خانة واحدة أم عدة خانات
2. استخدم Intruder مع القيم من 0-9 لكل خانة
3. راقب أي استجابة مختلفة (عادة Redirect إلى الصفحة الرئيسية)

#### مثال حقيقي 3: Instagram - $5,000 
باحث استخدم تدوير IP (IP Rotation) مع AWS API Gateway لتجاوز Rate Limiting القائم على IP. كل محاولة كانت تأتي من عنوان IP مختلف، مما سمح بتخمين 6 أرقام .


### **7. إنشاء حسابات بدون Rate Limiting**

#### ما الذي يحدث؟
بدون Rate Limiting، يمكن للمهاجم إنشاء آلاف الحسابات الوهمية لـ:
- هجمات Spam
- التصويت المتعدد
- تخزين مؤقت على الخادم

#### في Burp Intruder:
1. اعترض طلب التسجيل
2. ضع Payload على `email` بقيم متزايدة (user1@test.com, user2@test.com...)
3. إذا نجحت كل الطلبات (200 OK) بعد 100 محاولة، الثغرة موجودة


### **8. إرسال رسائل بدون Rate Limiting**

نقاط مثل "اتصل بنا" أو "أرسل رسالة" يمكن استغلالها لإرسال آلاف الرسائل (Email Flooding) وتعطيل خدمة البريد.


### **9. Rate Limiting يعتمد على IP يمكن تغييره**

#### ما الذي يحدث؟
هذا هو السيناريو الذي استغلته في Instagram. Rate Limiting يحسب المحاولات لكل IP، لكن المهاجم يدوّر IP عبر VPN، Proxy، أو AWS API Gateway .

#### كيف تختبر:
1. استخدم VPN أو Proxy (مثل Burp Suite مع IP Rotate extension) 
2. أرسل 5 محاولات من IP (أ) حتى الحظر
3. غيّر IP إلى (ب) عبر VPN
4. أرسل 5 محاولات جديدة - إذا نجحت، الثغرة موجودة

#### تقرير Bug Bounty من alwaysdata :
باحث أبلغ عن نفس الثغرة، لكن الشركة اعتبرتها "ليس ثغرة" لأن Brute Force خارج نطاق برنامجهم. لكن في معظم البرامج، هذا يعتبر ثغرة صحيحة.

#### Burp Suite Extension: IP Rotate :
1. ثبّت Boto3: `pip3 install boto3`
2. حمّل Jython
3. في Extender → BApp Store، ابحث عن "IP Rotate" وانقر Install
4. أدخل AWS Access Keys
5. فعّل التمديد واختبر


### **10. Rate Limiting يعتمد على User-Agent يمكن تغييره**

#### ما الذي يحدث؟
بعض التطبيقات تستخدم `User-Agent` لتحديد المستخدم. المهاجم يغيّر User-Agent في كل طلب .

#### في Burp Intruder:
1. اعترض الطلب
2. ضع Payload على `User-Agent`
3. استخدم قائمة من SecLists
4. إذا استمرت الاستجابات بـ 200 OK، الثغرة موجودة


### **11. Rate Limiting يعتمد على Session ID يمكن إعادة تعيينه**

#### ما الذي يحدث؟
إذا كان Rate Limiting مرتبطاً بـ Session ID، والمهاجم يستطيع الحصول على Session ID جديد بسهولة (بحذف الكوكيز أو تسجيل الخروج)، يمكن تجاوز الحدود.

#### في Burp Suite:
1. أرسل 5 محاولات (احصل على Session ID قديم)
2. امسح الكوكيز في المتصفح (أو استخدم متصفح خفي)
3. أرسل 5 محاولات جديدة
4. إذا نجحت، Rate Limiting معطل


### **12. تقنيات متقدمة لتجاوز Rate Limiting**

#### 12.1. Path Bypass 
تغيير المسار قليلاً قد يعيد ضبط الحدود:
```
POST /api/login
POST /api/login%00
POST /api/login%20
POST /api/Login
POST /api/login?anything=1
```

#### 12.2. Header Spoofing 
جرب كل الرؤوس المذكورة في النقطة 2 مع قيم IP عشوائية.

#### 12.3. Slow Attack 
إذا كان Rate Limiting موجوداً لكنه مرتفع (مثلاً 1000 محاولة في الدقيقة)، استخدم معدل أقل:
- مع Wfuzz: `-s 6` (6 ثوانٍ بين الطلبات) = 10 محاولات في الدقيقة
- مع Burp: Resource Pool مع delay 6000ms = 10 محاولات في الدقيقة

#### 12.4. Parallel Request 
بعض الأنظمة تتحقق من الحد بعد اكتمال الطلب. إذا أرسلت 20 طلباً متوازياً، قد تمر جميعها قبل أن يتم تطبيق الحد.


### **قائمة مرجعية سريعة للاختبار**

| الثغرة | الاختبار السريع | أداة Burp |
|--------|-----------------|-----------|
| Login بدون Rate Limiting | أرسل 100 طلب بكلمات مرور مختلفة | Intruder |
| X-Forwarded-For Bypass | أضف الرأس بقيم IP متغيرة | Intruder |
| Forget Password | أرسل 100 طلب لنفس البريد | Intruder |
| 2FA بدون Rate Limiting | جرب تخمين OTP من 000000-999999 | Intruder + Turbo |
| إنشاء حسابات | أنشئ 100 حساب بتواليد متزايدة | Intruder |
| IP Rotation | استخدم VPN أو IP Rotate extension | IP Rotate |
| User-Agent Rotation | غيّر User-Agent في كل طلب | Intruder |
| Session Reset | امسح الكوكيز بعد كل 5 محاولات | يدوي |
| Path Bypass | غيّر المسار قليلاً | Repeater |


### **المراجع المهمة من التقارير الحقيقية**

| المصدر | الثغرة | المكافأة |
|--------|--------|----------|
| **Litestar CVE-2025-59152**  | X-Forwarded-For Bypass | - |
| **GitHub OTP**  | 2FA بدون Rate Limiting + تقسيم OTP | $15,000  |
| **Instagram 2FA**  | IP Rotation + 2FA | $5,000  |
| **شركة ناضجة**  | OTP تخمين | $5,000  |
| **alwaysdata**  | IP Rotation (اعتبرت Invalid) | -  |


### **الخلاصة النهائية**

ثغرات Rate Limiting هي **بوابة لكل الهجمات الآلية**:

1. **ابدأ باختبار كل نقطة نهاية حساسة** (login, register, 2FA, forget-password)
2. **إذا وجدت Rate Limiting، حاول تجاوزه** بـ:
   - X-Forwarded-For
   - IP Rotation
   - User-Agent Rotation
   - Path Bypass
3. **إذا نجحت في تجاوزه**، أضف هذه الثغرة لتقريرك كمشكلة أمنية
4. **استخدمها لتصعيد الهجوم** (مثل تخمين OTP وتغيير كلمة المرور)

تذكر: في 2025، معظم المواقع تطبق Rate Limiting . الباحث المحترف هو من يختبر هذه الحدود ويجد طرقاً ذكية لتجاوزها.