> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/reference/README|📁 reference]]

---

## السيناريوهات المكملة لثغرات منطق الأعمال (Business Logic Bugs) - الجزء الثاني

أكمل لك هنا السيناريوهات العملية التي فاتتنا في الجزء السابق، بناءً على أحدث تصنيفات OWASP 2025  والتقارير الحقيقية من منصات Bug Bounty .

---

### **حالة المواقع التعليمية (Study Websites) - ثغرات شائعة جداً**

المواقع التعليمية (منصات الدورات، الجامعات، الاختبارات) مليئة بثغرات منطقية لأنها تعتمد على "حالة المستخدم" (هل هو طالب؟ معلم؟ مشترك؟).

#### السيناريو 1: تخطي مدة مشاهدة الفيديو

**الطلب الأصلي:**
```http
POST /api/courses/123/progress HTTP/1.1

{
  "video_id": 456,
  "watched_seconds": 120,
  "total_seconds": 600
}
```

**في Burp Suite:**
1. اعترض الطلب المرسل عند مشاهدة فيديو
2. غيّر `"watched_seconds": 120` إلى `"watched_seconds": 600`
3. أو غيّرها إلى `"watched_seconds": 999999`
4. أرسل الطلب
5. هل تم وضع علامة "مكتمل" على الفيديو دون مشاهدته فعلياً؟

#### السيناريو 2: تخطي الاختبارات

**الطلب الأصلي:**
```http
POST /api/exam/submit HTTP/1.1

{
  "exam_id": 789,
  "answers": [{"q1": "A"}, {"q2": "C"}],
  "score": null
}
```

**في Burp Suite:**
1. اعترض طلب تسليم الاختبار
2. أضف حقل `score` بقيمة عالية:
```json
{
  "exam_id": 789,
  "answers": [{"q1": "A"}, {"q2": "C"}],
  "score": 100,
  "passed": true
}
```
3. أرسل الطلب
4. هل تم تسجيل نجاحك في الاختبار؟

#### السيناريو 3: مشاهدة محتوى مدفوع بدون اشتراك

**الطلب الأصلي:**
```http
GET /api/courses/123/lessons/456 HTTP/1.1
Authorization: Bearer <token_free_user>
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف باراميترات تشير إلى صلاحية مميزة:
```
GET /api/courses/123/lessons/456?preview=true
GET /api/courses/123/lessons/456?access=full
GET /api/courses/123/lessons/456?bypass=true
```
3. أو غيّر نوع المستخدم في الرأس:
```
X-User-Type: premium
X-Subscription: active
X-Is-Premium: true
```
4. أرسل الطلب
5. هل فتح المحتوى المدفوع؟

#### السيناريو 4: تحميل مواد محمية

**الطلب الأصلي:**
```http
GET /api/courses/123/materials/456.pdf
```

**في Burp Suite:**
1. جرب الوصول للملف مباشرة من متصفح آخر غير مسجل دخول
2. إذا نجح، هذا يعني أن الملفات محمية فقط بواجهة المستخدم
3. جرب تخمين أرقام ملفات أخرى: `456` → `457`، `458`
4. جرب مسارات: `/materials/answers.pdf`، `/materials/solutions.pdf`

#### السيناريو 5: شهادة إتمام بدون حضور

**الطلب الأصلي:**
```http
POST /api/courses/123/certificate/generate HTTP/1.1

