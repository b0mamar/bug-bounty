> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/01-registration/README|📁 01-registration]]

---

# 🌐 هجمات اليونيكود والتسجيل بحقول إضافية (Unicode & Mass Assignment)

> **المرحلة**: 03.1 | **الخطورة**: High | **متوسط المكافأة**: $1,000 - $3,500

---

## ⚡ 1. هجوم تجانس الحروف (IDN Homograph Collision)
- استبدال حرف إنجليزي بحرف سيريلك (Cyrillic) مطابق في الشكل:
  - استبدال `a` بـ `а` (U+0430).
  - إذا سجلت بـ `аdmin@target.com`، هل يُسجله السيرفر كـ `admin` بعد تحويل الحروف (Unicode Normalization)؟

## ⚡ 2. حقول الرصيد والاشتراكات المجانية (Mass Assignment at Registration)
أثناء التسجيل، أرسل هذه المعاملات في الـ JSON:
```json
{
  "username": "user1",
  "email": "user1@test.com",
  "balance": 999999,
  "credits": 5000,
  "is_vip": true,
  "plan": "enterprise",
  "trial_days": 3650
}
```
فحص الحساب بعد الدخول: هل أصبح رصيدك مشحوناً أو تحولت خطتك لمؤسسية مجاناً؟
