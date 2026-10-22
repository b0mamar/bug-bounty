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

### 1. [[03-authentication-workflow/01-registration/README|01-registration/]] (ثغرات التسجيل وإنشاء الحساب)
- [[03-authentication-workflow/01-registration/role-parameter-tampering|التسجيل بحساب مسؤول عبر تلاعب المعاملات]]
- [[03-authentication-workflow/01-registration/email-verification-bypass|تجاوز التحقق من البريد الإلكتروني]]
- [[03-authentication-workflow/01-registration/duplicate-account-tricks|خدع الحسابات المكررة والحسابات المزدوجة]]
- [[03-authentication-workflow/01-registration/unicode-and-mass-assignment|هجمات اليونيكود والتسجيل بحقول إضافية]]
- 📖 [[03-authentication-workflow/01-registration/registration-full-guide|الدليل الشامل الكامل لثغرات التسجيل (17 سيناريو)]]

### 2. [[03-authentication-workflow/02-login-and-sessions/README|02-login-and-sessions/]] (ثغرات الدخول وإدارة الجلسات)
- [[03-authentication-workflow/02-login-and-sessions/login-bruteforce-and-lockout|تخمين كلمة المرور وتجاوز قفل الحساب]]
- [[03-authentication-workflow/02-login-and-sessions/cookie-security-and-session-fixation|أمان الكوكيز وتثبيت الجلسة (Session Fixation)]]
- [[03-authentication-workflow/02-login-and-sessions/session-timeout-and-invalidation|عدم انتهاء الجلسة وتسجيل الخروج غير الكامل]]
- [[03-authentication-workflow/02-login-and-sessions/rate-limit-bypasses|تجاوز حدود الطلبات (Rate Limiting Bypasses)]]
- [[03-authentication-workflow/02-login-and-sessions/remember-me-guide|ثغرات تذكرني وتسجيل الخروج]]

### 3. [[03-authentication-workflow/03-two-factor-auth/README|03-two-factor-auth/]] (ثغرات التحقق بخطوتين)
- [[03-authentication-workflow/03-two-factor-auth/2fa-code-bruteforce|تخمين كود التحقق (Brute-forcing OTP)]]
- [[03-authentication-workflow/03-two-factor-auth/2fa-response-status-manipulation|التلاعب باستجابة السيرفر وتجاوز 2FA]]
- [[03-authentication-workflow/03-two-factor-auth/2fa-endpoint-and-state-bypass|تجاوز خطوة 2FA بالانتقال المباشر للروابط]]
- 📖 [[03-authentication-workflow/03-two-factor-auth/2fa-full-guide|الدليل الشامل لصيد ثغرات 2FA]]

### 4. [[03-authentication-workflow/04-password-reset/README|04-password-reset/]] (استعادة وتغيير كلمة السر)
- [[03-authentication-workflow/04-password-reset/token-leakage-and-prediction|تسريب وتوقع توكنات استعادة كلمة السر]]
- [[03-authentication-workflow/04-password-reset/host-header-poisoning-reset|تسميم ترويسة Host وسرقة رابط الاستعادة]]
- [[03-authentication-workflow/04-password-reset/idor-on-reset-flow|تعديل الحساب في مسار الاستعادة (IDOR)]]
- [[03-authentication-workflow/04-password-reset/change-password-flaws|ثغرات شاشة تغيير كلمة السر]]
- 📖 [[03-authentication-workflow/04-password-reset/password-reset-full-guide|الدليل الشامل لاستعادة وتعيين كلمة المرور]]

### 5. [[03-authentication-workflow/05-oauth-sso-and-jwt/README|05-oauth-sso-and-jwt/]] (بروتوكولات الهوية الحديثة)
- [[03-authentication-workflow/05-oauth-sso-and-jwt/oauth-state-and-redirect-uri|ثغرات OAuth ومصادقة الطرف الثالث]]
- [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-none-alg-and-signature|تزوير توكنات JWT وإسقاط التوقيع]]
- [[03-authentication-workflow/05-oauth-sso-and-jwt/jwt-key-confusion-and-cracking|كسر مفتاح JWT السري وتضارب الخوارزميات]]
- [[03-authentication-workflow/05-oauth-sso-and-jwt/refresh-token-lifecycle-bugs|إدارة الـ Refresh Tokens وتدويرها]]
