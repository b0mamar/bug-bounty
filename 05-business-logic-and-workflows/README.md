# 🧠 05 - مسار ثغرات منطق الأعمال وتدفق العمليات (Business Logic Flaws)

> **المرحلة**: 05 في دورة حياة الـ Bug Bounty | **الهدف**: استغلال الافتراضات الخاطئة في تصميم التطبيق، التلاعب بالعمليات المالية، كسر قيود التزامن، والتحكم بحالات الطلبات.

ثغرات منطق الأعمال هي "الملك" في صيد الثغرات لأن الماسحات الآلية وأدوات الفحص لا تستطيع اكتشافها أبداً! الفهم البشري لكيفية عمل النظام وتخيل الحالات غير المتوقعة هو سلاحك الوحيد.

---

## 🗺️ خريطة هجمات منطق الأعمال (Business Logic Attack Map)

```mermaid
flowchart TD
    A["فحص منطق الأعمال (Business Logic)"] --> B["01. المعاملات المالية والدفع (Pricing & Currency)"]
    A --> C["02. تسلسل الخطوات وحالات الطلب (Workflow & State)"]
    A --> D["03. الكوبونات وبرامج المكافآت (Coupons & Referrals)"]
    A --> E["04. سباق التزامن والتوازي (Race Conditions)"]
```

---

## 📑 محتويات هذا المسار

### 1. [[05-business-logic-and-workflows/01-financial-and-payment-logic/README|01-financial-and-payment-logic/]] (التلاعب المالي والأسعار)
- [[05-business-logic-and-workflows/01-financial-and-payment-logic/negative-price-and-zero-amount|التلاعب بالسعر، السعر السالب، والمبلغ الصفري]]
- [[05-business-logic-and-workflows/01-financial-and-payment-logic/currency-mismatch-and-rounding|اختلاف العملات وكسور التقريب]]
- [[05-business-logic-and-workflows/01-financial-and-payment-logic/refund-and-balance-abuse|ثغرات استرداد الأموال وتضخيم الرصيد]]

### 2. [[05-business-logic-and-workflows/02-workflow-and-state-machine/README|02-workflow-and-state-machine/]] (تخطي المراحل وحالات الطلبات)
- [[05-business-logic-and-workflows/02-workflow-and-state-machine/multi-step-checkout-skipping|تخطي خطوات الدفع والشراء متعدد المراحل]]
- [[05-business-logic-and-workflows/02-workflow-and-state-machine/order-status-parameter-tampering|التلاعب بحالة الطلب والملف الشخصي]]
- [[05-business-logic-and-workflows/02-workflow-and-state-machine/action-replay-and-undo-flaws|إعادة تنفيذ العمليات وثغرات التراجع]]

### 3. [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/README|03-coupons-referrals-and-rewards/]] (الكوبونات والمكافآت)
- [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking|إعادة استخدام وتطبيق الكوبون عدة مرات]]
- [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/self-referral-and-infinite-points|الإحالة الذاتية وتوليد نقاط لا نهائية]]
- [[05-business-logic-and-workflows/03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass|تجاوز حدود برامج الولاء والاشتراكات]]

### 4. [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/README|04-race-conditions-and-concurrency/]] (سباق التزامن)
- [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/single-packet-http2-race|هجوم الحزمة الواحدة HTTP/2 Single-Packet Attack]]
- [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/coupon-giftcard-double-spend|الصرف المزدوج للكوبونات وبطاقات الهدايا]]
- [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/concurrent-rate-limit-bypass|تجاوز حدود المعدل بالتنفيذ المتوازي]]

### 5. [[05-business-logic-and-workflows/reference/README|reference/]] (المراجع الكاملة والدراسات التفصيلية)
- 📖 [[05-business-logic-and-workflows/reference/status-checks-full-guide|الدليل الشامل لفحص حالات الطلبات والميزات المتقدمة (1,137 سطراً)]]
- 📖 [[05-business-logic-and-workflows/reference/price-bugs-full-guide|الدليل الشامل للتلاعب بالأسعار والفلاتر (973 سطراً)]]
- 📖 [[05-business-logic-and-workflows/reference/other-cases-full-guide|سيناريوهات منطق الأعمال المتقدمة للمواقع التعليمية والملفات (718 سطراً)]]
- 📖 [[05-business-logic-and-workflows/reference/what-you-need-to-check|القائمة الشاملة لكل ما يمكنك اختباره في منطق الأعمال]]
