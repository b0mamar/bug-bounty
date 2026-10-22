> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/02-bfla-broken-function-level/README|📁 02-bfla-broken-function-level]]

---

## الدليل الشامل لصيد ثغرات BFLA: من الاستطلاع إلى الإبلاغ

بعد أن أتقنت منهجية البحث عن ثغرات BOLA، حان الوقت للانتقال إلى المستوى الأعلى: **ثغرات BFLA (Broken Function Level Authorization)**. هذه الثغرة أكثر خطورة لأنها تسمح للمهاجم بتنفيذ إجراءات (Functions) بدلاً من مجرد عرض بيانات.

---

### **الجزء الأول: فهم ثغرة BFLA (الأساس النظري)**

#### **1.1. ما هي ثغرة BFLA؟**

BFLA هي اختصار لـ **Broken Function Level Authorization**، وتعني بالعربية **"التحكم المكسور في صلاحيات الوظائف"** . تحدث هذه الثغرة عندما يتمكن مستخدم من الوصول إلى وظائف (Functions) أو نقاط نهاية (Endpoints) يجب أن تكون مقصورة على صلاحيات أعلى .

**مثال بسيط:**
- موقع تجارة إلكترونية لديه نقطة نهاية `GET /api/orders/123` لعرض الطلبات (مسموح للجميع)
- نفس نقطة النهاية تدعم أيضاً دالة `DELETE` لحذف الطلبات (مسموح فقط للمسؤولين)
- إذا استطاع مستخدم عادي تغيير الطلب من `GET` إلى `DELETE` وحذف أي طلب → هذه ثغرة BFLA .

#### **1.2. الفرق بين BOLA و BFLA (مهم جداً)**

| المعيار | BOLA | BFLA |
|---------|------|------|
| **الهدف** | الوصول إلى **بيانات** الآخرين (Objects) | تنفيذ **إجراءات** غير مصرح بها (Functions)  |
| **السيناريو** | تغيير معرف المستخدم في الرابط لترى بياناته | تغيير دالة HTTP أو نقطة نهاية لتنفيذ أمر إداري  |
| **التأثير** | تسريب بيانات (قراءة) | تعديل، حذف، إنشاء (كتابة)  |
| **التشبيه** | موظف بنك يطلع على حساب زميله | عميل بنك يحول أموال أو يعدل فائدة  |

#### **1.3. أنواع BFLA**

1. **صعودي (Vertical Privilege Escalation):** مستخدم عادي يصل إلى وظائف المسؤول .
2. **أفقي (Horizontal Privilege Escalation):** مستخدم من نفس الصلاحية ينفذ إجراءات على حساب مستخدم آخر (مثل تعديل طلب زميله) .
3. **تجاوز الدوال (Function Bypass):** الوصول إلى دوال مخفية أو غير موثقة .

---

### **الجزء الثاني: المنهجية العملية للبحث عن BFLA**

#### **المرحلة 1: التحضير وجمع المعلومات**

##### **الخطوة 1.1: فهم الأدوار والصلاحيات (Roles & Permissions)**

قبل أي شيء، يجب أن تفصل أدوار المستخدمين في التطبيق :

| الدور | الصلاحيات المفترضة |
|-------|---------------------|
| **مستخدم عادي** | عرض بياناته فقط، إنشاء طلبات، تعديل ملفه الشخصي |
| **مستخدم مميز (Premium)** | صلاحيات إضافية (مثل تقارير متقدمة) |
| **مشرف (Moderator)** | إدارة المحتوى، حظر مستخدمين |
| **مسؤول (Admin)** | كل شيء (إدارة المستخدمين، إعدادات النظام، حذف أي شيء) |

**ماذا تحتاج:**
- أنشئ **ثلاثة حسابات** على الأقل (عادي، مميز، مسؤول) إن أمكن .
- سجل توكنات المصادقة لكل حساب.

##### **الخطوة 1.2: بناء خريطة الوظائف (Function Map)**

من نتائج الاستطلاع (Recon) التي لديك، استخرج كل نقاط النهاية التي تمثل **وظائف** وليس مجرد بيانات :

```bash
# ابحث عن كلمات تدل على وظائف إدارية أو حساسة
cat all_urls.txt | grep -iE "(admin|delete|update|create|add|remove|ban|suspend|promote|demote|config|setting|role|permission|user-management|system|import|export|backup|restore|migrate|execute)" > sensitive_functions.txt

# ابحث عن دوال HTTP مختلفة على نفس نقاط النهاية
cat all_urls.txt | grep -E "(api|rest|v[0-9])" | sort -u | while read url; do
    echo "GET: $url"
    echo "POST: $url"
    echo "PUT: $url"
    echo "DELETE: $url"
    echo "PATCH: $url"
done > function_candidates.txt
```

