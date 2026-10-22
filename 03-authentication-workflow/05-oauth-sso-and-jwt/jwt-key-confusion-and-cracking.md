> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/05-oauth-sso-and-jwt/README|📁 05-oauth-sso-and-jwt]]

---

# 🔑 كسر مفتاح JWT وتضارب الخوارزميات (Key Confusion & Cracking)

> **المرحلة**: 03.5 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ 1. كسر المفتاح السري الضعيف (Secret Cracking)
إذا كان التوكن يستخدم خوارزمية `HS256`، فقد يكون المفتاح السري كلمة بسيطة مثل `secret` أو `123456`:
```bash
# استخدام hashcat لتخمين المفتاح
hashcat -m 16500 jwt_token.txt /usr/share/wordlists/rockyou.txt

# أو باستخدام jwt_tool
python3 jwt_tool.py <TOKEN> -C -d /usr/share/wordlists/rockyou.txt
```
بمجرد استخراج المفتاح، تستطيع توقيع أي توكن بصلاحيات Administrator بحرية كاملة!

---

## ⚡ 2. تضارب الخوارزميات (Algorithm Confusion: RS256 to HS256)
- إذا كان السيرفر يدعم التشفير غير المتماثل (RS256 باستخدام مفتاح خاص وعام):
- والمفتاح العام (Public Key) متاح للجميع في مسار مثل `/.well-known/jwks.json`.
- قم بتغيير خوارزمية التوكن إلى `HS256`، واستخدم المفتاح العام كأنه المفتاح السري المتماثل للتوقيع!
