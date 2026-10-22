> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/05-oauth-sso-and-jwt/README|📁 05-oauth-sso-and-jwt]]

---

# 🪪 ثغرات خوارزمية none وتجريد توقيع JWT (JWT None Alg & Signature Stripping)

> **المرحلة**: 03.5 | **الخطورة**: Critical | **متوسط المكافأة**: $2,000 - $6,500

---

## ⚡ فحص ثغرة `alg: none`
يتكون توكن الـ JWT من ثلاثة أجزاء مفصولة بنقاط: `Header.Payload.Signature`.
1. فك تشفير الـ Header عبر base64url:
```json
{"alg": "HS256", "typ": "JWT"}
```
2. قم بتعديل الخوارزمية إلى `none` أو `None` أو `NONE` أو `nOnE`:
```json
{"alg": "none", "typ": "JWT"}
```
3. قم بتعديل الصلاحية في الـ Payload إلى `{"role": "admin", "user_id": 1}`.
4. احذف التوقيع بالكامل من نهاية التوكن (مع الإبقاء على النقطة الأخيرة):
`eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJyb2xlIjoiYWRtaW4ifQ.`
5. أرسل التوكن في ترويسة `Authorization: Bearer ...`. إذا قبل السيرفر التوكن، فأنت الآن مسؤول على النظام بالكامل!
