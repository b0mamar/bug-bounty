> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[04-authorization-and-access-control/README|🛡️ التحكم بالوصول والصلاحيات]] / [[04-authorization-and-access-control/01-idor-and-bola/README|📁 01-idor-and-bola]]

---

## **منهجية BOLA بعد الاستطلاع: دليل عملي لاستغلال ثغرات BOLA خطوة بخطوة**

بما أنك أكملت مرحلة الاستطلاع (Recon) باستخدام أدوات Project Discovery، أصبح لديك الآن قائمة بالأصول والنطاقات والروابط. السؤال الأهم: **ماذا تفعل بهذه البيانات لتبدأ البحث عن ثغرات BOLA؟**

---

### **المرحلة 0: ماذا يجب أن تحصل عليه من الاستطلاع؟**

من الاستطلاع، يجب أن تكون لديك هذه الملفات الأساسية:

| الملف | المحتوى | مثال |
|-------|---------|------|
| `domains.txt` | جميع النطاقات الفرعية | `api.target.com`, `admin.target.com` |
| `open_ports.txt` | النطاقات مع المنافذ المفتوحة | `https://api.target.com:443`, `http://staging.target.com:8080` |
| `httpx_info.txt` | معلومات أساسية (العناوين، أكواد الحالة) | `https://api.target.com [200] [API Server]` |
| `all_urls.txt` | جميع الروابط التي تم جمعها (من Katana + URLfinder) | `https://api.target.com/users/123`, `https://api.target.com/api/orders?id=456` |

**الآن، لنبدأ التصفية والاختبار.**

---

### **المرحلة 1: تحليل وتصفية الروابط (URL Filtering & Analysis)**

#### **الخطوة 1.1: استخراج الروابط التي تحتوي على معرفات (IDs)**

ابحث عن الروابط التي تحتوي على أنماط شائعة للمعرفات (أرقام، GUIDs، أسماء). هذه هي الأهداف الأولى لاختبار BOLA.

```bash
# البحث عن أرقام متسلسلة في الروابط
cat all_urls.txt | grep -E "/[0-9]{1,6}" | grep -E "(user|order|id|profile|account|item|product|file|document)" > potential_ids_in_path.txt

# البحث عن GUIDs (UUIDs)
cat all_urls.txt | grep -E "/[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}" > potential_uuids.txt

# البحث عن باراميترات استعلام تحتوي على معرفات
cat all_urls.txt | grep -E "\?.*(id|user|account|order|profile|item|product|file|document)=" > potential_params.txt

# البحث عن روابط تحتوي على كلمات API مفتاحية
cat all_urls.txt | grep -E "(api|rest|graphql|v[0-9]|internal|private|admin|user|profile|account|order)" > api_endpoints.txt
```

#### **الخطوة 1.2: استخراج نقاط النهاية الفريدة (Unique Endpoints)**

لنحصل على هيكل نقاط النهاية بدون المعرّفات المحددة، حتى نعرف المسارات التي نريد اختبارها.

```bash
# استخراج المسار فقط مع تجاهل الأرقام في الرابط
cat all_urls.txt | grep -E "/[0-9]{1,6}" | sed -E 's|/[0-9]{1,6}(/|$)||g' | sort -u > unique_endpoints_with_ids.txt

# مثال:
# الرابط الأصلي: https://api.target.com/api/users/123/orders/456
# الناتج: https://api.target.com/api/users/orders
```

#### **الخطوة 1.3: البحث عن ملفات Swagger / OpenAPI**

هذه الملفات تعطيك خريطة كاملة للـ API.

```bash
# من قائمة النطاقات
cat domains.txt | while read domain; do
    echo "https://$domain/swagger.json"
    echo "https://$domain/api-docs"
    echo "https://$domain/openapi.json"
    echo "https://$domain/graphql"
    echo "https://$domain/v1/swagger.json"
done > swagger_candidates.txt

# فحص الروابط
cat swagger_candidates.txt | httpx -status-code -mc 200 -o swagger_found.txt
```

