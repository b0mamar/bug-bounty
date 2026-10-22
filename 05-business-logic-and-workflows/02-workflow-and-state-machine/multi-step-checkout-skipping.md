> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/02-workflow-and-state-machine/README|📁 02-workflow-and-state-machine]]

---

# ⏭️ تخطي خطوات الدفع والشراء متعدد المراحل (Step Skipping)

> **المرحلة**: 05.2 | **الخطورة**: Critical | **متوسط المكافأة**: $2,000 - $7,000

---

## ⚡ خطوات الاختبار
1. ابدأ عملية شراء طبيعية:
   - الخطوة 1: `/checkout/step1-cart`
   - الخطوة 2: `/checkout/step2-shipping`
   - الخطوة 3: `/checkout/step3-payment`
   - الخطوة 4: `/checkout/step4-confirmation`
2. في عملية شراء جديدة، أنشئ السلة (الخطوة 1).
3. اذهب في المتصفح أو Burp مباشرة وأرسل طلب **الخطوة 4 (Confirmation)** دون الدخول للخطوة 3 مطلقاً!
4. افحص هل يتم إنشاء الطلب واعتباره مدفوعاً؟
5. **السبب البرمجي**: المطور يتحقق من أن `order_id` موجود في الجلسة، لكنه لا يتحقق هل تم وسمه كـ `PAID` في قاعدة البيانات قبل إظهار صفحة النجاح وتجهيز الشحن!
