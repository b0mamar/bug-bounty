> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🌐 01 - اكتشاف النطاق والأصول المؤسسية (Scope & Asset Discovery)

> **المرحلة**: 01.1 | **الهدف**: تحديد جميع أرقام ASN وكتل الـ IP والشركات المستحوذ عليها قبل بدء فحص النطاقات.

---

## ⚡ الأوامر السريعة (One-Liners)

```bash
# 1. البحث عن رقم ASN الخاص بالشركة المستهدفة
curl -s "https://api.bgpview.io/search?query_term=TARGET_NAME" | jq -r '.data.asns[].asn'

# 2. جمع كتل الـ IP (CIDR Blocks) لرقم ASN محدد
whois -h whois.radb.net -- "-i origin AS12345" | grep -Eo "([0-9.]+){4}/[0-9]+" | sort -u > cidrs.txt

# 3. اكتشاف النطاقات التابعة للمؤسسة عبر Amass Intel
amass intel -org "Target Company Name" -max-dns-queries 2500 > domains_from_org.txt

# 4. البحث عبر شهادات SSL (Subject Alternative Names) لكتلة شبكة
tlsx -list cidrs.txt -san -cn -silent -resp-only | sort -u > san_domains.txt
```

---

## 🎯 خطوات العمل الاحترافية

### 1. البحث عن الاستحواذات (Acquisitions & Mergers)
الشركات الكبرى مثل (Uber, Yahoo, Meta) تقوم بشراء شركات ناشئة. غالباً ما تكون خوادم الشركات المستحوذ عليها ضعيفة الحماية لكنها تقع ضمن نطاق الـ Bug Bounty:
- ابحث في موقع **Crunchbase** أو ويكيبيديا عن: `TARGET acquisitions`
- اجمع النطاقات الخاصة بالمنتجات القديمة وأضفها إلى قائمة أهدافك.

### 2. اكتشاف سحابات الشركة (Cloud Infrastructure)
- ابحث عن مساحات التخزين السحابية (AWS S3, GCP Buckets, Azure Blobs) المنسوبة لاسم الشركة:
```bash
# استخدام Cloud_Enum لفحص خدمات السحابة
python3 cloud_enum.py -k target_name -k target_brand
```

### 3. مخرجات هذه المرحلة
بنهاية هذه الخطوة يجب أن يكون لديك ملف:
- `root_domains.txt`: النطاقات الجذرية المؤكدة.
- `cidrs.txt`: عناوين الـ IP الخاصة بخوادم الهدف.