#### **الخطوة 1.4: البحث عن GraphQL**

```bash
cat domains.txt | while read domain; do
    echo "https://$domain/graphql"
    echo "https://$domain/graphiql"
    echo "https://$domain/v1/graphql"
done | httpx -status-code -mc 200 -o graphql_found.txt
```

---

### **المرحلة 2: الإعداد للاختبار (Preparation for Testing)**

#### **الخطوة 2.1: إنشاء حسابين وتسجيل الدخول**

هذه هي **القاعدة الذهبية** التي لا يمكن الاستغناء عنها أبداً.

1.  **الحساب أ (User A):** سجل دخولك به في متصفح (أو ملف تعريف) منفصل.
2.  **الحساب ب (User B):** سجل دخولك به في متصفح آخر.
3.  **احتفظ بتوكنات المصادقة:**
    *   افتح أدوات المطورين (Developer Tools) → Network tab.
    *   ابحث عن أي طلب وانسخ قيمة `Authorization` أو `Cookie`.
    *   خزّنها في ملف `tokens.txt`:
        ```
        token_A: Bearer eyJhbGciOiJ...
        token_B: Bearer eyJhbGciOiJ...
        ```

#### **الخطوة 2.2: إنشاء خريطة المعرّفات (ID Map)**

1.  **من الحساب أ:** تصفح التطبيق وأنشئ موارد (مثل طلب شراء، ملف شخصي، رسالة). سجل كل معرّف يظهر في الروابط أو الاستجابات.
2.  **من الحساب ب:** افعل نفس الشيء.
3.  **النتيجة:** لديك قائمتان من المعرّفات الصالحة. الآن يمكنك استخدام معرّفات الحساب ب أثناء اختبارك من الحساب أ (والعكس).

```bash
# مثال لملف ids_map.txt
user_A_ids: 123,456,789
user_B_ids: 111,222,333
```

#### **الخطوة 2.3: إعداد Burp Suite**

1.  **ضبط النطاق (Scope):** أضف جميع النطاقات الفرعية من `domains.txt` إلى Target → Scope.
2.  **تثبيت إضافة Autorize:**
    *   من BApp Store، ابحث عن `Autorize` وقم بتثبيتها.
    *   في علامة التبويب Autorize:
        *   ضع توكن الحساب ب في `Identification Header` (مثلاً `Authorization: Bearer <token_B>`).
        *   فعّل `Auto Scanner`.
3.  **تثبيت إضافات مساعدة:**
    *   `JSON Beautifier`: لعرض استجابات JSON بشكل منظم.
    *   `Logger++`: لتسجيل كل الطلبات للتحليل لاحقاً.

#### **الخطوة 2.4: إعداد دفتر ملاحظات (Notebook)**

استخدم OneNote أو Notion أو حتى ملف نصي منظم. أنشئ جدولاً مثل هذا:

| الرابط | نوع المعرّف | موقع المعرّف | ملاحظات | النتيجة |
|--------|-------------|--------------|----------|---------|
| `/api/users/123` | رقم | Path | من الحساب أ | - |
| `/api/orders?id=456` | رقم | Query | من الحساب ب | - |
| `/api/profile` | X-User-ID | Header | رأس مخصص | - |

---

### **المرحلة 3: الاختبار اليدوي المنهجي (Systematic Manual Testing)**

#### **3.1. اختبار الأفقي الأساسي (IDOR في الرابط)**

1.  خذ رابطاً من `potential_ids_in_path.txt` (مثل `https://api.target.com/api/users/123`).
2.  أرسله إلى Burp Repeater.
3.  غيّر `123` إلى معرّف من الحساب ب (مثل `111`).
4.  أرسل الطلب بتوكن الحساب أ.
5.  **التحليل:**
    *   إذا حصلت على 200 مع بيانات المستخدم ب → **ثغرة BOLA مؤكدة**.
    *   إذا حصلت على 403/401 → جرب الخطوات التالية.

