> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 📜 05 - تحليل ملفات JavaScript واكتشاف الأسرار (JS Recon & Secrets)

> **المرحلة**: 01.5 | **الهدف**: التنقيب داخل أكواد الجافاسكريبت للعثور على مفاتيح API، روابط داخلية غير معلنة، ورموز سرية.

---

## ⚡ فحص ملفات الـ JS آلياً

```bash
# 1. تحميل وفحص ملفات الـ JS للبحث عن الـ API Keys والأسرار
cat js_files.txt | while read url; do
  python3 SecretFinder.py -i "$url" -o cli >> secrets_found.txt
done

# 2. استخراج المسارات ونقاط الـ API المخفية داخل كود الـ JS
cat js_files.txt | subjs | sort -u > js_extracted_endpoints.txt
```

---

## 🔍 أهم العبارات والأنماط التي تبحث عنها (Regexes for Grep)

```bash
# البحث عن مفاتيح AWS S3 و AWS Keys
grep -E "(AKIA[0-9A-Z]{16})" secrets_found.txt

# البحث عن مفاتيح Google API
grep -E "AIza[0-9A-Za-z\-_]{35}" secrets_found.txt

# البحث عن Bearer Tokens و JWT مسربة
grep -E "eyJ[a-zA-Z0-9_-]{10,}\.eyJ[a-zA-Z0-9_-]{10,}\.[a-zA-Z0-9_-]{10,}" secrets_found.txt

# البحث عن كلمات سر وتوكنات مصرح بها
grep -Ei "(api_key|apikey|secret|token|password|auth_token|client_secret)" secrets_found.txt
```

---

## 💡 خدعة متقدمة: مقارنة ملفات الـ JS القديمة بالحديثة
- قم بتحميل ملفات الـ JS اليوم، واحتفظ بنسخة.
- عند إطلاق تحديث جديد للهدف، استخدم أداة `diff` لمعرفة الدوال والمسارات الجديدة التي أضافها المبرمج. المسارات الجديدة غالباً ما تكون غير مفحوصة وتحتوي على ثغرات خطيرة.
