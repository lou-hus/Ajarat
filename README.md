# Ajarat App - Real Estate & Housing Rentals 🏠✨

تطبيق مودرن واحترافي لعرض العقارات وتأجير السكن، مبني بهيكلية قوية ونظيفة تضمن كفاءة الأداء وسهولة التعديل.

---

## 🚀 Architecture & Core Features (بنية التطبيق والميزات)

المشروع مبني بأسلوب Feature-First Architecture (التقسيم بحسب الميزة)، وهو الأسلوب المعتمد بالشركات الكبيرة لضمان عزل الأكواد وتنظيمها.

### الميزات الحالية بالتطبيق:

- 🔐 **Authentication (auth)**: نظام تسجيل دخول وإنشاء حساب آمن مع إدارة التوكن (SharedPreferences).
- 🏠 **Apartment Management (apartment)**: عرض الشقق والعقارات المتاحة مع تفاصيلهAdvanced Filteringtering\*\*: فلاتر متطورة وبحث ذكي ليسهل على المستخدم تصفح العقارات.
- ❤️ **Favorites (favorites)**: ميزة إضافة العقارات إلى المفضلة للوصول اBooking System (booking) (booking)**: نظام إدارة الحجوزات وجدولة الإيMessages (messages)(messages)**: قسم المحادثات والتواصل داخل الProfile (profile) (profile)\*\*: إدارة الملف الشخصي للمستخدم وإعداداته.

---

## 🛠️ Tech Stack (التقنيات الFrontend:\*Frontend:** Flutter & Dart (State Management via PBackend API:ckend API:** Laravel (RESTful API IntLocal Storage:l Storage:\*\* sqflite & shared_preferences

### هيكلية المجلدات النظيفة:

`text
lib/
├── core/ # الملفات المشتركة: API Clients, Constants, Themes, Utilities
└── features/ # الميزات المعزولة: (auth, apartment, booking, etc.)
