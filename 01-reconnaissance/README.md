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
| [01. اكتشاف النطاق والأصول](01-scope-and-asset-discovery.md) | اكتشاف أرقام ASN، شبكات CIDR، والاستحواذات | `amass intel`, `bgpview`, `whois` |
| [02. استخراج النطاقات الفرعية](02-subdomain-enumeration.md) | استخراج النطاقات السلبي والنشط والتخمين | `subfinder`, `chaos`, `puredns`, `dnsx` |
| [03. فحص المنافذ والخدمات](03-port-scanning-and-probing.md) | فحص المنافذ السريع واكتشاف التقنيات وHTTP | `naabu`, `nmap`, `httpx` |
| [04. الزحف وجمع الروابط](04-crawling-and-endpoint-discovery.md) | زحف الأرشيف والزحف الحي واستخراج المسارات | `katana`, `gau`, `waybackurls`, `uro` |
| [05. أسرار ملفات الجافاسكريبت](05-javascript-secrets-and-apis.md) | استخراج التوكنات، الـ API Keys ونقاط النهاية المخفية | `SecretFinder`, `mantra`, `subjs` |
| [06. فحص وتخمين الباراميترات](06-parameter-and-content-fuzzing.md) | اكتشاف الباراميترات المخفية وفحص المجلدات | `arjun`, `ffuf`, `dirsearch` |
| [⚡ منهجية وسير عمل NahamSec من الفيديو](nahamsec-recon.md) | سير العمل العملي من الفيديو وإعداد الخادم والـ One-Liner | `pdctl`, `subfinder`, `alterx`, `katana` |
| [🚀 المنهجية المتكاملة وفق أفضل الممارسات](nahamsec-best-practice.md) | المرجع الشامل والدائم مع سكربت الإنتاج وماذا تفعل بعد الاستطلاع | `dnsx -wd`, `SecretFinder`, `uro`, `arjun` |
| [🧭 خارطة ربط مخرجات الاستطلاع بالأقسام التسعة](nahamsec-recon-to-modules.md) | جدول توجيه دقيق يربط كل ملف نصي بالقسم والملف المستهدف وأدوات متقدمة | `Shodan`, `FFUF VHost`, `ParamSpider`, `Subzy` |

---

## ⚡ قاعدة Ars0n في ترتيب الأهداف (ROI Ranking)
1. **نطاقات فرعية مهجورة / قديمة (Staging / Dev / Test)**: احتمالية الثغرات فيها أعلى بـ 10 أضعاف من النطاق الرئيسي.
2. **واجهات الـ APIs غير الموثقة (`/api/v1`, `/api/internal`)**: أكبر مصدر لثغرات BOLA و BFLA و Mass Assignment.
3. **لوحات الإدارة والبوابات المغلقة**: أهداف ممتازة لتجاوز المصادقة وتصعيد الصلاحيات.
