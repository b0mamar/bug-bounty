> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[01-reconnaissance/README|🔭 الاستطلاع]]

---

# 🔎 02 - استخراج وتصفية النطاقات الفرعية (Subdomain Enumeration)

> **المرحلة**: 01.2 | **الهدف**: الحصول على القائمة الأكثر شمولاً وتصفية النطاقات الحية بدقة (بدون ضياع في الـ Wildcard).

---

## ⚡ خط سير العمل السريع (Pipeline Script)

```bash
#!/bin/bash
TARGET="target.com"
mkdir -p recon/$TARGET

echo "[+] 1. Passive Subdomain Gathering..."
subfinder -d $TARGET -all -silent > recon/$TARGET/subfinder.txt
chaos -d $TARGET -silent > recon/$TARGET/chaos.txt
curl -s "https://crt.sh/?q=%25.$TARGET&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u > recon/$TARGET/crtsh.txt

cat recon/$TARGET/*.txt | sort -u > recon/$TARGET/all_passive.txt
echo "[+] Total passive subdomains: $(wc -l < recon/$TARGET/all_passive.txt)"

echo "[+] 2. DNS Resolution & Filtering Live Hosts..."
# استخدام dnsx لحل النطاقات وفلترة الخوادم الوهمية (Wildcard DNS)
cat recon/$TARGET/all_passive.txt | dnsx -silent -wd $TARGET -o recon/$TARGET/resolved_subs.txt

echo "[+] 3. Active Permutation & Brute-Force (Optional)..."
# توليد احتمالات باستخدام alterx
alterx -l recon/$TARGET/resolved_subs.txt -silent | dnsx -silent -o recon/$TARGET/permutations_live.txt

cat recon/$TARGET/resolved_subs.txt recon/$TARGET/permutations_live.txt | sort -u > recon/$TARGET/final_subdomains.txt
echo "[+] Final Live Subdomains: $(wc -l < recon/$TARGET/final_subdomains.txt)"
```

---

## 🛡️ تجاوز مشاكل الـ Wildcard DNS
إذا كان الهدف يُرجع استجابة `200` أو عنوان IP لأي نطاق عشوائي مثل `anynonexistent12345.target.com`:
- **الحل**: استخدم خاصية `-wd` (Wildcard Detection) في أداة `dnsx` أو خيار `--wildcard` في `puredns`. هذا يمنع إضافة آلاف النطاقات الوهمية.

---

## 🎯 الأهداف ذات الأولوية القصوى (High Priority Subdomains)
ابحث فوراً بالـ grep عن النطاقات التي تبدأ بـ:
```bash
grep -E "(api|dev|staging|test|admin|internal|corp|vpn|grafana|jenkins|jira|auth)" recon/$TARGET/final_subdomains.txt > recon/$TARGET/high_value_targets.txt
```