#### **3.2. اختبار جميع مواقع المعرّفات المحتملة**

خذ نفس نقطة النهاية وجرب وضع المعرّف في أماكن مختلفة:

| الموقع | مثال |
|--------|------|
| **في الرابط** | `GET /api/users/111` |
| **في Query Parameter** | `GET /api/users?user_id=111` |
| **في Header مخصص** | `GET /api/users` مع `X-User-ID: 111` |
| **في Cookie** | `Cookie: user_id=111; session=abc` |
| **في JSON Body** | `POST /api/view` بجسم `{"user_id": 111}` |

#### **3.3. جراحة الهيدر (Header Surgery)**

هذه التقنية تكتشف إذا كان التطبيق يعتمد على طبقات متعددة للتحقق قد تكون معطلة.

1.  خذ طلباً ناجحاً من الحساب أ (مثل `GET /api/users/123` مع التوكن).
2.  أرسله إلى Repeater.
3.  **جرب إزالة الرؤوس واحداً تلو الآخر:**
    *   أزل `Authorization`. هل ما زال يعمل؟
    *   أعد `Authorization` وأزل أي رأس مخصص (مثل `X-User-ID`). هل ما زال يعمل؟
    *   أزل كل الرؤوس ما عدا `Host`. هل ما زال يعمل؟
4.  **جرب تبديل الرؤوس:**
    *   استبدل توكن الحساب أ بتوكن الحساب ب (مع بقاء معرّف الحساب أ `123`). هل حصلت على بيانات 123؟ إذا نعم، هذا يعني أن التوكن لا يُتحقق منه مع المعرّف.
    *   استبدل معرّف الحساب أ بمعرّف الحساب ب (مع بقاء توكن الحساب أ). إذا حصلت على بيانات الحساب ب، فهذه ثغرة.
5.  **جرب إضافة رؤوس شائعة:**
    *   `X-Forwarded-For: 127.0.0.1`
    *   `X-Real-IP: 127.0.0.1`
    *   `X-Original-URL: /admin`
    *   `X-Rewrite-URL: /api/internal/users`

#### **3.4. تجربة دوال HTTP مختلفة (HTTP Method Variation)**

أحياناً تكون الحماية موجودة لـ `GET` ولكنها غير موجودة لـ `POST` أو `DELETE`.

1.  خذ نقطة نهاية (مثل `/api/users/111`).
2.  جرّب دوال مختلفة:
    *   `GET /api/users/111`
    *   `POST /api/users/111` (مع جسم فارغ أو بسيط)
    *   `PUT /api/users/111` (مع جسم بسيط)
    *   `DELETE /api/users/111`
    *   `PATCH /api/users/111`

#### **3.5. تجربة إصدارات API مختلفة (API Versioning)**

الإصدارات القديمة غالباً ما تكون أقل أماناً.

*   `/api/v1/users/111`
*   `/api/v2/users/111`
*   `/api/v3/users/111`
*   `/api/users/111` (بدون إصدار)

#### **3.6. اختبار العمليات الجماعية (Batch Operations / Mass Assignment)**

ابحث عن نقاط نهاية تقبل قوائم معرفات.

```bash
# ابحث في الروابط عن كلمات مثل "batch" أو "bulk" أو "multi"
cat all_urls.txt | grep -iE "(batch|bulk|multi|mass|import|export)" > batch_endpoints.txt
```

**طريقة الاختبار:**
1.  إذا وجدت نقطة مثل `POST /api/orders/batch` بجسم `{"ids": [111, 222]}`.
2.  أضف معرّفاً من الحساب ب إلى القائمة: `{"ids": [111, 222, 333]}` (حيث 333 معرّف من الحساب ب).
3.  أرسل الطلب بتوكن الحساب أ.
4.  إذا عادت بيانات المعرّف 333 → ثغرة.

