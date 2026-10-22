# 🔐 03 - مسار اختبار المصادقة وإدارة الجلسات (Authentication & Session Workflow)

> **المرحلة**: 03 في دورة حياة الـ Bug Bounty | **الهدف**: اختراق خط الدفاع الأول للتطبيق، تجاوز آليات التحقق، والسيطرة على حسابات المستخدمين.

---

## 🗺️ مسار اختبار المصادقة الطبيعي (The Auth Attack Workflow)

```mermaid
flowchart LR
    A["01. التسجيل (Registration)"] --> B["02. الدخول والجلسة (Login & Sessions)"]
    B --> C["03. التحقق بخطوتين (2FA / MFA)"]
    C --> D["04. استعادة وتغيير كلمة السر (Password Reset)"]
    D --> E["05. الهوية الموحدة والتوكنات (OAuth, SSO, JWT)"]
```

---

## 📑 تصنيف ملفات هذا المسار

### 1. [01-registration/](01-registration/) (ثغرات التسجيل وإنشاء الحساب)
- [التسجيل بحساب مسؤول عبر تلاعب المعاملات](01-registration/role-parameter-tampering.md)
- [تجاوز التحقق من البريد الإلكتروني](01-registration/email-verification-bypass.md)
- [خدع الحسابات المكررة والحسابات المزدوجة](01-registration/duplicate-account-tricks.md)
- [هجمات اليونيكود والتسجيل بحقول إضافية](01-registration/unicode-and-mass-assignment.md)
- 📖 [الدليل الشامل الكامل لثغرات التسجيل (17 سيناريو)](01-registration/registration-full-guide.md)

### 2. [02-login-and-sessions/](02-login-and-sessions/) (ثغرات الدخول وإدارة الجلسات)
- [تخمين كلمة المرور وتجاوز قفل الحساب](02-login-and-sessions/login-bruteforce-and-lockout.md)
- [أمان الكوكيز وتثبيت الجلسة (Session Fixation)](02-login-and-sessions/cookie-security-and-session-fixation.md)
- [عدم انتهاء الجلسة وتسجيل الخروج غير الكامل](02-login-and-sessions/session-timeout-and-invalidation.md)
- [تجاوز حدود الطلبات (Rate Limiting Bypasses)](02-login-and-sessions/rate-limit-bypasses.md)
- [ثغرات تذكرني وتسجيل الخروج](02-login-and-sessions/remember-me-guide.md)

### 3. [03-two-factor-auth/](03-two-factor-auth/) (ثغرات التحقق بخطوتين)
- [تخمين كود التحقق (Brute-forcing OTP)](03-two-factor-auth/2fa-code-bruteforce.md)
- [التلاعب باستجابة السيرفر وتجاوز 2FA](03-two-factor-auth/2fa-response-status-manipulation.md)
- [تجاوز خطوة 2FA بالانتقال المباشر للروابط](03-two-factor-auth/2fa-endpoint-and-state-bypass.md)
- 📖 [الدليل الشامل لصيد ثغرات 2FA](03-two-factor-auth/2fa-full-guide.md)

### 4. [04-password-reset/](04-password-reset/) (استعادة وتغيير كلمة السر)
- [تسريب وتوقع توكنات استعادة كلمة السر](04-password-reset/token-leakage-and-prediction.md)
- [تسميم ترويسة Host وسرقة رابط الاستعادة](04-password-reset/host-header-poisoning-reset.md)
- [تعديل الحساب في مسار الاستعادة (IDOR)](04-password-reset/idor-on-reset-flow.md)
- [ثغرات شاشة تغيير كلمة السر](04-password-reset/change-password-flaws.md)
- 📖 [الدليل الشامل لاستعادة وتعيين كلمة المرور](04-password-reset/password-reset-full-guide.md)

### 5. [05-oauth-sso-and-jwt/](05-oauth-sso-and-jwt/) (بروتوكولات الهوية الحديثة)
- [ثغرات OAuth ومصادقة الطرف الثالث](05-oauth-sso-and-jwt/oauth-state-and-redirect-uri.md)
- [تزوير توكنات JWT وإسقاط التوقيع](05-oauth-sso-and-jwt/jwt-none-alg-and-signature.md)
- [كسر مفتاح JWT السري وتضارب الخوارزميات](05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking.md)
- [إدارة الـ Refresh Tokens وتدويرها](05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs.md)
