> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/03-privilege-escalation/README|📁 03-privilege-escalation]]

---

# ↔️ تصعيد الصلاحيات الأفقي (Horizontal Privilege Escalation)

> **المرحلة**: 04 - التحكم بالوصول والصلاحيات | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $2,500

---

## ⚡ فحص سريع في 60 ثانية (Burp Repeater)
| الهدف | الإجراء السريع | النتيجة المتوقعة للثغرة |
|---|---|---|
| طلب جلب بياناتك  | غير المعرف إلى مستخدم آخر  | ظهور بيانات المستخدم الثاني كاملة |
| تحديث الإعدادات  | أضف  | تعديل إعدادات الضحية بنجاح |
| طلب الفواتير  | غير رقم الفاتورة  | تحميل فاتورة مستخدم آخر |

---

### الجزء الثالث: سيناريوهات تصعيد الصلاحيات الأفقية (Horizontal Privilege Escalation)

#### السيناريو 1: تغيير معرف المستخدم (User ID) في الرابط

**الطلب الأصلي:**
```http
GET /api/orders/123 HTTP/1.1
Authorization: Bearer <token_user_A>
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `123` إلى معرف مستخدم آخر (مثلاً 456)
3. أرسل الطلب
4. إذا ظهرت بيانات المستخدم 456 → ثغرة أفقية 

**مثال:** في تطبيق بنكي، تغيير `user_id=1001` إلى `user_id=1002` يعرض بيانات حساب شخص آخر .


#### السيناريو 2: تغيير معرف المستخدم في Query Parameters

**الطلب الأصلي:**
```http
GET /api/invoices?user_id=123
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `user_id=123` إلى `user_id=124`
3. جرب أيضاً `user_id=*` أو `user_id=all`


#### السيناريو 3: تغيير معرف المستخدم في Body

**الطلب الأصلي:**
```http
POST /api/message/send HTTP/1.1
Content-Type: application/json

{
  "to_user": 789,
  "message": "Hello"
}
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `"to_user": 789` إلى `"to_user": 456`
3. أرسل الطلب
4. هل تم إرسال الرسالة للمستخدم 456؟


#### السيناريو 4: تغيير معرف المستخدم في Headers

**الطلب الأصلي:**
```http
GET /api/documents HTTP/1.1
X-User-ID: 123
Authorization: Bearer <token>
```

**في Burp Suite:**
1. اعترض الطلب
2. غيّر `X-User-ID: 123` إلى `X-User-ID: 456`
3. أرسل الطلب
4. هل ترى مستندات المستخدم 456؟


#### السيناريو 5: تجاوز حماية IDOR بتغيير المسار

**الطلب الأصلي:**
```http
GET /api/users/123/profile  // محمي ولا يعمل مع أرقام أخرى
```

**في Burp Suite:**
1. جرب مسارات بديلة:
```http
GET /api/profile?user_id=124
GET /api/user/124/data
GET /api/v2/users/124
GET /users/124
```
2. بعض المسارات قد تكون غير محمية رغم أن المسار الرئيسي محمي 


#### السيناريو 6: استغلال كشف البيانات الزائد (EDE) لسرقة معرفات

**الاستجابة الأصلية:**
```json
GET /api/orders/123

{
  "order_id": 123,
  "product": "Laptop",
  "customer_id": 456,
  "customer_email": "user@test.com"
}
```

**في Burp Suite:**
1. من الاستجابة، تحصل على `customer_id: 456`
2. استخدم هذا المعرف في نقاط نهاية أخرى:
```http
GET /api/users/456/profile
```
3. إذا نجح، فهذا يعني أن EDE ساعدك في اكتشاف BOLA


#### السيناريو 7: الوصول إلى قوائم المستخدمين

**الطلب الأصلي:**
```http
GET /api/users/list
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف باراميترات:
```http
GET /api/users/list?view=all
GET /api/users/list?include_all=true
GET /api/users/list?role=*
GET /api/users/list?limit=10000
```
3. هل ترى قائمة بكل المستخدمين (بما فيهم المسؤولين)؟


#### السيناريو 8: تغيير معرف الجلسة (Session ID)

**الطلب الأصلي:**
```http
GET /api/dashboard HTTP/1.1
Cookie: session=abc123
```

**في Burp Suite:**
1. جرب تغيير `session=abc123` إلى `session=abc124`
2. إذا كنت محظوظاً، قد تجد جلسة نشطة لمستخدم آخر


#### السيناريو 9: استغلال معرفات UUID قابلة للتخمين

**الطلب الأصلي:**
```http
GET /api/users/550e8400-e29b-41d4-a716-446655440000
```

**في Burp Suite:**
1. ابحث عن نمط في الـ UUIDs (هل كلها تبدأ بـ 550e8400؟)
2. جرب تغيير الأرقام الأخيرة فقط
3. استخدم معرفات من استجابات سابقة


#### السيناريو 10: الوصول لوظائف جماعية (Batch Operations)

**الطلب الأصلي:**
```http
POST /api/batch HTTP/1.1

{
  "operations": [
    {"method": "GET", "path": "/users/123"},
    {"method": "GET", "path": "/users/456"}
  ]
}
```

**في Burp Suite:**
1. اعترض الطلب
2. أضف مسارات لمستخدمين آخرين:
```json
{
  "operations": [
    {"method": "GET", "path": "/users/123"},
    {"method": "GET", "path": "/users/456"},
    {"method": "GET", "path": "/users/789"}  // مستخدم آخر
  ]
}
```
3. إذا عادت بيانات المستخدم 789، هذه ثغرة أفقية

---