#### **3.7. اختبار نقاط التصدير (Export Functions)**

نقاط مثل `/api/export?type=all` أو `/api/download?file=report.pdf`.

*   حاول تغيير `type=all` إلى `type=user&id=111` (معرف من حساب آخر).
*   حاول تغيير `file=report.pdf` إلى `file=../../etc/passwd` (اختبار Path Traversal أيضاً).

#### **3.8. استخدام Autorize للفحص الشامل**

1.  بعد إعداد Autorize بتوكن الحساب ب، تصفح التطبيق بالكامل باستخدام الحساب أ.
2.  اذهب إلى كل صفحة، اضغط على كل زر، نفذ كل وظيفة.
3.  في علامة تبويب Autorize، ركز على الطلبات التي تظهر باللون **الأخضر** (استجابة 200).
4.  حقق في هذه الطلبات يدوياً لتأكيد الثغرة.

---

### **المرحلة 4: الاختبار المتقدم (لنقاط النهاية الخاصة)**

#### **4.1. اختبار GraphQL**

1.  إذا وجدت نقطة GraphQL (من `graphql_found.txt`)، استخدم أداة مثل **GraphiQL** أو **Altair** لاستكشاف الـ API.
2.  أرسل استعلام استبطان (Introspection Query):
    ```graphql
    query {
      __schema {
        types {
          name
          fields {
            name
          }
        }
      }
    }
    ```
3.  ابحث عن الحقول التي تأخذ معرفات (ID) كمدخل.
4.  جرّب تغيير هذه المعرفات في الاستعلامات لتنتمي لمستخدم آخر.
    ```graphql
    query GetUser($id: ID!) {
      user(id: $id) {
        name
        email
        orders
      }
    }
    ```
    مع متغيرات: `{"id": "111"}` (معرف من الحساب ب).

#### **4.2. اختبار WebSockets**

1.  في Burp، افتح WebSockets History.
2.  ابحث عن رسائل تحتوي على معرفات (مثلاً `{"action":"view","orderId":123}`).
3.  انقر بزر الماوس الأيمن واختر "Send to Repeater" (WebSocket).
4.  غيّر المعرّف وأعد الإرسال.

#### **4.3. استغلال كشف البيانات الزائد (EDE) للعثور على معرفات جديدة**

أثناء تحليل الاستجابات، ابحث عن معرفات لمستخدمين آخرين في البيانات.

*   مثال: استجابة `GET /api/users/123` قد تعيد:
    ```json
    {
      "id": 123,
      "name": "User A",
      "recent_orders": [456, 789, 999]
    }
    ```
    هنا `999` قد يكون معرف طلب لمستخدم آخر. جرّب الوصول إليه مباشرة: `GET /api/orders/999`.

---

### **المرحلة 5: التوثيق وكتابة التقرير (Reporting)**

#### **5.1. سجل كل خطوة بدقة**

احتفظ بسجل منظم لكل ثغرة تجدها:

```
## الثغرة: BOLA في /api/users/{id}

الرابط: https://api.target.com/api/users/123
المعرّف المستخدم: 111 (من الحساب ب)
الطلب الأصلي (User A):
GET /api/users/123 HTTP/1.1
Host: api.target.com
Authorization: Bearer <token_A>

الطلب المعدّل:
GET /api/users/111 HTTP/1.1
Host: api.target.com
Authorization: Bearer <token_A>

الاستجابة: 200 OK مع بيانات المستخدم 111

التأثير: يمكن للمهاجم قراءة بيانات أي مستخدم (الاسم، البريد الإلكتروني، العنوان، رقم الهاتف).
```

#### **5.2. التقط لقطات شاشة (Screenshots)**

*   صورة من Burp تظهر الطلب والاستجابة الناجحة.
*   صورة من المتصفح تظهر البيانات الحساسة (مع تعتيم أي معلومات خاصة).

