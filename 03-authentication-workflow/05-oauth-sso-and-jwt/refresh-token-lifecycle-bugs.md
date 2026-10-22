> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/05-oauth-sso-and-jwt/README|📁 05-oauth-sso-and-jwt]]

---

# 🔄 ثغرات الـ Refresh Tokens ودورة حياة التوكنات

> **المرحلة**: 03.5 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $2,500

---

## ⚡ الفحوصات الأساسية في Burp Repeater
1. **إعادة استخدام توكن التحديث القديم (Token Reuse After Rotation)**:
   - عند طلب `POST /api/auth/refresh` والحصول على توكن جديد، هل يظل التوكن القديم صالحاً للاستخدام مرة ثانية وثالثة؟
2. **صلاحية بلا نهاية (No Expiration on Refresh Tokens)**:
   - هل ينتهي توكن التحديث بعد 30 يوماً؟ أم يظل فعالاً لمدة سنة أو إلى الأبد؟
3. **توليد توكنات لا نهائية**:
   - إرسال 100 طلب متزامن لنقطة الـ refresh، هل يتم توليد 100 جلسة نشطة بدون إبطال الجلسات السابقة؟
