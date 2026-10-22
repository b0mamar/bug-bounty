> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[06-api-and-modern-web/README|🚀 واجهات API والويب الحديث]] / [[06-api-and-modern-web/02-graphql/README|📁 02-graphql]]

---

# 💥 حجب الخدمة بالاستعلامات المتداخلة (Circular Nested Query DoS)

> **المرحلة**: 06.2 | **الخطورة**: Medium / High | **متوسط المكافأة**: $500 - $2,000

---

## ⚡ استغلال العلاقات الدائرية (Circular Relationship)
إذا كان كائن `User` يحتوي على `Friends` وكل `Friend` هو `User`:
```graphql
query {
  user(id: 1) {
    friends {
      friends {
        friends {
          friends {
            friends {
              name
            }
          }
        }
      }
    }
  }
}
```
إذا لم يكن السيرفر يحدد عمق الاستعلام (Max Query Depth)، فإن هذا الطلب يُجبر قاعدة البيانات على استهلاك 100% من المعالج والذاكرة ويوقف الخدمة فوراً.
