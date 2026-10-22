> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/03-websockets/README|📁 03-websockets]]

---

## شرح WebSockets: دليل كامل للمبتدئين حتى الاحتراف

قبل أن نشرع في استكشاف ثغرات WebSockets، يجب أن تفهم ما هي WebSockets بالضبط. هذا الفصل سيشرح لك المفهوم من الصفر حتى تتمكن من فهم الثغرات بعمق.

---

### **الجزء الأول: ما هي WebSockets؟ (شرح مبسط جداً)**

#### **1.1. المشكلة التي حلها WebSockets**

تخيل أنك تفتح تطبيق دردشة مثل WhatsApp Web. كيف يعرف التطبيق أن هناك رسالة جديدة وصلتك؟ هناك طريقتان تقليديتان:

**الطريقة الأولى (HTTP التقليدي):**
- متصفحك يسأل الخادم كل ثانية: "هل هناك رسائل جديدة؟"
- الخادم يجيب: "لا" ... ثم يسأل مرة أخرى ... وهكذا
- هذا يسبب **إهدار كبير في الموارد** (آلاف الطلبات الفارغة)

**الطريقة الثانية (Long Polling):**
- متصفحك يسأل الخادم: "هل هناك رسائل جديدة؟"
- الخادم ينتظر ... ينتظر ... حتى تأتي رسالة جديدة ثم يرد
- هذا أفضل لكنه لا يزال غير مثالي

**حل WebSockets:**
- متصفحك يقول للخادم: "هيا نفتح قناة اتصال دائمة ثنائية الاتجاه"
- الخادم يوافق، وتُفتح القناة
- أي وقت، الخادم يرسل البيانات مباشرة للمتصفح بدون أن يسأل!
- وأي وقت، المتصفح يرسل للخادم بدون طلبات HTTP جديدة

#### **1.2. تشبيه بسيط لفهم الفرق**

| HTTP العادي | WebSockets |
|-------------|------------|
| مثل إرسال رسالة بريدية: تكتب رسالة، ترسلها، تنتظر الرد | مثل مكالمة هاتفية: تفتح خط اتصال مستمر وتتحدث في أي وقت |
| كل طلب مستقل (Stateless) | اتصال مستمر (Stateful) |
| يصلح للمواقع العادية (صفحات، صور) | يصلح للتطبيقات الحية (دردشة، ألعاب، أسعار الأسهم) |

---

### **الجزء الثاني: كيف تعمل WebSockets عملياً؟**

#### **2.1. عملية "المصافحة" (Handshake)**

WebSocket لا يبدأ من لا شيء. يبدأ كـ **طلب HTTP عادي**، ثم يتحول إلى WebSocket.

**الخطوة 1: طلب ترقية (Upgrade Request)**
المتصفح يرسل طلب HTTP خاصاً:

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket           // يقول: أريد الترقية إلى WebSocket
Connection: Upgrade          // يؤكد: نعم، ترقية
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==  // مفتاح أمان عشوائي
Sec-WebSocket-Version: 13    // إصدار البروتوكول
```

**الخطوة 2: استجابة قبول الترقية**
الخادم يوافق ويرد:

```http
HTTP/1.1 101 Switching Protocols  // 101 يعني: تم التبديل!
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=  // تأكيد المفتاح
```

**الخطوة 3: الآن WebSocket مفتوح!**
بعد هذه اللحظة، البروتوكول يتحول من HTTP إلى WebSocket. الاتصال الآن مفتوح ثنائي الاتجاه.

#### **2.2. كيف تبدو رسائل WebSocket؟**

بعد فتح القناة، البيانات ترسل في **إطارات (Frames)** وليس طلبات HTTP:

```javascript
// المتصفح يرسل للخادم
ws.send("Hello server!")

// الخادم يرسل للمتصفح
ws.onmessage = function(event) {
  console.log("Received:", event.data)
}
```

الرسائل لا تحتوي على headers أو method أو status codes. هي مجرد بيانات خام.

---

### **الجزء الثالث: الفرق الجوهري بين HTTP و WebSockets من منظور أمني**

| الميزة | HTTP | WebSockets |
|--------|------|------------|
| **المصادقة** | في كل طلب (Authorization header) | مرة واحدة عند opening handshake |
| **الجلسات** | كل طلب مستقل (stateless) | اتصال مستمر (stateful) |
| **الرؤوس (Headers)** | موجودة في كل طلب | لا توجد بعد الفتح |
| **التاريخ (History)** | مسجل في كل طلب | لا يُسجل |
| **الـ Referer** | موجود | لا يوجد |
| **التخزين المؤقت (Caching)** | ممكن | غير ممكن |
| **الـ Logs** | كل طلب يُسجل | الرسائل قد لا تُسجل |

هذه الاختلافات تجعل WebSockets **أكثر صعوبة في الاختبار** لكن أيضاً **أكثر عرضة لثغرات معينة**.

---

### **الجزء الرابع: أين تستخدم WebSockets؟ (أمثلة واقعية)**

#### **4.1. تطبيقات الدردشة (Chat)**
- WhatsApp Web, Facebook Messenger, Slack
- كل رسالة ترسل فوراً دون انتظار

#### **4.2. الألعاب متعددة اللاعبين**
- تحديثات موقع اللاعبين في الوقت الحقيقي
- حركات الخصوم تظهر فوراً

#### **4.3. الأسواق المالية والأسهم**
- تحديث أسعار الأسهم كل جزء من الثانية
- منصات تداول العملات الرقمية

#### **4.4. الإشعارات الفورية (Notifications)**
- إشعارات وسائل التواصل
- تنبيهات البريد الإلكتروني الجديد

#### **4.5. التعاون الجماعي (Collaboration)**
- Google Docs (عند الكتابة مع آخرين)
- لوحات Trello (تحديثات فورية)

#### **4.6. إنترنت الأشياء (IoT)**
- تحديثات حية من أجهزة الاستشعار
- التحكم عن بعد في الأجهزة

---

### **الجزء الخامس: كيف ترى WebSockets في Burp Suite؟**

#### **5.1. في Burp Suite**
1. افتح Burp وProxy
2. بعد فتح WebSocket، ستجد علامة تبويب جديدة: **WebSockets history**
3. هذه العلامة تعرض كل رسائل WebSocket

```http
# في HTTP history، ترى طلب الترقية فقط
GET /chat HTTP/1.1
Upgrade: websocket
Connection: Upgrade
[WebSocket] → Status: 101 Switching Protocols

