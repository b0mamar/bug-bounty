# JWT — دليل عملي (ماذا تفعل بالضبط في كل حالة)

> كل حالة = **كيف تعرفها → ماذا تفعل في Burp → كيف تتأكد**.

---

## ⚙️ التحضير (مرة واحدة قبل كل شيء)

1. ثبّت **JWT Editor** في Burp (BApp Store).
2. اعترض أي طلب فيه `Cookie: session=eyJ...` أو `Authorization: Bearer eyJ...`.
3. أرسله إلى **Repeater**.
4. انتقل إلى تبويب **JWT Editor** في Repeater → سترى Header وPayload مفكوكين.
5. احفظ **التوكن الأصلي** (JSON) — ستحتاجه للمقارنة.

---

## 1️⃣ Unverified Signature — "عدّل ولا توقّع"

**كيف تعرفها**: تجرّب تعديل أي Claim ولا يعطيك خطأ توقيع.

**ماذا تفعل**:
1. في Repeater → JWT Editor → عدّل `"sub":"wiener"` إلى `"sub":"administrator"`.
2. **لا تضغط Sign**. اترك التوقيع القديم كما هو.
3. أرسل الطلب.

**كيف تتأكد**: إذا رجع `200` وصفحة المدير → الثغرة موجودة.

---

## 2️⃣ alg:none — "احذف التوقيع"

**كيف تعرفها**: نفس الحالة أعلاه لكن السيرفر يرفض التوقيع القديم؛ هنا نجرب خوارزمية `none`.

**ماذا تفعل**:
1. في JWT Editor → Header → غيّر `"alg"` إلى `"none"`.
2. عدّل `"sub":"administrator"`.
3. في علامة تبويب **Message editor**، احذف الجزء الثالث من التوكن (بعد النقطة الثانية). الشكل: `HEADER.PAYLOAD.` (النقطة الأخيرة تبقى).
4. أرسل.

**كيف تتأكد**: `200` + وصول للمدير = الثغرة.

---

## 3️⃣ Weak Signing Key — "اكسر السر بـ hashcat"

**كيف تعرفها**: Header فيه `"alg":"HS256"` (متماثل).

**ماذا تفعل**:
1. خذ التوكن كاملًا (Header.Payload.Signature).
2. في terminal:
```bash
hashcat -a 0 -m 16500 'التوكن_كامل' /usr/share/wordlists/rockyou.txt
```
3. إذا ظهر المفتاح (مثلاً `secret1`):
   - JWT Editor → **New Symmetric Key** → ضع `secret1` في `k` (Base64).
   - عدّل `"sub":"administrator"`.
   - اضغط **Sign** → اختر المفتاح.
4. أرسل.

**كيف تتأكد**: `200` + وصول للمدير = الثغرة.

---

## 4️⃣ JWK Injection — "ضع مفتاحك داخل التوكن"

**كيف تعرفها**: Header فيه `"alg":"RS256"` (غير متماثل).

**ماذا تفعل**:
1. JWT Editor → **New RSA Key** → **Generate** → احفظه باسم.
2. عدّل `"sub":"administrator"`.
3. اضغط **Attack** → **Embedded JWK** → اختر المفتاح الذي أنشأته → سيتم إدراج `"jwk":{...}` في Header وتوقيع التوكن تلقائيًا.
4. أرسل.

**كيف تتأكد**: `200` + وصول للمدير = الثغرة (السيرفر وثق بمفتاحك).

---

## 5️⃣ JKU Injection — "ارفع مفتاحك على خادمك وضع رابطه"

**كيف تعرفها**: Header فيه `"alg":"RS256"`.

**ماذا تفعل**:
1. JWT Editor → **New RSA Key** → **Generate**.
2. في تبويب المفتاح → انسخ **Public Key as JWK** (ستحصل على JSON فيه `kty`, `e`, `n`).
3. أنشئ ملف `jwks.json` على Exploit Server:
```json
{"keys":[{"kty":"RSA","e":"AQAB","kid":"my-key","n":"<انسخ_n_هنا>"}]}
```
4. احفظ الملف → خذ رابط Exploit Server (مثلاً `https://exploit-xxx.exploit-server.net/jwks.json`).
5. في Header: أضف `"jku":"<الرابط>"`، و`"kid":"my-key"`، وتأكد `"alg":"RS256"`.
6. عدّل `"sub":"administrator"` → **Sign** بالمفتاح الخاص بك.
7. أرسل.

**كيف تتأكد**: `200` = السيرفر جلب المفتاح من خادمك ووثق به.

---

## 6️⃣ KID Path Traversal — "اجعل kid يشير إلى ملف فارغ"

**كيف تعرفها**: Header فيه `"kid"` بقيمة تشبه اسم ملف أو معرّف.

