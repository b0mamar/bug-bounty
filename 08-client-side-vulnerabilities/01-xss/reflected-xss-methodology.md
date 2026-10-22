> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[08-client-side-vulnerabilities/README|💻 ثغرات جانب العميل]] / [[08-client-side-vulnerabilities/01-xss/README|📁 01-xss]]

---

# 🪞 منهجية اكتشاف XSS المنعكس (Reflected XSS)

> **المرحلة**: 08.1 | **الخطورة**: Medium / High | **متوسط المكافأة**: $500 - $2,500

---

## ⚡ خطوات الاختبار في 3 خطوات
1. **ابحث عن الانعكاس (Reflection)**:
   - ضع كلمة فريدة في كل معامل بحث أو رابط: `q=Antigravity123`.
   - افحص استجابة الصفحة: هل تظهر كلمة `Antigravity123` في الكود المصدري؟
2. **فحص الرموز الخاصة المسموحة**:
   - أرسل: `q=test'"<>&;`
   - افحص الكود المصدري لترى أي الرموز مرت دون تشفير (HTML Entity Encoding).
3. **صياغة الحمولة وفقاً للسياق (Context)**:
   - داخل وسم HTML عادي: `<img src=x onerror=alert(1)>`
   - داخل قيمة خاصية `value="§test§"`: `"><script>alert(1)</script>` أو `" onfocus="alert(1)" autofocus="`
   - داخل كود جافاسكريبت `<script>var x = '§test§';</script>`: `'-alert(1)-'` أو `';alert(1)//`
