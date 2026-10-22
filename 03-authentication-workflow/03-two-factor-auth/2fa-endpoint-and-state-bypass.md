> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[03-authentication-workflow/README|🔐 المصادقة والجلسات]] / [[03-authentication-workflow/03-two-factor-auth/README|📁 03-two-factor-auth]]

---

# 🚪 تجاوز 2FA بالانتقال المباشر للروابط (Direct Navigation & State Removal)

> **المرحلة**: 03.3 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $5,000

---

## ⚡ أشهر التكنيكات

### 1. الانتقال المباشر (Forced Browsing)
- بعد إدخال كلمة المرور وظهور شاشة 2FA، لا تدخل أي كود.
- اذهب مباشرة إلى شريط العنوان واكتب: `https://target.com/dashboard` أو `/account/settings`.
- إذا دخلت مباشرة، فالموقع ينشئ الجلسة فور إدخال كلمة المرور ولا يشترط 2FA للسماح بالتصفح.

### 2. حذف الكوكيز المقيدة للـ 2FA
- بعض التطبيقات تضع كوكي مثل: `2fa_required=true` أو `stage=pre-auth`.
- احذف هذه الكوكي أو غيرها إلى `2fa_required=false` أو `authenticated=true`.

### 3. استخدام تطبيق الهاتف (API Bypass)
- قد يكون التحقق بخطوتين مطبقاً في واجهة الويب، لكنه مفقود تماماً في نقاط نهاية تطبيق الموبايل مثل `/api/v1/mobile/login`!
