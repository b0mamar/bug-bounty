> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/reference/README|📁 reference]]

---

تمام — اختيارك تبدأ بـ **BOLA** خطوة ذكية جدًا في رحلة الـ Bug Bounty، لأنّها من أكثر ثغرات الـ API شيوعًا وخطورة.

سأبني لك الفهم بشكل تدريجي عملي:

---

# أولًا: فهم أساسيات HTTP Request و Response (الأساس قبل BOLA)

أي تواصل بين التطبيق والـ API يتم عبر بروتوكول HTTP.

## 1) الـ HTTP Request (الطلب)

هو الرسالة التي يرسلها العميل (المتصفح أو التطبيق) إلى السيرفر.

يتكوّن من:

### 🔹 سطر البداية (Request Line)

مثال:

```
GET /api/users/123 HTTP/1.1
```

المعنى:

- `GET` → نوع الطلب (method)
    
- `/api/users/123` → المسار (endpoint)
    
- `HTTP/1.1` → نسخة البروتوكول
    

---

### 🔹 الهيدرز (Headers)

مثال:

```
Host: example.com
Authorization: Bearer eyJhbGci...
Content-Type: application/json
```

وظيفتها: تعطي معلومات إضافية للسيرفر (توكن، نوع البيانات…).

---

### 🔹 البودي (Body) — اختياري

يظهر غالبًا في POST / PUT.

مثال:

```json
{
  "name": "Ahmed"
}
```

---

## 2) الـ HTTP Response (الاستجابة)

هي رد السيرفر.

### 🔹 سطر الحالة

مثال:

```
HTTP/1.1 200 OK
```

المعنى:

- 200 → نجح الطلب
    
- 403 → ممنوع
    
- 401 → غير مصرح
    
- 404 → غير موجود
    

---

### 🔹 الهيدرز

مثل:

```
Content-Type: application/json
```

---

### 🔹 البودي (البيانات المرجعة)

مثال:

```json
{
  "id": 123,
  "email": "user@example.com"
}
```

---

# ثانيًا: ما هي ثغرة BOLA؟

## 🔥 التعريف العلمي

**BOLA = Broken Object Level Authorization**

هي عندما يستطيع المستخدم الوصول إلى بيانات مستخدم آخر فقط بتغيير الـ ID في الـ API.

بالعربي المبسط:

> السيرفر يتحقق أنك مسجل دخول  
> لكنه لا يتحقق هل لك الحق في هذا الـ object

وهذا هو الخطأ القاتل.

---

## 🎯 مثال عملي بسيط

لنفترض عندك API:

```
GET /api/users/123
```

وأنت مستخدم رقم 123.

---

### ✅ الطلب الصحيح

```
GET /api/users/123
Authorization: Bearer YOUR_TOKEN
```

السيرفر يرجع بياناتك — طبيعي.

---

### ❌ طلب الهجوم (BOLA)

المهاجم يغيّر فقط الرقم:

```
GET /api/users/124
Authorization: Bearer YOUR_TOKEN
```

إذا رجع السيرفر بيانات المستخدم 124 → **BOOOOM 💥**

هذه BOLA.

---

# ثالثًا: لماذا تحدث BOLA؟

الأسباب الشائعة:

1. السيرفر يتحقق من authentication فقط
    
2. لا يوجد authorization على مستوى object
    
3. الثقة الزائدة في الـ client
    
4. استخدام IDs متسلسلة (1,2,3,4)
    

---

# رابعًا: كيف تفكر مثل باحث BOLA 🔥

## 🧠 القاعدة الذهبية

> أي ID تشوفه = جرّب تغييره

---

## الأماكن الخطيرة في الـ API

ركّز على:

### 🔴 في الـ path

```
/api/user/123
/api/order/456
/api/profile/789
```

---

### 🔴 في query params

```
/api/user?id=123
/api/orders?user_id=456
```

---

### 🔴 في JSON body

```json
{
  "user_id": 123
}
```

---

### 🔴 في headers أحيانًا

```
X-User-ID: 123
```

---

# خامسًا: منهجية اكتشاف BOLA (عملية)

سأعطيك workflow يستخدمه المحترفون:

---

## المرحلة 1: Recon للـ API

### الأدوات المهمة:

- Burp Suite
    
- Postman
    
- Chrome DevTools
    
- mitmproxy (للموبايل)
    

---

### ماذا تجمع؟

ابحث عن:

