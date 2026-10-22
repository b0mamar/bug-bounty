> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[05-business-logic-and-workflows/README|🧠 منطق الأعمال]] / [[05-business-logic-and-workflows/04-race-conditions-and-concurrency/README|📁 04-race-conditions-and-concurrency]]

---

# 🚀 هجوم الحزمة الواحدة المتزامن (HTTP/2 Single-Packet Attack)

> **المرحلة**: 05.4 | **الخطورة**: High / Critical | **متوسط المكافأة**: $2,000 - $8,000

---

## ⚡ كيف يعمل الهجوم عبر Burp Suite؟
باستخدام بروتوكول HTTP/2، يمكن إرسال 20 إلى 30 طلباً في **حزمة شبكية واحدة (Single TCP Packet)** لتصل إلى معالج السيرفر في نفس النانو ثانية، مما يلغي تماماً الفارق الزمني بين الطلبات!

---

## 🛠️ خطوات التنفيذ في Burp Repeater (v2023.9 فما فوق):
1. أرسل طلب صرف بطاقة الهدية أو تحويل الرصيد إلى Repeater.
2. انقر بزر الفأرة الأيمن على التاب واختر: **Create tab group** (أنشئ مجموعة بها 20 تاب متطابقة لنفس الطلب).
3. في خيار الإرسال، غير من `Send sequentially` إلى **Send group in parallel (last-byte sync)**.
4. اضغط **Send group**.
5. راقب استجابات السيرفر: هل تمت معالجة الطلب بنجاح أكثر من مرة على نفس الرصيد؟