# في WebSockets history، ترى كل الرسائل
[Outgoing] Hello server!
[Incoming] Welcome to the chat!
[Incoming] New message from John...
```

#### **5.2. الفرق بين HTTP و WebSockets في Burp**

| HTTP History | WebSockets History |
|--------------|---------------------|
| يعرض طلبات كاملة (headers + body) | يعرض فقط البيانات المرسلة والمستقبلة |
| يمكن إعادة إرسال الطلب (Repeater) | يمكن إعادة إرسال الرسائل (Repeater خاص) |
| يمكن تعديل الطلبات | يمكن تعديل الرسائل |
| سجل طويل | سجل مستمر (حتى إغلاق WebSocket) |

---

### **الجزء السادس: لماذا WebSockets مهمة في Bug Bounty؟**

#### **6.1. تحديات أمنية فريدة**

1. **المصادقة مرة واحدة** - بعد فتح WebSocket، لا توجد مصادقة على كل رسالة
2. **الـ Origin header** - قد لا يتم التحقق منه بشكل صحيح
3. **Cross-Site WebSocket Hijacking** - هجوم خاص يشبه CSRF
4. **تسريب Session ID** - قد يكون Session ID في رسائل WebSocket
5. **التحقق من الصلاحيات** - غالباً ما يُهمل في رسائل WebSocket

#### **6.2. لماذا هي كنز للباحثين؟**
- معظم الباحثين يركزون على HTTP ويهملون WebSockets
- الشركات غالباً ما تهمل اختبار WebSockets
- قد تجد ثغرات خطيرة جداً لم يكتشفها أحد

---

### **الجزء السابع: مثال عملي كامل (دردشة بسيطة)**

لنفترض أن هناك موقع دردشة يستخدم WebSockets:

**1. فتح الاتصال:**
```javascript
// في المتصفح
const ws = new WebSocket('wss://chat.target.com/ws');

ws.onopen = function() {
  console.log('Connected');
  ws.send('Hello everyone!');
};

ws.onmessage = function(event) {
  const msg = JSON.parse(event.data);
  console.log(`${msg.user}: ${msg.text}`);
};
```

**2. ما تراه في Burp:**
```
# HTTP History
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade

# WebSockets History
[Out] {"type": "message", "text": "Hello everyone!"}
[In]  {"user": "system", "text": "Welcome to the chat"}
[In]  {"user": "john", "text": "Hello new user!"}
```

**3. الثغرات المحتملة:**
- إذا لم يتحقق الخادم من المصادقة عند فتح WebSocket
- إذا كان Session ID في رسائل WebSocket مكشوفاً
- إذا كان بإمكانك إرسال رسائل وكأنك مستخدم آخر

---

### **الجزء الثامن: أدوات لاختبار WebSockets**

#### **8.1. في Burp Suite**
- **WebSockets History** - مراقبة الرسائل
- **WebSockets Repeater** - إعادة إرسال الرسائل المعدلة
- **WebSockets Intruder** - تخمين الرسائل (نادراً)

#### **8.2. في المتصفح (Developer Tools)**
1. افتح F12 → Network tab
2. ابحث عن طلبات `101 Switching Protocols`
3. انقر على WebSocket لرؤية كل الرسائل

#### **8.3. أدوات متخصصة**
- **wscat** (أداة سطر أوامر للـ WebSockets)
- **WebSocket King** (إضافة متصفح)
- **Simple WebSocket Client** (إضافة Chrome)

---

### **الخلاصة: ما تحتاج تذكره عن WebSockets**

1. **WebSocket = قناة اتصال دائمة** بين المتصفح والخادم
2. **يبدأ كـ HTTP ثم يتحول** إلى بروتوكول مختلف
3. **لا يوجد headers** بعد فتح القناة
4. **المصادقة تحدث مرة واحدة** (عند الفتح)
5. **في Burp، ستجد WebSockets history** منفصلة عن HTTP history
6. **أهم ثغرات WebSockets** تتعلق بالمصادقة والصلاحيات

الآن بعد أن فهمت الأساسيات، سننتقل إلى شرح كل ثغرة من ثغرات WebSockets بالتفصيل مع أمثلة عملية في Burp Suite.