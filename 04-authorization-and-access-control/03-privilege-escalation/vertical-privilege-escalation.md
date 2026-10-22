> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/03-privilege-escalation/README|📁 03-privilege-escalation]]

---

# 🚀 تصعيد الصلاحيات الرأسي (Vertical Privilege Escalation)

> **المرحلة**: 04 - التحكم بالوصول والصلاحيات | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ فحص سريع في 60 ثانية (Burp Repeater)
| الهدف | الإجراء السريع | النتيجة المتوقعة للثغرة |
|---|---|---|
| طلب تعديل الملف الشخصي | أضف حقل  أو  | الاستجابة تعود بـ  |
| رابط  | بدله إلى  بتوكن المستخدم العادي | استجابة  بقائمة المستخدمين |
| إرسال طلب حذف مستخدم عادي | حذف مستخدم آخر عبر طلب مسؤول | يتم حذف المستخدم بنجاح |

---

### الجزء الثاني: سيناريوهات تصعيد الصلاحيات الرأسية (Vertical Privilege Escalation)

#### السيناريو 1: تغيير دور المستخدم (Role) في الطلب

**الطلب الأصلي (مستخدم عادي):**
```http
PUT /api/user/profile HTTP/1.1
Authorization: Bearer <token_user>
Content-Type: application/json

{
  "name": "Ahmed",
  "email": "ahmed@test.com"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف حقولاً إضافية:
```json
{
  "name": "Ahmed",
  "email": "ahmed@test.com",
  "role": "admin",
  "is_admin": true,
  "user_type": "administrator",
  "permissions": ["*"]
}
```
3. أرسل الطلب
4. جرب الوصول إلى `/admin` بعدها - هل أصبحت مسؤولاً؟

**مثال حقيقي:** في نظام CRM لشركة PT.XYZ، اكتشف باحثون ثغرة تسمح لأي مستخدم عادي بترقية نفسه إلى مسؤول عبر التلاعب بآلية إدارة المستخدمين .


#### السيناريو 2: الوصول إلى نقاط نهاية إدارية غير محمية

**الطلب الأصلي (مسؤول):**
```http
DELETE /api/admin/users/123 HTTP/1.1
Authorization: Bearer <token_admin>
```

**في Burp Suite:**
1. سجل دخولك كمستخدم عادي واحصل على التوكن
2. أرسل نفس الطلب بتوكن المستخدم العادي:
```http
DELETE /api/admin/users/456 HTTP/1.1
Authorization: Bearer <token_user>
```
3. إذا تم حذف المستخدم 456 → ثغرة تصعيد رأسي خطيرة

**مثال حقيقي من Shopify:** باحث يدعى Samux اكتشف أن نقطة نهاية API لإنشاء إحالات (`/partner_leads/pos`) كانت غير محمية، مما سمح لأي مستخدم بإنشاء إحالات حتى بدون صلاحية "View referrals". حصل على مكافأة 1900$ .


#### السيناريو 3: تجاوز التحقق من الأدوار عبر دوال HTTP مختلفة

**الطلب الأصلي (محمي):**
```http
GET /api/admin/users HTTP/1.1  // يعيد 403 للمستخدم العادي
```

**في Burp Suite:**
1. جرب دوال HTTP مختلفة على نفس المسار:
```http
POST /api/admin/users HTTP/1.1
PUT /api/admin/users HTTP/1.1
DELETE /api/admin/users HTTP/1.1
PATCH /api/admin/users HTTP/1.1
```
2. إذا نجح أي منها، هذا يعني أن الحماية موجودة فقط على `GET`


#### السيناريو 4: التلاعب بالكوكيز أو التوكنات

**الاستجابة الأصلية بعد تسجيل الدخول:**
```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123; role=user
```

**في Burp Suite:**
1. اعترض الاستجابة
2. غيّر `role=user` إلى `role=admin` قبل وصولها للمتصفح
3. أو في الطلبات اللاحقة، أضف `Cookie: role=admin`
4. هل تمكنت من الوصول لصفحات المسؤول؟

**مثال:** في بعض التطبيقات القديمة، كان دور المستخدم يُخزَّن في كوكيز أو حقول مخفية في HTML، ويمكن تغييره بسهولة .


#### السيناريو 5: استغلال ثغرات التوكن (Token Flaws)

**الطلب الأصلي:**
```http
GET /api/user/info HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMjMsInJvbGUiOiJ1c2VyIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**في Burp Suite:**
1. اذهب إلى [jwt.io](https://jwt.io)
2. الصق التوكن
3. غيّر `"role":"user"` إلى `"role":"admin"`
4. غيّر خوارزمية التوقيع إلى `none`
5. استخدم التوكن المعدّل في الطلب
6. إذا قبله الخادم، فقد وجدت ثغرة خطيرة


#### السيناريو 6: بقاء التوكن صالحاً بعد تغيير الصلاحيات

**السيناريو:**
1. ادخل بحساب مسؤول واحصل على توكن
2. المسؤول يخفض صلاحياتك إلى مستخدم عادي
3. جرب استخدام التوكن القديم

**في Burp Suite:**
1. سجل الدخول كمسؤول واحفظ التوكن
2. في واجهة الإدارة، اخفض صلاحيات حسابك إلى "مستخدم عادي"
3. استخدم التوكن القديم للوصول إلى وظائف إدارية
4. إذا نجح، هذا يعني أن النظام لا يبطل التوكنات عند تغيير الصلاحيات 

**مثال:** باحثون نشروا تقريراً عن ثغرة حيث بقي التوكن صالحاً حتى بعد تخفيض صلاحيات المستخدم، مما سمح بالاحتفاظ بصلاحيات المسؤول .


#### السيناريو 7: الوصول لصفحات إدارية مخفية

**في Burp Suite مع ffuf:**
```bash
# تخمين مسارات إدارية
ffuf -u https://target.com/FUZZ -w admin_paths.txt -H "Authorization: Bearer <token_user>" -fc 403,404
```

**قائمة مسارات للتجربة:**
```
/admin
/administrator
/dashboard
/backend
/internal
/console
/debug
/api/admin
/api/internal
/v1/admin
/v2/admin
/admin/users
/admin/settings
/admin/config
/manager
/controlpanel
/root
/superuser
```

---

