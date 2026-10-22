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

### 1. [01-financial-and-payment-logic/](01-financial-and-payment-logic/) (التلاعب المالي والأسعار)
- [التلاعب بالسعر، السعر السالب، والمبلغ الصفري](01-financial-and-payment-logic/negative-price-and-zero-amount.md)
- [اختلاف العملات وكسور التقريب](01-financial-and-payment-logic/currency-mismatch-and-rounding.md)
- [ثغرات استرداد الأموال وتضخيم الرصيد](01-financial-and-payment-logic/refund-and-balance-abuse.md)

### 2. [02-workflow-and-state-machine/](02-workflow-and-state-machine/) (تخطي المراحل وحالات الطلبات)
- [تخطي خطوات الدفع والشراء متعدد المراحل](02-workflow-and-state-machine/multi-step-checkout-skipping.md)
- [التلاعب بحالة الطلب والملف الشخصي](02-workflow-and-state-machine/order-status-parameter-tampering.md)
- [إعادة تنفيذ العمليات وثغرات التراجع](02-workflow-and-state-machine/action-replay-and-undo-flaws.md)

### 3. [03-coupons-referrals-and-rewards/](03-coupons-referrals-and-rewards/) (الكوبونات والمكافآت)
- [إعادة استخدام وتطبيق الكوبون عدة مرات](03-coupons-referrals-and-rewards/coupon-reapplication-and-stacking.md)
- [الإحالة الذاتية وتوليد نقاط لا نهائية](03-coupons-referrals-and-rewards/self-referral-and-infinite-points.md)
- [تجاوز حدود برامج الولاء والاشتراكات](03-coupons-referrals-and-rewards/loyalty-reward-limit-bypass.md)

### 4. [04-race-conditions-and-concurrency/](04-race-conditions-and-concurrency/) (سباق التزامن)
- [هجوم الحزمة الواحدة HTTP/2 Single-Packet Attack](04-race-conditions-and-concurrency/single-packet-http2-race.md)
- [الصرف المزدوج للكوبونات وبطاقات الهدايا](04-race-conditions-and-concurrency/coupon-giftcard-double-spend.md)
- [تجاوز حدود المعدل بالتنفيذ المتوازي](04-race-conditions-and-concurrency/concurrent-rate-limit-bypass.md)

### 5. [reference/](reference/) (المراجع الكاملة والدراسات التفصيلية)
- 📖 [الدليل الشامل لفحص حالات الطلبات والميزات المتقدمة (1,137 سطراً)](reference/status-checks-full-guide.md)
- 📖 [الدليل الشامل للتلاعب بالأسعار والفلاتر (973 سطراً)](reference/price-bugs-full-guide.md)
- 📖 [سيناريوهات منطق الأعمال المتقدمة للمواقع التعليمية والملفات (718 سطراً)](reference/other-cases-full-guide.md)
- 📖 [القائمة الشاملة لكل ما يمكنك اختباره في منطق الأعمال](reference/what-you-need-to-check.md)
