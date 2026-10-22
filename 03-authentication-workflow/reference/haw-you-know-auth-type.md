> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/reference/README|📁 reference]]

---

ممتاز 👌  
السؤال الحقيقي للمحترف هو:  
**كيف أكتشف نظام الـ Authentication الذي يستخدمه الموقع من خلال الترافيك؟**

خلّينا نمشي عملياً بأسلوب تحليلي مثل ما تعمل في Burp.

---

# 🟢 الفكرة العامة

أنت لا تحتاج سورس كود.  
كل ما تحتاجه هو مراقبة:

- Request
    
- Response
    
- Headers
    
- Cookies
    

ومنها تستنتج كل شيء.

---

# 🟢 الخطوة 1: راقب Response بعد تسجيل الدخول

هذه أهم نقطة في التحليل.

## 🔷 مثال حقيقي — Session-Based

بعد login ترى:

```http
HTTP/1.1 200 OK
Set-Cookie: sessionid=abc123xyz; HttpOnly; Secure; SameSite=Lax
```

---

## 🧠 الاستنتاج

هذا الموقع يستخدم:

✅ Session-based auth  
❌ ليس JWT

لأن:

- السيرفر أرسل cookie
    
- session مخزنة على السيرفر
    

---

# 🟣 مثال حقيقي — JWT

بعد login ترى:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 🧠 الاستنتاج

الموقع يستخدم:

✅ Token-based auth  
✅ غالباً JWT

---

# 🟢 الخطوة 2: راقب الطلبات المحمية

اذهب لصفحة dashboard.

---

## 🔷 حالة Session-Based

سترى:

```http
GET /dashboard
Cookie: sessionid=abc123xyz
```

---

## 🧠 ماذا يعني؟

المتصفح يرسل cookie تلقائياً → Session auth.

---

---

## 🔷 حالة JWT في Header

سترى:

```http
GET /api/profile
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

---

## 🧠 ماذا يعني؟

- الموقع يستخدم Bearer token
    
- غالباً JWT
    

---

---

## 🔷 حالة JWT في Cookie

أحياناً ترى:

```http
Cookie: access_token=eyJhbGciOiJIUzI1NiIs...
```

---

## 🧠 الاستنتاج

JWT لكن مخزن في cookie.

⚠️ كثير من الباحثين يخطئون هنا.

---

# 🟢 الخطوة 3: فك التوكن بنفسك

إذا شككت أنه JWT:

انسخه وافتح jwt.io أو أي decoder.

---

## 🔷 إذا ظهر:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

و payload readable

👉 هذا JWT مؤكد.

---

# 🟢 الخطوة 4: كيف تعرف هل يوجد Refresh Token؟

راقب Response بعد login.

---

## 🔷 مثال

```json
{
  "access_token": "...",
  "refresh_token": "def50200..."
}
```

---

## أو في cookies

```http
Set-Cookie: refreshToken=def50200...; HttpOnly
```

---

## 🧠 الاستنتاج

النظام يستخدم:

✅ Access + Refresh flow

---

# 🟢 الخطوة 5: اكتشف مكان التخزين

مهم جداً في bug bounty.

افتح DevTools → Application.

---

## تحقق من:

### 🔹 Cookies

إذا وجدت التوكن هنا → cookie storage.

---

### 🔹 LocalStorage

إذا وجدت:

```js
localStorage.access_token
```

🔥 هذا غالباً ضعيف ضد XSS.

---

### 🔹 SessionStorage

أقل شيوعاً.

---

# 🟢 الخطوة 6: اكتشف هل الجلسة server-side أم stateless

---

## 🧪 اختبار عملي

### إذا حذفت cookie:

وسجلت الدخول مرة أخرى…

---

### حالة Session-based

ستتغير session id.

---

### حالة JWT

غالباً token مستقل.

---

---

# 🟢 جدول سريع للتشخيص

|ما تراه|ماذا يعني|
|---|---|
|Set-Cookie: sessionid|Session auth|
|Authorization: Bearer|Token auth|
|eyJhbGci...|JWT|
|refresh endpoint|Refresh flow|
|cookie فقط|غالباً stateful|
|بدون تخزين سيرفر|stateless|

---

# 🧠 عقلية المحترف (مهم جداً)

عند فحص أي موقع اسأل نفسك دائماً:

1. أين التوكن؟
    
2. كيف يُرسل؟
    
3. أين يُخزن؟
    
4. هل يوجد refresh؟
    
5. هل session server-side أم لا؟
    
6. ما مدة الصلاحية؟
    

---

# 🚀 تمرين لك الآن (مهم)

افتح أي موقع لديك صلاحية اختباره:

1. سجل دخول عبر Burp
    
2. أرسل لي (بدون بيانات حساسة):
    

- response بعد login
    
- request لصفحة محمية
    

وسأحلله لك مثل المحترفين 🔥