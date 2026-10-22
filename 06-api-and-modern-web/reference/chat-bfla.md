> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/reference/README|📁 reference]]

---

ممتاز — الآن ندخل في **BFLA** 👌  
وهي قريبة من BOLA لكن مختلفة في نقطة جوهرية، وكثير من الباحثين يخلطون بينهما.

سأشرحها لك بطريقة احترافية خطوة بخطوة.

---

# أولًا: ما هي BFLA؟

## 🔥 التعريف الرسمي

**BFLA = Broken Function Level Authorization**

هي عندما يستطيع المستخدم تنفيذ وظيفة (function) لا يملك صلاحية تنفيذها.

---

## 🧠 الفرق المختصر

- **BOLA** → مشكلة في الوصول إلى كائن (object)
    
- **BFLA** → مشكلة في الوصول إلى وظيفة (function)
    

---

## 📌 التعريف المبسط

> المستخدم مسموح له بالدخول للنظام  
> لكن يصل إلى endpoint مخصص لدور أعلى منه

---

# ثانيًا: مثال واضح يثبت الفكرة

تخيل نظام فيه:

- مستخدم عادي (user)
    
- مدير (admin)
    

---

## endpoint خاص بالمدير

```http
POST /api/admin/deleteUser
```

المفروض فقط admin يقدر يستخدمه.

---

## السيناريو الطبيعي

المستخدم العادي لا يرى هذا الزر في الواجهة.

لكن…

---

## 🔥 الهجوم

المهاجم يلتقط الطلب ويرسله يدويًا:

```http
POST /api/admin/deleteUser
Authorization: Bearer USER_TOKEN
Content-Type: application/json

{
  "user_id": 123
}
```

---

## ❌ إذا السيرفر نفّذ العملية = BFLA

لماذا؟

لأن السيرفر لم يتحقق من صلاحية الدور (role).

---

# ثالثًا: فهم HTTP في سياق BFLA

خلينا نفكك الطلب.

---

## 🔹 Request

```http
POST /api/admin/deleteUser HTTP/1.1
Host: example.com
Authorization: Bearer USER_TOKEN
Content-Type: application/json

{
  "user_id": 123
}
```

### ماذا يحدث هنا؟

- المستخدم authenticated ✅
    
- لكن هل هو admin؟ ❌ (المشكلة هنا)
    

---

## 🔹 Response السليم

المفروض يرجع:

```http
HTTP/1.1 403 Forbidden
```

---

## 🔹 Response الضعيف (المصاب)

```http
HTTP/1.1 200 OK
```

→ هنا عندك BFLA 🔥

---

# رابعًا: لماذا تحدث BFLA؟

الأسباب الشائعة جدًا:

1. الاعتماد على إخفاء الزر في الواجهة فقط
    
2. عدم التحقق من role في backend
    
3. ثقة زائدة في الـ client
    
4. endpoints مخفية لكنها غير محمية
    
5. misconfigured RBAC
    

---

# خامسًا: كيف يفكر محترف الباغ بونتي لاكتشاف BFLA 🧠

## 🎯 القاعدة الذهبية

> أي endpoint يبدو إداري = جربه

---

## الأماكن الخطيرة

ابحث عن كلمات مثل:

```text
/admin
/manage
/delete
/update
/create
/internal
/moderator
```

---

## أمثلة endpoints مشبوهة

```http
POST /api/admin/createUser
DELETE /api/users/123
PUT /api/user/role
POST /api/internal/export
```

---

# سادسًا: منهجية اكتشاف BFLA (عملية جدًا)

هذه workflow حقيقية يستخدمها المحترفون.

---

## المرحلة 1: Recon للـ API

باستخدام Burp Proxy التقط كل:

- POST
    
- PUT
    
- PATCH
    
- DELETE
    

خصوصًا.

---

## المرحلة 2: صنّف المستخدمين

أنشئ حسابين:

- user عادي
    
- admin (إن أمكن)
    

---

## المرحلة 3: ابحث عن وظائف مخفية

اسأل نفسك دائمًا:

- هل يوجد زر مخفي؟
    
- هل يوجد endpoint غير مستخدم؟
    
- هل الواجهة تمنع لكن الـ API يسمح؟
    

---

## المرحلة 4: إعادة الإرسال اليدوي

### الخطوة الذهبية

1. التقط request مهم
    
2. أرسله إلى Repeater
    
3. أعد إرساله بحساب user
    

---

## المرحلة 5: تحليل الرد

### النتائج

- 403 → محمي
    
- 401 → يحتاج auth
    
- 200 → 🎯 احتمال BFLA
    

---

# سابعًا: أدوات قوية لاكتشاف BFLA

## 👑 الأدوات الأساسية

### 🔥 Burp Suite

استخدم:

- Proxy
    
- Repeater
    
- Logger
    
- Comparer
    

---

### 🔥 Autorize

ممتاز لمقارنة صلاحيات المستخدمين.

---

### 🔥 Burp Intruder

لاكتشاف endpoints مخفية.

---

### 🔥 ffuf أو dirsearch

لعمل endpoint discovery.

مثال:

```bash
ffuf -u https://target.com/api/FUZZ -w wordlist.txt
```

---

# ثامنًا: Wordlists مفيدة للـ BFLA

استخدم كلمات مثل:

```text
admin
administrator
manage
internal
private
staff
moderator
superuser
backend
console
```

---

# تاسعًا: حيل متقدمة يستخدمها المحترفون 🔥

## 🧠 الحيلة 1: غيّر الـ HTTP method

أحيانًا:

- GET محمي
    
- POST مفتوح
    

جرب دائمًا:

- GET
    
- POST
    
- PUT
    
- PATCH
    
- DELETE
    

---

## 🧠 الحيلة 2: العب بالـ roles في JSON

أحيانًا تجد:

```json
{
  "role": "user"
}
```

جرّب:

```json
{
  "role": "admin"
}
```

---

## 🧠 الحيلة 3: endpoints غير موثقة

ابحث عن:

- mobile API
    
- old API versions
    
- internal endpoints
    

---

## 🧠 الحيلة 4: لا تثق في الواجهة

قاعدة ذهبية:

> ما مخفي في UI ليس بالضرورة محمي في API

---

# عاشرًا: ماذا تقرأ لتتقن BFLA

ابحث في التقارير عن:

- "Broken Function Level Authorization"
    
- "Privilege escalation API"
    
- "Unauthorized admin access"
    

---

# 🔥 خطة تدريب عملية لك

إذا تريد احتراف BFLA:

## الأسبوع 1

- endpoint discovery
    
- فهم roles
    

---

## الأسبوع 2

- التدريب على labs
    
- استخدام Autorize
    

---

## الأسبوع 3

- قراءة writeups يوميًا
    
- تدريب على targets حقيقية
    

---

---

# ✅ الخطوة التالية

لرفع مستواك بسرعة، اختر:

1. 🧪 لاب عملي حقيقي لاكتشاف BFLA خطوة بخطوة
    
2. 🎯 مقارنة عميقة بين BOLA و BFLA مع أمثلة واقعية
    
3. 🔥 إعداد Burp احترافي لاكتشاف authorization bugs
    
4. 📚 أفضل labs للتدرب مرتبة من السهل للصعب
    

اكتب الرقم ونبدأ تدريب المحترفين 🚀