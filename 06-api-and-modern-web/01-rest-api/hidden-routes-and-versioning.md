# 🔍 المسارات المخفية وتغيير الإصدارات (API Versioning & Hidden Endpoints)

> **المرحلة**: 06.1 | **الخطورة**: Medium / High | **متوسط المكافأة**: $750 - $3,500

---

## ⚡ 1. العودة للإصدارات القديمة (API Downgrading)
إذا كانت نقطة الدخول محمية بـ 2FA أو Rate Limiting في `/api/v3/users`:
- جرب تغيير الإصدار في الرابط إلى إصدارات سابقة قد تكون منسية في السيرفر:
  - `/api/v2/users`
  - `/api/v1/users`
  - `/api/v1.0/users`
  - `/api/beta/users`
  - `/api/dev/users`
- الإصدارات القديمة غالباً ما تفتقر للتحقق الأمني الأحدث!

---

## ⚡ 2. البحث عن ملفات التوثيق المسربة
جرب زيارة هذه المسارات مباشرة:
- `/swagger.json` / `/swagger/v1/swagger.json`
- `/openapi.json`
- `/api-docs` / `/v2/api-docs`
- `/postman_collection.json`
