# 🌐 مرحلة البنية التحتية والبروكسي العكسي (Edge & Infrastructure)

> **المرحلة**: 02 في دورة حياة الـ Bug Bounty | **التركيز**: الهجمات المعمارية على الكاش، موازنات الأحمال (Load Balancers)، وموزعات الخدمة العكسية (Reverse Proxies).

هذه الفئة من الثغرات مستوحاة مباشرة من منهجية **Ars0n Security** وأبحاث **James Kettle (PortSwigger)**، وتعتبر من أعلى الثغرات تقييماً في برامج المكافآت لأنها تضرب طبقة البنية التحتية وتؤثر على جميع المستخدمين في آنٍ واحد.

---

## 📑 محتويات هذه المرحلة

| الهجوم | الوصف | الخطورة |
|---|---|---|
| [[02-edge-and-infrastructure/01-reverse-proxy-hop-by-hop-headers|01. ترويسات Hop-by-Hop وتجاوز الوكيل]] | حذف ترويسات المصادقة أو تجاوز WAF عبر `Connection: close` | High |
| [[02-edge-and-infrastructure/02-web-cache-poisoning|02. تسميم الكاش (Web Cache Poisoning)]] | إجبار الكاش على تخزين استجابة خبيثة وتوزيعها للضحايا | High / Critical |
| [[02-edge-and-infrastructure/03-web-cache-deception|03. خداع الكاش (Web Cache Deception)]] | خداع الكاش لتخزين بيانات المستخدم الحساسة في ملف عام | High / Critical |
| [[02-edge-and-infrastructure/04-http-request-smuggling|04. تهريب طلبات HTTP (HTTP Request Smuggling)]] | عدم تزامن الواجهة الأمامية والخلفية (CL.TE / TE.CL) | Critical |
| [[02-edge-and-infrastructure/05-subdomain-takeover|05. الاستيلاء على النطاقات الفرعية (Subdomain Takeover)]] | حجز سجلات CNAME المعلقة في AWS S3 أو GitHub أو Heroku | High / Critical |
| [[02-edge-and-infrastructure/06-crlf-injection|06. حقن ترويسات الاستجابة (CRLF Injection)]] | كسر أسطر HTTP وحقن كوكيز وتجاوز فلاتر الحماية | Medium / High |
