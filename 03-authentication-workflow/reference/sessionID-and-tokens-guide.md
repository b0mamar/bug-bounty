> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/reference/README|📁 reference]]

---

تمام 🔥  
خلّينا الآن نحول كل الكلام النظري إلى **Workflow عملي حقيقي** يفهمك كيف تعمل Authentication و Session من أول ضغط Login إلى ما يصير المستخدم داخل النظام.

الفكرة: تمشي معي كأنك أنت الباحث وتراقب الترافيك.

---

# 🟢 Workflow عملي كامل: من Login إلى Session

سنفترض موقع عادي.

---

## 🔷 المرحلة 1: المستخدم يفتح صفحة تسجيل الدخول

المستخدم يزور:

```
GET /login
```

السيرفر يرد بصفحة HTML.

💡 هنا لا يوجد Auth بعد.

---

## 🔷 المرحلة 2: المستخدم يرسل بيانات الدخول

المستخدم يضغط Login:

```http
POST /api/login
Content-Type: application/json

{
  "email": "user@test.com",
  "password": "Password123"
}
```

---

## 🔷 ماذا يفعل السيرفر داخلياً؟

### 1️⃣ التحقق من المستخدم

السيرفر:

- يبحث في DB
    
- يقارن الهاش
    
- يتأكد الحساب فعال
    

إذا فشل → 401

إذا نجح → ننتقل.

---

### 2️⃣ إنشاء Session أو Token

هنا يتفرع الطريق 👇

---

# 🟢 السيناريو A: Session-Based Auth

(كثير في التطبيقات التقليدية)

---

## 🔷 ماذا يفعل السيرفر؟

### الخطوة 1: إنشاء Session في السيرفر

مثلاً في Redis:

```
session_id: abc123xyz
user_id: 45
expiry: +30min
```

---

### الخطوة 2: إرسال Cookie للمتصفح

السيرفر يرد:

```http
Set-Cookie: sessionid=abc123xyz; HttpOnly; Secure; SameSite=Lax
```

💡 المتصفح يخزنها تلقائياً.

---

## 🔷 المرحلة 3: المستخدم يزور صفحة محمية

المتصفح يرسل تلقائياً:

```http
GET /dashboard
Cookie: sessionid=abc123xyz
```

---

## 🔷 ماذا يفعل السيرفر الآن؟

### يتحقق من:

- هل session موجودة؟
    
- هل منتهية؟
    
- لمن تعود؟
    

إذا صحيحة → يسمح.

---

✅ هذه هي دورة حياة Session.

---

# 🟣 السيناريو B: JWT-Based Auth

(الأشهر في APIs الحديثة)

---

## 🔷 بعد نجاح تسجيل الدخول

السيرفر ينشئ JWT:

مثال مبسط:

```json
HEADER: { "alg": "HS256" }

PAYLOAD:
{
  "user_id": 45,
  "role": "user",
  "exp": 1712345678
}
```

ثم يوقعه بالـ secret.

---

## 🔷 السيرفر يرسله للعميل

مثلاً:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

أو داخل cookie.

---

## 🔷 المرحلة التالية: طلب محمي

العميل يرسل:

```http
GET /api/profile
Authorization: Bearer <JWT>
```

---

## 🔷 ماذا يفعل السيرفر؟

يفك التوكن ويتحقق من:

- signature ✅
    
- expiry ✅
    
- الصلاحيات ✅
    

إذا صحيح → يسمح.

---

✅ هذه دورة JWT.

---

# 🟢 أين تدخل MFA / OTP في الـ Workflow؟

عادة بعد كلمة المرور مباشرة.

---

## السيناريو

### الخطوة 1: Login صحيح

السيرفر يرد:

```json
{
  "status": "MFA_REQUIRED"
}
```

---

### الخطوة 2: المستخدم يرسل OTP

```http
POST /api/verify-otp

{
  "code": "742193"
}
```

---

### الخطوة 3: السيرفر يتحقق

إذا صحيح → يصدر session/JWT.

---

💡 مهم: قبل OTP المستخدم ليس fully authenticated.

---

# 🟢 أين تُخزن الأشياء فعلياً؟ (الصورة الكبيرة)

احفظها 👇

---

## على السيرفر

يوجد:

- users DB
    
- sessions (إذا Session-based)
    
- secrets
    
- OTP seeds
    

---

## على العميل

يوجد:

- cookies
    
- localStorage
    
- Authorization header
    

---

# 🟢 كيف تفكر كباحث أثناء الفحص؟ 🔥

عندما ترى Login اسأل نفسك:

---

## أسئلة أساسية

### 1️⃣ ماذا يرجع بعد login؟

- session cookie؟
    
- JWT؟
    
- كلاهما؟
    

---

### 2️⃣ أين يُخزن التوكن؟

- cookie؟
    
- localStorage؟
    
- header؟
    

---

### 3️⃣ هل يوجد expiry؟

---

### 4️⃣ هل يوجد rotation؟

---

### 5️⃣ هل يوجد MFA؟

---

### 6️⃣ هل يمكن إعادة استخدام التوكن؟

---

# 🟢 تمرين عملي لك (مهم جداً)

جرب على أي موقع لديك صلاحية اختباره:

---

## الخطوات

1️⃣ افتح Burp  
2️⃣ سجل دخول  
3️⃣ راقب response  
4️⃣ حدد:

- نوع التوكن
    
- مكان التخزين
    
- expiry
    
- flags للكوكي
    
- هل يوجد MFA
    

---

إذا فعلت هذا 20 مرة…

👉 ستفهم Auth بعمق حقيقي.

---

# 🚀 الخطوة القادمة

إذا أنت جاهز، قل لي:

> "نبدأ بخريطة ثغرات authentication"

وسأعطيك **Checklist هجومية احترافية** يستخدمها صيادو الباغ باونتي.