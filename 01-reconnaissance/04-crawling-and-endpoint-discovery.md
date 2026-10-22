> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🕷️ 04 - الزحف واستخراج الروابط والمسارات (Crawling & URL Discovery)

> **المرحلة**: 01.4 | **الهدف**: استخراج كل مسار تم تسجيله تاريخياً أو يتم استخدامه حالياً داخل التطبيق.

---

## ⚡ استخراج الروابط (Dual-Engine: Archive + Live Crawling)

```bash
TARGET="target.com"

# 1. جمع الروابط من الأرشيف التاريخي (Wayback, AlienVault, CommonCrawl)
gau --subs $TARGET | uro > urls_archive.txt

# 2. الزحف الحي باستخدام Katana (الزحف مع تحليل الجافاسكريبت بدون متصفح ثقيل)
katana -list live_hosts.txt -silent -depth 3 -jc -kf -fx -o urls_live.txt

# 3. دمج وتنظيف وتصفية الروابط
cat urls_archive.txt urls_live.txt | uro > all_urls_clean.txt
echo "[+] Cleaned URLs ready: $(wc -l < all_urls_clean.txt)"
```

---

## 🎯 تصنيف الروابط لأغراض الاختبار المباشر

### أ) استخراج روابط الـ APIs والنقاط الحساسة
```bash
cat all_urls_clean.txt | grep -E "(\/api\/|\/v[0-9]\/|\/graphql|\/rest\/|\/internal\/|\/private\/)" | sort -u > api_endpoints.txt
```

### ب) استخراج الروابط التي تحتوي على معرفات (أهداف BOLA / IDOR)
```bash
# روابط تحتوي على أرقام في المسار
cat all_urls_clean.txt | grep -E "\/[0-9]{1,8}(\/|\?|$)" | sort -u > idor_path_targets.txt

# روابط تحتوي على باراميترات معرفات (id=, user=, doc=, order=)
cat all_urls_clean.txt | grep -Ei "\?(.*&)?(id|user|user_id|account|order|file|doc|profile)=" | sort -u > idor_param_targets.txt
```

### ج) استخراج ملفات الجافاسكريبت
```bash
cat all_urls_clean.txt | grep -E "\.js(\?.*)?$" | sort -u > js_files.txt
```
