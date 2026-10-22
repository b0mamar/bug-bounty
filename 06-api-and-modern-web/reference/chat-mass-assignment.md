> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/reference/README|📁 reference]]

---

ممتاز — الآن دخلنا في ثغرتين مهمتين جدًا في عالم API:

- **Mass Assignment**
    
- **Excessive Data Exposure**
    

هاتان الثغرتان تظهران كثيرًا في تقارير الـ bug bounty، خصوصًا مع تطبيقات حديثة تعتمد على JSON.

سأشرح لك بعمق عملي كما طلبت 👇

---

# أولًا: Mass Assignment

## 🔥 التعريف الرسمي

**Mass Assignment** هي عندما يسمح الـ backend بتعديل خصائص حساسة لأنّه يربط (bind) كل الحقول القادمة من المستخدم مباشرة مع نموذج البيانات (model) بدون فلترة.

---

## 🧠 الفكرة ببساطة

> المستخدم يرسل حقول إضافية  
> والسيرفر يقبلها رغم أنها غير مسموحة

---

## 🎯 مثال واقعي

تخيل endpoint لتحديث الملف الشخصي:

```http
PUT /api/user/update
```

---

## الطلب الطبيعي

```json
{
  "name": "Ahmed",
  "email": "ahmed@test.com"
}
```

---

## 🔥 طلب الهجوم

المهاجم يضيف حقلًا مخفيًا:

```json
{
  "name": "Ahmed",
  "email": "ahmed@test.com",
  "role": "admin"
}
```

---

## ❌ إذا السيرفر حدّث الدور = Mass Assignment

Boom 💥

---

# لماذا تحدث؟

الأسباب التقنية الشائعة:

1. استخدام auto-binding في frameworks
    
2. عدم وجود allowlist للحقول
    
3. الثقة في input المستخدم
    
4. استخدام ORM بشكل غير آمن
    

---

# كيف يحدث في الكود (لفهم عميق)

مثال خطير (Node.js concept):

```js
user.update(req.body)
```

المشكلة:

> كل ما في body يتم حفظه

بدون فلترة.

---

# كيف تكتشف Mass Assignment (منهجية محترفين)

## 🎯 القاعدة الذهبية

> أي request فيه JSON قابل للتعديل = جرّب حقول إضافية

---

## المرحلة 1: التقط الطلبات القابلة للتعديل

ركز على:

- POST
    
- PUT
    
- PATCH
    

---

## المرحلة 2: ابحث عن الحقول الحساسة

جرب إضافتها يدويًا.

---

## 🔥 Wordlist قوية لـ Mass Assignment

استخدم هذه المفاتيح دائمًا:

```text
role
is_admin
isAdmin
admin
user_role
permission
permissions
is_staff
verified
account_type
balance
credit
```

---

## المرحلة 3: أرسل الطلب عبر Repeater

في Burp:

1. أضف الحقل
    
2. أرسل الطلب
    
3. راقب الرد
    
4. تحقق من التأثير الحقيقي
    

---

## المرحلة 4: تحقق خارجياً

لا تعتمد فقط على response.

تحقق:

- هل تغيرت الصلاحيات؟
    
- هل ظهر زر admin؟
    
- هل الحساب ترقى؟
    

---

# أدوات مفيدة

## 👑 Burp Suite

- Repeater (أساسي)
    
- Intruder (للتجريب الجماعي)
    

---

## 🔥 Param Miner (إضافة قوية)

تكتشف hidden parameters.

---

---

# ثانيًا: Excessive Data Exposure

هذه ثغرة مختلفة تمامًا 👇

---

## 🔥 التعريف الرسمي

هي عندما يعيد الـ API بيانات أكثر مما يحتاجه العميل.

---

## 🧠 الفكرة المبسطة

> السيرفر يرجع بيانات حساسة  
> والـ frontend يخفيها فقط

---

## 🎯 مثال واضح

طلب:

```http
GET /api/user/profile
```

---

## الرد الضعيف

```json
{
  "id": 123,
  "name": "Ahmed",
  "email": "ahmed@test.com",
  "password_hash": "$2b$10$...",
  "ssn": "123-45-6789",
  "is_admin": false
}
```

---

## ❌ المشكلة

الواجهة تعرض فقط:

- name
    
- email
    

لكن المهاجم يرى كل شيء في Burp.

→ هذه Excessive Data Exposure.

---

# لماذا تحدث؟

الأسباب الشائعة:

1. إرجاع object كامل من database
    
2. عدم استخدام DTO
    
3. الاعتماد على frontend للفلترة
    
4. استعجال المطورين 😅
    

---

# كيف تكتشفها باحتراف

## 🎯 القاعدة الذهبية

> اقرأ كل response بعين الشك

---

## المرحلة 1: التقط كل responses

خصوصًا:

- profile
    
- user
    
- account
    
- settings
    

---

## المرحلة 2: ابحث عن بيانات حساسة

---

## 🔥 كلمات مفتاحية خطيرة

ابحث في JSON عن:

```text
password
hash
token
secret
private
ssn
credit
card
internal
admin
```

---

## المرحلة 3: اسأل نفسك

- هل يحتاج المستخدم هذه البيانات؟
    
- هل تظهر في الواجهة؟
    
- هل هي حساسة؟
    

---

# أدوات مفيدة

## 👑 Burp Suite

- Proxy
    
- Logger
    
- Search
    

---

## 🔥 jq (لتحليل JSON)

مفيد عند responses كبيرة.

---

---

# الفرق السريع بين الثلاثة (مهم جدًا)

|الثغرة|المشكلة|أين الخطأ|
|---|---|---|
|BOLA|وصول لكائن غير مصرح|object|
|BFLA|تنفيذ وظيفة غير مصرح|function|
|Mass Assignment|تعديل حقول حساسة|input binding|
|Excessive Data Exposure|تسريب بيانات زائدة|response|

---

---

# 🔥 خطة تدريب احترافية لك

لو تريد إتقان Authorization & API bugs:

## الأسبوع القادم

تمرّن على:

1. PortSwigger API labs
    
2. قراءة writeups يوميًا
    
3. استخدام Autorize
    
4. fuzz hidden params
    

---

---

# ✅ الخطوة التالية (أوصي بها بشدة)

لرفع مستواك بسرعة كبيرة، اختر:

1. 🧪 لاب عملي يجمع BOLA + BFLA + Mass Assignment
    
2. 🎯 سيناريو Bug Bounty واقعي كامل
    
3. 🔥 setup إضافات Burp التي يستخدمها المحترفون
    
4. 📚 أفضل writeups API مرتبة من السهل للصعب
    

اكتب الرقم ونبدأ التدريب الحقيقي 🚀