##### **الخطوة 1.3: اكتشاف نقاط نهاية إدارية مخفية**

استخدم ffuf لاكتشاف مسارات إدارية غير موثقة :

```bash
# قوائم كلمات للمسارات الإدارية
ffuf -u https://api.target.com/FUZZ -w /path/to/admin_wordlist.txt -H "Authorization: Bearer <token_user>" -ac

# قوائم كلمات شائعة: admin, administrator, root, superuser, manager, moderator, dashboard, control, panel, console, backend, internal, private, staff, employee
```

---

#### **المرحلة 2: اختبار BFLA اليدوي (Manual Testing)**

##### **الخطوة 2.1: اختبار تغيير دوال HTTP (HTTP Method Manipulation)**

هذه أكثر تقنيات BFLA شيوعاً :

1.  خذ نقطة نهاية تعمل مع `GET` (مثل `/api/users/123`).
2.  في Burp Repeater، جرب تغيير الدالة:
    - `GET /api/users/123` ← `DELETE /api/users/123`
    - `GET /api/users/123` ← `PUT /api/users/123` (مع جسم بسيط)
    - `GET /api/users/123` ← `POST /api/users/123` (مع جسم بسيط)
    - `GET /api/users/123` ← `PATCH /api/users/123` (مع جسم بسيط)
3.  **التحليل:**
    - إذا استجاب الخادم بـ `200` أو `201` أو `204`، هذا مؤشر قوي على BFLA .
    - إذا استجاب بـ `403` أو `405`، قد يكون محمياً (لكن جرب الخطوات التالية).

**مثال واقعي من New Relic:** باحث استخدم طلب `GET` من جلسة عادية وعدّله ليصبح `POST` يشبه طلب المسؤول، ونجح في إنشاء تنبيهات دون صلاحية .

##### **الخطوة 2.2: اختبار تغيير المسار (Path Manipulation)**

إذا وجدت نقطة نهاية للمستخدمين العاديين، جرب الوصول إلى مسارات إدارية مشابهة :

| المسار العادي | المسار الإداري المحتمل |
|---------------|------------------------|
| `/api/user/profile` | `/api/admin/users` |
| `/api/orders/view` | `/api/admin/orders/delete` |
| `/api/dashboard` | `/api/internal/dashboard` |
| `/api/v1/feedback` | `/api/v1/admin/feedback/delete` |

**مثال عملي:**
- منصة تعليمية: `GET /student/dashboard` ← جرب `GET /instructor/dashboard` .

##### **الخطوة 2.3: اختبار تجاوز صلاحيات على نفس المسار (Function-Level Bypass)**

في بعض الأحيان، نفس نقطة النهاية تدعم عدة وظائف بمستويات صلاحيات مختلفة .

```bash
# مثال: نقطة نهاية لإدارة المستخدمين
POST /api/users/create      # إنشاء مستخدم (مسموح للمسؤول فقط)
POST /api/users/update      # تحديث مستخدم (مسموح للمسؤول فقط)
GET /api/users/list         # عرض قائمة المستخدمين (مسموح للمسؤول فقط)
```

**طريقة الاختبار:**
1.  جرب الوصول إلى هذه النقاط بتوكن مستخدم عادي.
2.  جرب تعديل الباراميترات:
    - `POST /api/users/create` بجسم `{"username": "attacker", "role": "admin"}` .
    - `POST /api/users/update` بجسم `{"user_id": 123, "role": "admin"}`.

##### **الخطوة 2.4: اختبار معاملات الدُفعات (Batch Operations)**

نقاط النهاية التي تسمح بعمليات جماعية غالباً ما تفتقر للتحقق من الصلاحية :

```json
POST /api/batch
{
    "operations": [
        {"method": "DELETE", "path": "/users/123"},
        {"method": "DELETE", "path": "/users/456"}
    ]
}
```

**جرب:**
- أضف عمليات إدارية إلى القائمة.
- حاول تنفيذ عمليات على مستخدمين آخرين.

##### **الخطوة 2.5: اختبار دوال الاستيراد والتصدير (Import/Export Functions)**

هذه الوظائف خطيرة جداً لأنها تسمح بتسريب كميات كبيرة من البيانات :

- `GET /api/export/all`
- `GET /api/export/users`
- `POST /api/import`
- `GET /api/backup`

**جرب:**
- الوصول إليها بتوكن مستخدم عادي.
- تغيير `export` إلى `export_admin` أو `export_full`.

