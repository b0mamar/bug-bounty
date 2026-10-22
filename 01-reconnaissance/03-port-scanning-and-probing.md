> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🔌 03 - فحص المنافذ والخدمات الحية (Port Scanning & HTTPX)

> **المرحلة**: 01.3 | **الهدف**: اكتشاف الخدمات غير القياسية (التي تعمل على غير 80/443) واستخراج تفاصيل السيرفرات والتقنيات.

---

## ⚡ خطوات التنفيذ السريعة

### 1. الفحص السريع للمنافذ الشائعة لجميع النطاقات
```bash
# فحص أهم 100 منفذ شائع في الويب والخدمات السحابية
naabu -l final_subdomains.txt -top-ports 100 -silent -o open_ports.txt

# للمنافذ الكاملة على نطاقات الـ Dev/Staging الحساسة فقط:
naabu -l high_value_targets.txt -p - -rate 1000 -silent -o high_value_all_ports.txt
```

### 2. الفحص العميق بـ HTTPX لجمع معلومات الويب
```bash
# استخراج كود الحالة، العنوان، السيرفر، التقنية، وحجم الصفحة
httpx -l open_ports.txt   -title -tech-detect -status-code -content-length -web-server   -follow-redirects   -threads 50   -silent   -o httpx_summary.txt
```

---

## 📊 تصفية المخرجات للبحث عن الثغرات السهلة (Low Hanging Fruit)

```bash
# 1. البحث عن لوحات إدارة مكشوفة (Admin Panels)
grep -iE "(login|admin|dashboard|portal|jenkins|kibana|grafana)" httpx_summary.txt

# 2. البحث عن استجابات 403 / 401 (أهداف لتجاوز الحماية BFLA و 403 Bypass)
grep -E "\[(401|403)\]" httpx_summary.txt > 403_targets.txt

# 3. البحث عن خوادم تظهر معلومات إصدارات قديمة
grep -iE "(apache/2\.2|nginx/1\.10|php/5\.)" httpx_summary.txt
```