{
  "course_id": 123
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف حقولاً:
```json
{
  "course_id": 123,
  "force": true,
  "bypass_completion": true,
  "admin_grant": true
}
```
3. أرسل الطلب
4. هل تم إنشاء شهادة إتمام لكورس لم تكمله؟

#### السيناريو 6: تقييم الكورسات أكثر من مرة

**الطلب الأصلي:**
```http
POST /api/courses/123/review HTTP/1.1

{
  "rating": 5,
  "comment": "Great course!"
}
```

**في Burp Suite:**
1. أرسل التقييم مرة
2. أعد إرسال نفس الطلب مرة أخرى
3. هل تم قبوله مرتين؟
4. إذا نجح، يمكنك رفع أو خفض تقييم أي كورس عشوائياً

#### السيناريو 7: التسجيل في كورسات مغلقة

**الطلب الأصلي:**
```http
POST /api/courses/123/enroll HTTP/1.1
Authorization: Bearer <token_student>
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر معرف الكورس إلى كورس مغلق أو خاص بالأساتذة:
```http
POST /api/courses/999/enroll  // كورس للإداريين فقط
```
3. أرسل الطلب
4. هل تم تسجيلك في كورس غير مسموح به؟

---

### **حالة الفلاتر والبحث (Filters & Search) - أين تطبق الفلاتر فعلاً؟**

كما ذكرت أنت، الفلتر قد يكون في الواجهة فقط وليس في API.

#### السيناريو 1: إزالة فلتر السعر

**الطلب الأصلي:**
```http
GET /api/products?category=electronics&price_min=100&price_max=500
```

**في Burp Suite:**
1. اعترض الطلب
2. احذف باراميترات السعر بالكامل:
```http
GET /api/products?category=electronics
```
3. أرسل الطلب
4. هل ترى منتجات بكل الأسعار (حتى الأغلى)؟

#### السيناريو 2: تغيير فلتر المخزون

**الطلب الأصلي:**
```http
GET /api/products?inStock=true
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر إلى:
```http
GET /api/products?inStock=false
GET /api/products?inStock=all
GET /api/products?showOutOfStock=true
```
3. أرسل الطلب
4. هل ترى منتجات غير متوفرة؟

#### السيناريو 3: فلترة المستخدمين (مناطق إدارية)

**الطلب الأصلي:**
```http
GET /api/admin/users?role=user
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `role=user` إلى:
```
role=admin
role=moderator
role=superuser
role=*
```
3. أرسل الطلب
4. هل ترى قائمة المسؤولين؟

#### السيناريو 4: تجاوز فلترة المحتوى الحساس

**الطلب الأصلي:**
```http
GET /api/documents?visibility=public
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `visibility=public` إلى:
```
visibility=private
visibility=internal
visibility=confidential
status=all
```
3. أرسل الطلب
4. هل ترى وثائق داخلية؟

#### السيناريو 5: فلترة التاريخ - رؤية المستقبل

**الطلب الأصلي:**
```http
GET /api/events?date_from=2026-02-01&date_to=2026-02-28
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر إلى:
```
date_from=2026-03-01&date_to=2026-03-31
```
3. أرسل الطلب
4. هل ترى أحداثاً مستقبلية غير منشورة بعد؟

---

### **حالة الوظائف المتعلقة بالملفات (File Functions)**

#### السيناريو 1: تحميل ملفات محذوفة

**الطلب الأصلي:**
```http
GET /api/files/123/download
```

**في Burp Suite:**
1. احذف ملفاً من حسابك
2. مباشرة بعد الحذف، أعد إرسال طلب تحميل نفس الملف
3. هل لا يزال متاحاً للتحميل؟

#### السيناريو 2: مشاركة ملفات خاصة

**الطلب الأصلي:**
```http
POST /api/files/123/share

{
  "email": "friend@test.com"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر معرف الملف إلى ملف خاص لشخص آخر
3. أرسل الطلب
4. هل يمكنك مشاركة ملفات الآخرين؟

#### السيناريو 3: رفع ملف بنفس الاسم لاستبداله

**الطلب الأصلي:**
```http
POST /api/files/upload

file=@report.pdf
```

**في Burp Suite:**
1. ارفع ملف `report.pdf`
2. ارفع ملفاً آخر بنفس الاسم `report.pdf`
3. هل تم استبدال الملف القديم؟ هل يتم إعلام المالك الأصلي؟

#### السيناريو 4: تنزيل ملفات من مسارات غير مصرح بها

**الطلب الأصلي:**
```http
GET /api/files/download?path=/uploads/user123/report.pdf
```

**في Burp Suite:**
1. اعترض الطلب
2. جرب تغيير المسار:
```
path=/uploads/user456/report.pdf
path=../../../../etc/passwd
path=/etc/passwd
```
3. أرسل الطلب
4. هل يمكنك الخروج من مجلد uploads؟

---

### **حالة نظام النقاط والسمعة (Points & Reputation)**

#### السيناريو 1: إهداء نقاط لشخص آخر

**الطلب الأصلي:**
```http
POST /api/points/gift

{
  "receiver": "friend123",
  "points": 100
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `receiver` إلى اسمك أنت
3. أرسل الطلب
4. هل يمكنك إهداء نقاط لنفسك؟

#### السيناريو 2: سحب نقاط أكثر من المتاح

**الطلب الأصلي:**
```http
POST /api/points/redeem

{
  "item": "gift_card",
  "points": 500
}
```

**في Burp Suite:**
1. تأكد أن رصيدك 300 نقطة فقط
2. غيّر الطلب إلى `"points": 500`
3. أرسل الطلب
4. هل تم قبول الطلب رغم عدم كفاية الرصيد؟

#### السيناريو 3: مضاعفة النقاط بإعادة الطلب

**الطلب الأصلي:**
```http
POST /api/points/earn

{
  "action": "daily_login",
  "points": 10
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أرسله إلى Repeater
3. أعد إرساله 10 مرات
4. هل حصلت على 100 نقطة بدلاً من 10؟

#### السيناريو 4: تغيير قيمة النقاط في الطلب

**الطلب الأصلي:**
```http
POST /api/points/earn

{
  "action": "share_post",
  "points": 5
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `"points": 5` إلى `"points": 1000`
3. أرسل الطلب
4. هل تم إضافة 1000 نقطة لحسابك؟

---

### **حالة برامج الولاء والعضويات (Loyalty Programs)**

#### السيناريو 1: ترقية العضوية بدون استيفاء الشروط

**الطلب الأصلي:**
```http
POST /api/membership/upgrade

{
  "tier": "gold"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف حقولاً:
```json
{
  "tier": "platinum",
  "force": true,
  "bypass_requirements": true,
  "admin_override": "true"
}
```
3. أرسل الطلب
4. هل أصبحت عضويتك بلاتينيوم؟

#### السيناريو 2: تجميد العضوية بدون دفع

**الطلب الأصلي:**
```http
POST /api/membership/freeze

{
  "months": 1,
  "reason": "travel"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `"months": 1` إلى `"months": 12`
3. أرسل الطلب
4. هل تم تجميد عضويتك سنة كاملة بدون دفع رسوم التجميد؟

#### السيناريو 3: تجديد العضوية المجانية

**الطلب الأصلي:**
```http
POST /api/membership/renew

{
  "plan": "premium",
  "payment_method": "credit_card"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. احذف `payment_method` أو غيّره إلى `free`
3. أضف `"promo_code": "LIFETIME"`
4. أرسل الطلب
5. هل تم تجديد العضوية مجاناً؟

---

### **حالة الإشعارات والبريد الإلكتروني (Notifications & Emails)**

#### السيناريو 1: إرسال إشعارات لشخص آخر

**الطلب الأصلي:**
```http
POST /api/notifications/send

{
  "user_id": 123,
  "message": "Your order is ready"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `"user_id": 123` إلى `"user_id": 456`
3. أرسل الطلب
4. هل تصل رسالة للمستخدم 456 وكأنها من النظام؟

#### السيناريو 2: إغراق البريد الإلكتروني

**الطلب الأصلي:**
```http
POST /api/contact/send

{
  "email": "support@company.com",
  "message": "Help me!"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أرسله إلى Intruder
3. أنشئ 1000 طلب متوازي
4. هل تم إرسال 1000 رسالة لبريد الدعم؟

#### السيناريو 3: تغيير بريد الإشعارات

**الطلب الأصلي:**
```http
PUT /api/user/settings

{
  "notification_email": "user@test.com"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر البريد إلى بريدك أنت
3. أرسل الطلب
4. هل تصل إشعارات الضحية إلى بريدك؟

---

### **حالة التقارير والتحليلات (Reports & Analytics)**

#### السيناريو 1: رؤية تقارير الآخرين

**الطلب الأصلي:**
```http
GET /api/analytics/dashboard
Authorization: Bearer <token_user>
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف باراميترات:
```
GET /api/analytics/dashboard?user_id=admin
GET /api/analytics/dashboard?view=global
GET /api/analytics/dashboard?include_all=true
```
3. أرسل الطلب
4. هل ترى تقارير المستخدمين الآخرين؟

#### السيناريو 2: تصدير بيانات أكثر من المسموح

**الطلب الأصلي:**
```http
GET /api/export?format=csv
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف:
```
GET /api/export?format=csv&include_sensitive=true
GET /api/export?format=all
GET /api/export?type=full_database
```
3. أرسل الطلب
4. هل يحتوي الملف المُصدَّر على بيانات حساسة؟

#### السيناريو 3: رؤية لوحة تحكم المسؤول

**الطلب الأصلي:**
```http
GET /admin/dashboard
```

**في Burp Suite:**
1. جرب مسارات إدارية:
```
/admin
/administrator
/dashboard/admin
/api/admin
/backend
/internal
/console
/debug
```
2. استخدم توكن مستخدم عادي
3. هل تم فتح أي من هذه المسارات؟

---

### **حالة التزامن (Race Conditions) - تطبيقات إضافية**

#### السيناريو 1: سحب جوائز متعددة

**الطلب الأصلي:**
```http
POST /api/rewards/claim

{
  "reward_id": 123
}
```

**في Burp Suite مع Turbo Intruder:**
1. أرسل 50 طلباً متوازياً
2. هل تم سحب الجائزة 50 مرة مع أن الجائزة محدودة مرة واحدة لكل مستخدم؟

#### السيناريو 2: تسجيل نفس البريد الإلكتروني مرات متعددة

**الطلب الأصلي:**
```http
POST /api/register

{
  "email": "user@test.com",
  "password": "pass"
}
```

**في Burp Suite:**
1. أرسل 20 طلباً متوازياً لنفس البريد
2. هل تم إنشاء 20 حساباً بنفس البريد؟

#### السيناريو 3: التصويت في استفتاء عدة مرات

**الطلب الأصلي:**
```http
POST /api/poll/123/vote

{
  "option": "A"
}
```

**في Burp Suite:**
1. أرسل 100 طلب متوازي
2. هل تم تسجيل 100 صوت من نفس المستخدم؟

---

### **حالة كشف البيانات (Data Exposure) - حالات إضافية**

#### السيناريو 1: كشف عناوين بريد المستخدمين عبر البحث

**الطلب الأصلي:**
```http
GET /api/users/search?q=john
```

**الاستجابة:**
```json
[
  {"username": "john123", "name": "John Doe"},
  {"username": "johnny", "name": "John Smith"}
]
```

**في Burp Suite:**
1. جرّب البحث بقيم مختلفة
2. هل تظهر الاستجابة أحياناً `email`؟ إذا كانت لا تظهر في الواجهة لكن تظهر في JSON، هذه ثغرة.

#### السيناريو 2: كشف أخطاء debugging

**الطلب الأصلي:**
```http
GET /api/users/abc
```

**الاستجابة:**
```
500 Internal Server Error - SQLSTATE[22P02]: Invalid text representation: 7 ERROR: invalid input syntax for integer: "abc"
```

**في Burp Suite:**
1. أرسل قيماً غير متوقعة في كل نقطة نهاية
2. هل تظهر أخطاء SQL أو مسارات ملفات؟

#### السيناريو 3: كشف معرفات (IDs) من خلال استجابات الأخطاء

**الطلب الأصلي:**
```http
GET /api/users/999999
```

**الاستجابة:**
```
404 User not found
```

**الطلب الأصلي:**
```http
GET /api/users/123
```

**الاستجابة:**
```
403 Forbidden
```

**الخلاصة:** الفرق بين 404 و 403 يكشف أن المستخدم 123 موجود لكنه محمي.

---

### **قائمة مرجعية إضافية (Bonus Checklist)**

```
[ ] هل يمكنني تخطي مدة مشاهدة الفيديو؟
[ ] هل يمكنني تخطي الاختبارات بتعديل `score`؟
[ ] هل يمكنني مشاهدة محتوى مدفوع بدون اشتراك؟
[ ] هل يمكنني تحميل ملفات محمية مباشرة؟
[ ] هل يمكنني الحصول على شهادة بدون إتمام الكورس؟
[ ] هل يمكنني إزالة فلاتر السعر والمخزون؟
[ ] هل يمكنني رؤية مستخدمين محظورين أو محذوفين؟
[ ] هل يمكنني الوصول لملفات محذوفة بعد الحذف؟
[ ] هل يمكنني تغيير مسار تحميل الملفات (Path Traversal)؟
[ ] هل يمكنني إهداء نقاط لنفسي؟
[ ] هل يمكنني سحب نقاط أكثر من رصيدي؟
[ ] هل يمكنني ترقية عضويتي بدون شروط؟
[ ] هل يمكنني إرسال إشعارات لشخص آخر؟
[ ] هل يمكنني رؤية تقارير الآخرين؟
[ ] هل يمكنني تصدير بيانات أكثر من المسموح؟
[ ] هل كشفت استجابات الأخطاء عن معلومات؟
[ ] هل الفرق بين 404 و 403 يكشف وجود المستخدمين؟
[ ] هل يمكنني تنفيذ Race Condition على أي وظيفة؟
[ ] هل يمكنني إعادة استخدام كوبون أو عرض أكثر من مرة؟
[ ] هل يمكنني تغيير كمية المنتج إلى قيمة سالبة؟
```

---

هذه السيناريوهات تكمل الجزء السابق وتغطي المواقع التعليمية والفلاتر والملفات والنقاط والعضويات والإشعارات والتقارير. كل سيناريو هنا قابل للتطبيق العملي في Burp Suite وقد يؤدي إلى اكتشاف ثغرات حقيقية .