##### **الخطوة 2.6: استخدام أداة Autorize لاكتشاف BFLA**

كما استخدمتها مع BOLA، يمكنك استخدامها مع BFLA :

1.  في إعدادات Autorize، ضع توكن **المسؤول**.
2.  فعّل "Auto Scanner".
3.  تصفّح التطبيق بحساب **المستخدم العادي**.
4.  أي طلب يظهر باللون **الأخضر** يعني أن المستخدم العادي يمكنه الوصول لوظيفة كانت مفترضة للمسؤول فقط.

**تعديل بسيط:** يمكنك أيضاً عكس الأدوار: استخدم توكن المستخدم العادي في Autorize، وصفح بحساب المسؤول. أي طلب ينجح باللون الأخضر يعني أن المسؤول لديه صلاحيات زائدة؟ لا، هذا طبيعي. لكن إذا فشل بعض طلبات المسؤول (أحمر)، فقد يعني أن بعض الوظائف الإدارية لا تعمل حتى للمسؤول (خطأ في الإعدادات).

---

#### **المرحلة 3: الاختبار المتقدم (Advanced BFLA)**

##### **الخطوة 3.1: اختبار GraphQL BFLA**

في GraphQL، قد تكون الدوال مخفية في الاستعلامات :

1.  استخدم استبطان (Introspection) لاكتشاف كل الدوال المتاحة:
    ```graphql
    query {
      __schema {
        mutationType {
          fields {
            name
            args {
              name
              type {
                name
              }
            }
          }
        }
      }
    }
    ```
2.  ابحث عن دوال خطيرة مثل `deleteUser`، `createAdmin`، `updateRole`.
3.  جرب تنفيذها بتوكن مستخدم عادي.

##### **الخطوة 3.2: اختبار WebSocket BFLA**

إذا كان التطبيق يستخدم WebSockets للتحكم الفوري :
1.  في WebSockets History، ابحث عن رسائل تحتوي على أوامر (Commands).
2.  جرب تعديل الأمر لشيء إداري:
    - أرسل `{"action": "send_message", "to": 123}`.
    - غيّر إلى `{"action": "delete_user", "user_id": 123}`.

##### **الخطوة 3.3: استغلال كشف البيانات الزائد (EDE) لاكتشاف وظائف مخفية**

أثناء تحليل الاستجابات، ابحث عن روابط أو إشارات لوظائف إدارية :

```json
{
  "user": {
    "id": 123,
    "name": "John",
    "links": {
      "self": "/api/users/123",
      "admin": "/api/admin/users/123",
      "delete": "/api/users/123/delete"
    }
  }
}
```

هنا، المستخدم العادي يرى رابط "delete" رغم أنه لا يجب أن يراه. جرب الوصول إليه.

---

#### **المرحلة 4: التوثيق وكتابة التقرير (Reporting)**

##### **الخطوة 4.1: سجل كل خطوة بدقة**

```
## الثغرة: BFLA في نقطة نهاية /api/admin/users/delete

الوصف: يمكن للمستخدم العادي حذف أي مستخدم آخر عبر تغيير دالة HTTP من GET إلى DELETE.

الخطوات:
1. سجل دخولك بحساب مستخدم عادي (user@example.com) واحصل على التوكن.
2. أرسل الطلب التالي:
   GET /api/users/123 HTTP/1.1
   Authorization: Bearer <token_user>
3. في Repeater، غيّر الدالة إلى DELETE:
   DELETE /api/users/123 HTTP/1.1
   Authorization: Bearer <token_user>
4. لاحظ استجابة 200 OK مع رسالة "User deleted successfully".

الدليل: [لقطة شاشة]

التأثير: يمكن للمهاجم حذف أي مستخدم في النظام، بما في ذلك المسؤولين، مما يؤدي إلى تعطيل كامل للتطبيق.

الإصلاح: يجب التحقق من صلاحية المستخدم لكل وظيفة على حدة، وليس فقط لكل مورد.
```

##### **الخطوة 4.2: أظهر التأثير الحقيقي (Impact)**

BFLA غالباً ما تكون **حرجة (Critical)** لأنها تسمح بتنفيذ إجراءات :

- **حذف:** يمكن للمهاجم حذف أي مستخدم أو طلب.
- **تعديل:** يمكن تغيير صلاحيات المستخدمين أو تعديل بيانات حساسة.
- **إنشاء:** يمكن إنشاء حسابات مسؤول جديدة.
- **تصدير:** يمكن سرقة قاعدة البيانات كاملة عبر وظائف التصدير.

---

