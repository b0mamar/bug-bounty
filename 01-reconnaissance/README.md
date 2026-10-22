# 🔭 مرحلة الاستطلاع واكتشاف الأصول (Reconnaissance & Asset Discovery)

> **المرحلة**: 01 في دورة حياة الـ Bug Bounty | **الهدف**: بناء سطح الهجوم الكامل وتحديد الأهداف ذات القيمة العالية (High ROI Targets).

مرحلة الاستطلاع هي الأساس الذي يُبنى عليه كل صيد. مستوحاة من منهجية **Ars0n Security** وأدوات **ProjectDiscovery** الحديثة، نقسم الاستطلاع إلى خطوات متتابعة تنتقل من الأصول الواسعة وصولاً إلى الباراميترات الحساسة.

---

## 🗺️ مسار الاستطلاع خطوة بخطوة (Recon Pipeline Flow)

```mermaid
flowchart TD
    A["01. تحديد النطاق (ASN / CIDR / Roots)"] --> B["02. اكتشاف النطاقات الفرعية (Subdomains)"]
    B --> C["03. فحص المنافذ وبروتوكولات الويب (Ports & HTTPX)"]
    C --> D["04. الزحف واستخراج الروابط (Katana / GAU / Wayback)"]
    D --> E["05. تحليل ملفات JavaScript واكتشاف الأسرار (Secrets & APIs)"]
    E --> F["06. استخراج وتخمين الباراميترات (Arjun / FFUF)"]
    F --> G["🎯 سطح هجوم جاهز للاختبار اليدوي العميق"]
```

---

## 📑 محتويات مرحلة الاستطلاع

| الملف | الوصف | الأدوات المستخدمة |
|---|---|---|
| [[01-reconnaissance/01-scope-and-asset-discovery|01. اكتشاف النطاق والأصول]] | اكتشاف أرقام ASN، شبكات CIDR، والاستحواذات | `amass intel`, `bgpview`, `whois` |
| [[01-reconnaissance/02-subdomain-enumeration|02. استخراج النطاقات الفرعية]] | استخراج النطاقات السلبي والنشط والتخمين | `subfinder`, `chaos`, `puredns`, `dnsx` |
| [[01-reconnaissance/03-port-scanning-and-probing|03. فحص المنافذ والخدمات]] | فحص المنافذ السريع واكتشاف التقنيات وHTTP | `naabu`, `nmap`, `httpx` |
| [[01-reconnaissance/04-crawling-and-endpoint-discovery|04. الزحف وجمع الروابط]] | زحف الأرشيف والزحف الحي واستخراج المسارات | `katana`, `gau`, `waybackurls`, `uro` |
| [[01-reconnaissance/05-javascript-secrets-and-apis|05. أسرار ملفات الجافاسكريبت]] | استخراج التوكنات، الـ API Keys ونقاط النهاية المخفية | `SecretFinder`, `mantra`, `subjs` |
| [[01-reconnaissance/06-parameter-and-content-fuzzing|06. فحص وتخمين الباراميترات]] | اكتشاف الباراميترات المخفية وفحص المجلدات | `arjun`, `ffuf`, `dirsearch` |
| [[01-reconnaissance/nahamsec-recon|⚡ منهجية وسير عمل NahamSec من الفيديو]] | سير العمل العملي من الفيديو وإعداد الخادم والـ One-Liner | `pdctl`, `subfinder`, `alterx`, `katana` |
| [[01-reconnaissance/nahamsec-best-practice|🚀 المنهجية المتكاملة وفق أفضل الممارسات]] | المرجع الشامل والدائم مع سكربت الإنتاج وماذا تفعل بعد الاستطلاع | `dnsx -wd`, `SecretFinder`, `uro`, `arjun` |
| [[01-reconnaissance/nahamsec-recon-to-modules|🧭 خارطة ربط مخرجات الاستطلاع بالأقسام التسعة]] | جدول توجيه دقيق يربط كل ملف نصي بالقسم والملف المستهدف وأدوات متقدمة | `Shodan`, `FFUF VHost`, `ParamSpider`, `Subzy` |

---

## ⚡ قاعدة Ars0n في ترتيب الأهداف (ROI Ranking)
1. **نطاقات فرعية مهجورة / قديمة (Staging / Dev / Test)**: احتمالية الثغرات فيها أعلى بـ 10 أضعاف من النطاق الرئيسي.
2. **واجهات الـ APIs غير الموثقة (`/api/v1`, `/api/internal`)**: أكبر مصدر لثغرات BOLA و BFLA و Mass Assignment.
3. **لوحات الإدارة والبوابات المغلقة**: أهداف ممتازة لتجاوز المصادقة وتصعيد الصلاحيات.
