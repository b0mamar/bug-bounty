> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/01-registration/README|📁 01-registration]]

---

# 👥 خدع الحسابات المكررة والاصطدام (Duplicate & Collision Registration)

> **المرحلة**: 03.1 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $2,500

---

## ⚡ التكنيكات المجرّبة

### 1. خدعة النقطة في جيميل (Gmail Dot Trick)
إذا كان هناك حساب مسجل بـ `john.doe@gmail.com`:
- سجل حساباً جديداً بـ `j.ohndoe@gmail.com` أو `john...doe@gmail.com`.
- Gmail يعتبرهما نفس العنوان ويسلم الرسائل لنفس الصندوق، بينما خادم الهدف قد ينشئ حساباً جديداً بدون فحص التطابق أو يعيد توجيه كود استعادة كلمة السر لحساب الضحية!

### 2. خدعة علامة الزائد (Plus Addressing)
- جرب التسجيل بـ `victim@gmail.com` ثم بـ `victim+1@gmail.com`.

### 3. حساسية حالة الأحرف (Case Sensitivity Collision)
- إذا كان هناك حساب `admin@target.com`، حاول التسجيل بـ `Admin@target.com` أو `ADMIN@target.com`.
- إذا كان التطبيق يستخدم قاعدة بيانات تفرق بين الأحرف الكبيرة والصغيرة، فسينشئ حسابين، ولكن عند البحث قد يسحب التوكن الخاص بالحساب الأول!