- endpoints فيها IDs
    
- UUIDs
    
- user_id
    
- account_id
    
- order_id
    

---

## المرحلة 2: رسم خريطة الـ endpoints

اعمل mapping مثل:

```
GET /api/users/{id}
GET /api/orders/{id}
PUT /api/profile/{id}
```

---

## المرحلة 3: اختبار التلاعب بالـ ID

### الطريقة الأساسية:

1. سجل بحساب A
    
2. التقط الطلب
    
3. غيّر الـ ID
    
4. أرسل الطلب
    

---

## المرحلة 4: تحليل الرد

### النتائج المحتملة:

#### ✅ 200 مع بيانات شخص آخر → ثغرة مؤكدة

#### ⚠️ 403 → محمي (جيد)

#### ⚠️ 404 → ربما مخفي (جرب أكثر)

---

# سادسًا: Wordlists مفيدة للـ BOLA

استخدمها في fuzzing:

---

## 🔹 IDs رقمية

جرب:

```
1
2
3
10
100
999
```

---

## 🔹 UUID

لو شفت UUID:

مثال:

```
550e8400-e29b-41d4-a716-446655440000
```

جرب:

- UUIDs من حساب آخر
    
- حذف أجزاء
    
- brute force (نادر ينجح)
    

---

## 🔹 مفاتيح شائعة

ابحث في JSON عن:

```
id
user_id
account_id
profile_id
owner_id
uid
```

---

# سابعًا: أدوات قوية لاكتشاف BOLA

## 🔥 الأدوات الأساسية

### 1️⃣ Burp Suite (الملك 👑)

استخدم:

- Proxy
    
- Repeater
    
- Intruder
    

---

### 2️⃣ Autorize (إضافة Burp)

ممتازة جدًا لـ BOLA.

فكرتها:

- تقارن رد المستخدم A مع B
    
- تكشف authorization bugs تلقائيًا
    

---

### 3️⃣ Burp Intruder

لـ fuzzing IDs.

---

### 4️⃣ Postman

للاختبار اليدوي السريع.

---

# ثامنًا: حيل متقدمة يستخدمها المحترفون

## 🧠 الحيلة 1: Horizontal vs Vertical

### Horizontal BOLA

مستخدم يصل لبيانات مستخدم آخر.

(الأشهر)

---

### Vertical BOLA

مستخدم عادي يصل لبيانات admin.

(أخطر 🔥)

---

## 🧠 الحيلة 2: جرّب كل الـ methods

لا تختبر GET فقط.

جرب:

- GET
    
- PUT
    
- PATCH
    
- DELETE
    

كثير من الشركات تحمي GET فقط!

---

## 🧠 الحيلة 3: لا تثق في 404

أحيانًا:

- 404 مزيف
    
- أو object مخفي
    

جرب:

- حساب آخر
    
- توقيت مختلف
    
- IDs كثيرة
    

---

# تاسعًا: تقارير حقيقية (مهم جدًا)

هذه أمثلة بحث عنها واقرأها:

---

## 🔍 ابحث عن هذه التقارير:

في HackerOne:

- "BOLA API vulnerability"
    
- "IDOR in API"
    
- "Broken Object Level Authorization"
    

---

## شركات اشتهرت بالثغرة:

- Shopify
    
- Uber
    
- Facebook
    
- Twitter
    

اقرأ writeups الخاصة بهم — ستتعلم بسرعة.

---

# 🔥 خطة تدريب لك (عملي)

إذا تريد احتراف BOLA:

## الأسبوع 1

- فهم HTTP جيدًا
    
- تعلم Burp Proxy
    
- التقاط requests
    

---

## الأسبوع 2

- التدريب على:
    
    - PortSwigger API labs
        
    - IDOR labs
        

---

## الأسبوع 3

- Autorize
    
- Intruder fuzzing
    
- قراءة writeups يوميًا
    

---

---

# ✅ الخطوة التالية (مهم)

إذا تريد تدريب عملي حقيقي، قل لي:

**هل تريد:**

1. 🎯 لاب عملي خطوة بخطوة لاكتشاف BOLA
    
2. 🧪 سيناريو واقعي نحاكي فيه bug bounty
    
3. 📚 أفضل labs على PortSwigger مرتبة من السهل للصعب
    
4. 🔥 setup احترافي في Burp لاكتشاف BOLA بسرعة
    

اختر رقمًا، ونبدأ تدريب محترفين 💪