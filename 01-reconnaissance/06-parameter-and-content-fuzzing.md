> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🎯 06 - استخراج وتخمين الباراميترات المخفية (Parameter & Content Fuzzing)

> **المرحلة**: 01.6 | **الهدف**: إيجاد الباراميترات غير الموثقة في الطلبات (والتي غالباً ما تؤدي إلى SSRF, IDOR, Mass Assignment, أو SQLi).

---

## ⚡ تخمين الباراميترات باستخدام Arjun

```bash
# فحص الباراميترات لطلب GET
arjun -u "https://api.target.com/user/profile" -m GET -oT arjun_get_params.txt

# فحص الباراميترات لطلب POST بصيغة JSON (مهم جداً لـ Mass Assignment)
arjun -u "https://api.target.com/user/update" -m JSON -oT arjun_json_params.txt
```

---

## ⚡ تخمين المجلدات والملفات الحساسة باستخدام FFUF

```bash
# البحث عن مجلدات الإدارة والنسخ الاحتياطية وملفات التهيئة
ffuf -u "https://target.com/FUZZ"   -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt   -mc 200,301,302,403   -fc 404   -rate 100   -o ffuf_dirs.json
```

---

## 🛡️ أهم الملفات التي يجب فحص وجودها فوراً
| الملف | الفائدة الأمنية |
|---|---|
| `/.git/HEAD` | تسريب كود السورس بالكامل |
| `/.env` | تسريب كلمات سر قواعد البيانات ومفاتيح الـ API |
| `/swagger.json` أو `/openapi.json` | كشف كامل واجهات الـ API وطرق طلبها |
| `/actuator/health` أو `/actuator/env` | لوحات تحكم Spring Boot وتسريب بيانات الذاكرة |
| `/robots.txt` و `/sitemap.xml` | مسارات محجوبة عن محركات البحث لكنها متاحة للزوار |