#### **5.3. اكتب تقريراً احترافياً**

**العنوان:** BOLA في نقطة نهاية `/api/users/{id}` تسمح بالوصول إلى بيانات أي مستخدم

**الملخص:** يمكن للمهاجم المصادَق عليه قراءة الملف الشخصي الكامل لأي مستخدم آخر بمجرد تغيير رقم التعريف في الرابط، دون أي تحقق من الصلاحية.

**خطوات إعادة الإنتاج:**
1.  سجل دخولك بحساب (User A) واحصل على توكن المصادقة.
2.  أرسل طلب `GET /api/users/123` حيث 123 هو معرف حسابك.
3.  غيّر الرابط إلى `GET /api/users/111` حيث 111 هو معرف حساب آخر (User B).
4.  لاحظ أن الخادم يعيد بيانات المستخدم 111 بنجاح مع كود 200.

**الدليل:** [أضف لقطة الشاشة هنا]

**التأثير:** تسريب كامل لبيانات المستخدمين (البيانات الشخصية، عناوين البريد الإلكتروني، أرقام الهاتف، العناوين).

**الإصلاح المقترح:** يجب التحقق من صلاحية المستخدم للوصول إلى المورد المطلوب على الخادم قبل إرجاع البيانات. استخدم معرفات عشوائية غير قابلة للتخمين (مثل UUID) بدلاً من الأرقام المتسلسلة.

---

### **المرحلة 6: الأتمتة الذكية (اختياري)**

إذا أردت توسيع نطاق اختبارك، يمكنك كتابة سكربت Python بسيط:

```python
import requests
import concurrent.futures

# الإعدادات
target_url = "https://api.target.com/api/users/"
token_A = "Bearer eyJhbGciOiJ..."
user_B_ids = [111, 222, 333, 444]  # قائمة معرفات من الحساب ب

headers = {
    "Authorization": token_A,
    "Content-Type": "application/json"
}

def test_bola(user_id):
    url = f"{target_url}{user_id}"
    response = requests.get(url, headers=headers)
    if response.status_code == 200:
        print(f"[!] BOLA Found! Accessed user {user_id}")
        print(f"Response: {response.text[:200]}")
        return True
    return False

# تشغيل متعدد الخيوط
with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    executor.map(test_bola, user_B_ids)
```

---

### **نصائح ذهبية من الخبراء**

1.  **لا تستخدم التخمين العشوائي على مستخدمين حقيقيين.** استخدم حسابين اثنين فقط.
2.  **لا تيأس من 403/401.** جرب عشرات المعرّفات المختلفة، فقد يكون الحظر جزئياً.
3.  **ركز على الميزات النادرة (Niche Features).** المطورون غالباً ما يهملون اختبار الصلاحيات في الميزات الجانبية.
4.  **استخدم قوائم باراميترات محدثة.** ابحث في جوجل عن "API parameters wordlist 2025".
5.  **تابع التقارير المنشورة على HackerOne.** اقرأ كيف وجد الآخرون ثغرات BOLA في برامج حقيقية.
6.  **جرّب دالة OPTIONS.** أحياناً تعطيك معلومات عن الدوال المسموح بها على نقطة النهاية.
7.  **ابحث عن معرفات مشفرة (Base64).** فك تشفيرها لترى إن كانت تحتوي على أرقام يمكن تخمينها.

---

### **الخلاصة النهائية**

الآن لديك منهجية متكاملة تبدأ من نتائج الاستطلاع (الروابط، النطاقات، نقاط النهاية) وتنتهي بالإبلاغ عن ثغرة BOLA. ابدأ بتطبيق هذه الخطوات على تطبيقات التدريب أولاً، ثم انتقل إلى البرامج الحقيقية.

**تذكر:** الصبر والمثابرة هما مفتاح النجاح. كل ثغرة تجدها تزيد من خبرتك وتقربك من أول مكافأة لك. بالتوفيق!