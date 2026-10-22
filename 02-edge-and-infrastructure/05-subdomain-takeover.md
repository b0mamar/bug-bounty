> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[02-edge-and-infrastructure/README|🌐 البنية التحتية والبروكسي]]

---

# 🏴‍☠️ ثغرة الاستيلاء على النطاقات الفرعية (Subdomain Takeover - Complete Guide)

> **المرحلة**: 02.5 | **الخطورة**: High / Critical | **متوسط المكافأة**: $1,000 - $4,500

---

## 1. ما هي الثغرة؟ (Bug Definition & Concept)
تحدث ثغرة **Subdomain Takeover** عندما يشير سجل DNS لنطاق فرعي (عبر سجل `CNAME`) إلى خدمة خارجية في السحابة (مثل Amazon S3 bucket, GitHub Pages, Heroku app, Shopify store, Zendesk)، ثم تقوم الشركة بحذف الخدمة السحابية **وتنسى حذف سجل الـ CNAME المعلق في الـ DNS**.
- يستطيع المهاجم الذهاب لمزود الخدمة السحابية وحجز نفس الاسم المعلق.
- النتيجة: يصبح المهاجم هو المالك الرسمي للنطاق الفرعي التابع للشركة (`sub.target.com`)، ويستطيع نشر صفحات تصيد، سرقة كوكيز النطاق الرئيسي، وتجاوز قيود CORS!

---

## 2. الاستطلاع واكتشاف النطاقات المعلقة (Recon & Discovery)

### أ) فحص سجلات CNAME الموجهة لخدمات خارجية:
```bash
# استخدام dnsx لاستخراج سجلات CNAME
cat resolved.txt | dnsx -cname -resp -silent > cnames.txt
```

### ب) الفحص الآلي السريع بأداة Subzy:
```bash
subzy run --targets resolved.txt --hide_fails
```
إذا ظهرت رسالة `[VULNERABLE]` بجوار أي نطاق، فالنطاق جاهز للاستيلاء فوراً!

---

## 3. أشهر الخدمات وكيفية إثبات الثغرة خطوة بخطوة (Exploitation Steps)

| الخدمة السحابية | بصمة الخطأ في المتصفح (Fingerprint) | طريقة الاستيلاء وإثبات الـ PoC |
|---|---|---|
| **GitHub Pages** | `There isn't a GitHub Pages site here.` | أنشئ مستودع GitHub عام، وأضف ملف `CNAME` يحتوي على النطاق. |
| **Amazon S3** | `NoSuchBucket: The specified bucket does not exist` | ادخل AWS S3 وأنشئ Bucket بنفس اسم النطاق بالضبط. |
| **Heroku** | `No such app` / `Heroku | No such app` | اذهب لـ Heroku وأنشئ تطبيقاً بنفس الاسم واربط النطاق. |
| **Zendesk** | `Help Center Closed` | ادخل Zendesk وأنشئ مساحة مساعدة بنفس المعرف المعلق. |
| **Shopify** | `Sorry, this shop is currently unavailable.` | أنشئ متجر Shopify مجاني واربط النطاق كـ Custom Domain. |

---

## 4. نموذج الـ PoC السليم لحماية نفسك (Ethical PoC Rule)
> [!CAUTION]
> **قاعدة أمان مهمة جداً**: لا ترفع صفحات تصيد أو تصاميم تشبه موقع الهدف!  
> بدلاً من ذلك، ارفع صفحة نصية بسيطة جداً تثبت ملكيتك للثغرة:
```html
<h1>Subdomain Takeover PoC by Amar (Bug Bounty Research)</h1>
<p>This subdomain was vulnerable to takeover via dangling CNAME.</p>
```