**ماذا تفعل**:
1. في Header: غيّر `"kid"` إلى `../../../../../../../dev/null`.
2. غيّر `"alg"` إلى `"HS256"`.
3. JWT Editor → **New Symmetric Key** → **Generate** ثم امسح قيمة `k` (اتركها فارغة `""`).
4. عدّل `"sub":"administrator"` → **Sign** بالمفتاح الفارغ.
5. أرسل.

**كيف تتأكد**: `200` = السيرفر قرأ `/dev/null` (فارغ) واستخدمه كـ HMAC secret فتطابق توقيعك.

> **ملاحظة**: إذا لم ينجح `/dev/null`، جرّب مسارات ملفات أخرى معروفة على الخادم.

---

## 7️⃣ Algorithm Confusion — "استخدم Public Key كـ HMAC Secret"

**كيف تعرفها**: Header فيه `"alg":"RS256"` + يوجد endpoint مثل `/jwks.json` مكشوف.

**ماذا تفعل**:
1. `GET /jwks.json` → احصل على المفتاح العام.
2. JWT Editor → **New RSA Key** → **Paste JWK** → ضع JSON المفتاح.
3. في تبويب المفتاح → انسخ **PEM**.
4. اذهب إلى **Decoder** في Burp → الصق PEM → **Encode as Base64**.
5. JWT Editor → **New Symmetric Key** → ضع Base64 في `k`.
6. غيّر `"alg"` إلى `"HS256"`.
7. عدّل `"sub":"administrator"` → **Sign** بالمفتاح المتماثل.
8. أرسل.

**كيف تتأكد**: `200` = السيرفر استخدم Public Key كأنه HMAC secret.

---

## 8️⃣ No Exposed Key — "اشتق المفتاح من توكنين"

**كيف تعرفها**: `RS256` لكن **لا يوجد** `/jwks.json` أو أي endpoint مكشوف.

**ماذا تفعل**:
1. سجل دخول → خذ JWT1 من Cookie.
2. سجل خروج → سجل دخول → خذ JWT2 (مختلف عن JWT1).
3. في terminal:
```bash
sudo docker run --rm -it portswigger/sig2n 'JWT1' 'JWT2'
```
4. الأداة تطبع عدة احتمالات + **Tampered JWT** لكل احتمال.
5. جرّب أول Tampered JWT في Cookie → أرسل `GET /my-account`:
   - إذا `200` = المفتاح صحيح. إذا `401` → جرّب Tampered التالي.
6. بعد معرفة المفتاح الصحيح: انسخ **Base64 X.509 key** → JWT Editor → **New Symmetric Key** → ضع القيمة في `k`.
7. غيّر `"alg":"HS256"` → عدّل `"sub":"administrator"` → **Sign** → أرسل.

**كيف تتأكد**: `200` + وصول للمدير = نجحت.

---

## 🧭 ترتيب الاختبار (اتبع هذا التسلسل في أي هدف)

| الخطوة | ماذا تجرب | إذا فشل → |
| :--- | :--- | :--- |
| 1 | عدّل `sub` بدون Sign (حالة 1) | انتقل لـ 2 |
| 2 | `alg:none` + احذف التوقيع (حالة 2) | انتقل لـ 3 |
| 3 | افحص `alg`: HS256 أم RS256؟ | — |
| 4 | إذا HS256 → hashcat (حالة 3) | انتقل لـ 6 (kid) |
| 5 | إذا RS256 → هل `/jwks.json` موجود؟ | — |
| 6 | نعم → Algorithm Confusion (حالة 7) | لا → حالة 8 (sig2n) |
| 7 | افحص `jwk` → حالة 4 | افحص `jku` → حالة 5 |
| 8 | افحص `kid` → حالة 6 | — |

---

## ✅ قائمة تحقق سريعة (Checklist)

- [ ] عدّلت `sub` بدون إعادة توقيع؟ (1)
- [ ] جرّبت `alg:none` وحذفت التوقيع؟ (2)
- [ ] فحصت `alg`: HS256 أم RS256؟
- [ ] إذا HS256: جرّبت hashcat؟
- [ ] إذا RS256: هل هناك `/jwks.json`؟
- [ ] جرّبت `jwk` و`jku`؟
- [ ] فحصت `kid` وهل يُستخدم كمسار؟
- [ ] إذا لا يوجد مفتاح مكشوف: استخدمت `sig2n`؟
- [ ] **أثبتت الأثر**: وصلت إلى `/admin` أو حساب آخر؟

---

## 💡 آخر شيء

**لا تحفظ Payload** — احفظ **الخطوة الأولى في كل حالة**:

| الحالة | الخطوة الأولى |
| :--- | :--- |
| 1 | عدّل `sub` بدون Sign |
| 2 | `alg:none` + احذف التوقيع |
| 3 | `hashcat -m 16500` |
| 4 | **Attack → Embedded JWK** |
| 5 | ارفع `jwks.json` + أضف `jku` |
| 6 | `kid=../../dev/null` + مفتاح فارغ |
| 7 | `/jwks.json` → PEM → Base64 → HS256 |
| 8 | توكنان → `sig2n` → Tampered JWT |