#### **المرحلة 5: أتمتة اختبار BFLA**

##### **سكربت Python بسيط لاختبار دوال HTTP:**

```python
import requests
import concurrent.futures

# الإعدادات
base_url = "https://api.target.com/api/users/"
token_user = "Bearer eyJhbGciOiJ..."
user_ids = [123, 456, 789]  # معرفات صالحة

headers = {
    "Authorization": token_user,
    "Content-Type": "application/json"
}

methods = ["GET", "POST", "PUT", "DELETE", "PATCH"]

def test_bfla(user_id):
    url = f"{base_url}{user_id}"
    for method in methods:
        if method == "GET":
            response = requests.get(url, headers=headers)
        elif method == "POST":
            response = requests.post(url, headers=headers, json={"test": "data"})
        elif method == "PUT":
            response = requests.put(url, headers=headers, json={"test": "data"})
        elif method == "DELETE":
            response = requests.delete(url, headers=headers)
        elif method == "PATCH":
            response = requests.patch(url, headers=headers, json={"test": "data"})
        
        # إذا نجح DELETE أو PUT (200, 204) هذا مشبوه جداً
        if response.status_code in [200, 201, 204]:
            print(f"[!] BFLA Candidate: {method} {url} returned {response.status_code}")

# تشغيل متعدد الخيوط
with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    executor.map(test_bfla, user_ids)
```

##### **استخدام Burp Intruder لاختبار دوال HTTP:**

1.  أرسل طلب `GET /api/users/123` إلى Intruder.
2.  في Positions، حدد `GET` كموضع للتخمين.
3.  في Payloads، أضف قائمة بالدوال: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.
4.  شغّل الهجوم وركز على النتائج غير المتوقعة (200, 204).

---

### **المرحلة 6: قائمة مرجعية (Checklist) للبحث عن BFLA**

| ✔️ | المهمة |
|----|--------|
|  | فهمت أدوار المستخدمين في التطبيق (عادي، مميز، مسؤول) |
|  | أنشأت ثلاثة حسابات على الأقل وسجلت توكناتها |
|  | جمعت كل نقاط النهاية التي تمثل وظائف (من الاستطلاع) |
|  | استخدمت ffuf لاكتشاف مسارات إدارية مخفية |
|  | اختبرت تغيير دوال HTTP (GET ← DELETE) على كل نقطة نهاية |
|  | اختبرت الوصول إلى مسارات إدارية مشابهة (/user ← /admin) |
|  | اختبرت دوال إنشاء وتحديث المستخدمين (create/update) |
|  | اختبرت وظائف التصدير والاستيراد (export/import) |
|  | استخدمت Autorize مع توكن المسؤول لاكتشاف BFLA |
|  | حللت استجابات GraphQL واستخدمت الاستبطان |
|  | راجعت WebSockets History للأوامر الإدارية |
|  | وثقت كل ثغرة بدقة مع خطوات إعادة الإنتاج |

---

### **نصائح ذهبية من الخبراء**

1.  **BFLA أخطر من BOLA:** لأنها تسمح بتنفيذ إجراءات وليس مجرد عرض بيانات .
2.  **جرب كل دوال HTTP:** المطورون أحياناً يحمون `GET` وينسون `DELETE` .
3.  **ابحث عن الوظائف المنسية:** نقاط النهاية القديمة (`/v1/deleteUser`) غالباً ما تكون غير محمية .
4.  **استخدم معرفات من حسابك فقط:** لا تجرب على مستخدمين حقيقيين أبداً .
5.  **لا تهمل 403:** أحياناً يكون 403 مجرد واجهة، وجرب طرقاً مختلفة (إضافة رؤوس، تغيير contentType) قد تتجاوزه.
6.  **اقرأ تقارير HackerOne:** ابحث عن تقارير BFLA المنشورة لترى كيف اكتشفها الآخرون.

---

### **الخلاصة النهائية**

الآن لديك منهجية متكاملة للبحث عن ثغرات BFLA. تذكر دائماً:

- **BFLA = وظائف (Functions)** | **BOLA = بيانات (Data)** .
- استخدم حسابين (عادي ومسؤول) لاكتشاف الفجوات في الصلاحيات.
- ركز على دوال HTTP المختلفة والمسارات الإدارية المخفية.
- وثّق كل شيء بدقة لأن BFLA غالباً ما تكون حرجة وتستحق مكافآت عالية.

ابدأ بتطبيق هذه المنهجية على تطبيقات التدريب مثل OWASP Juice Shop  و crAPI ، ثم انتقل إلى البرامج الحقيقية. بالتوفيق في صيد أول ثغرة BFLA!