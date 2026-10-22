> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/02-workflow-and-state-machine/README|📁 02-workflow-and-state-machine]]

---

# 🔄 التلاعب بحالة الطلب والملف الشخصي (Order Status Tampering)

> **المرحلة**: 05.2 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $6,000

---

## ⚡ التلاعب بحالات الـ State Machine
في طلب تعديل الطلب أو بعد فشل عملية الدفع:
```http
POST /api/order/update HTTP/1.1
Host: target.com
Content-Type: application/json

{
  "order_id": "ORD-55412",
  "status": "pending"
}
```
قم بتعديل `status` إلى إحدى الحالات النهائية:
- `status: "paid"`
- `status: "approved"`
- `status: "completed"`
- `status: "shipped"`
- `status: "delivered"`

إذا كان الـ Backend يقبل التحديث دون التحقق من الـ Webhook الخاص ببوابة الدفع، فسيتحول الطلب إلى "مدفوع ومكتمل" فوراً!
