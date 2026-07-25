# مطبخ هيبتا للأكل البيتي - Hepta Kitchen 👨‍🍳

مشروع موقع "تطبيق الصفحة الواحدة" (مُقسم لملفات منطقية للوضوح) لطلب أكلات بيتي جاهز للإنتاج. مبني باستخدام HTML, CSS, JavaScript (Vanilla ES6)، ومربوط بـ Firebase بالكامل مع لوحة تحكم إدارية.

## 📂 هيكل المشروع
- `firebase.js`: إعدادات الاتصال بقاعدة البيانات.
- `index.html`: واجهة الموقع الرئيسية وعرض المنتجات.
- `product.html`: تفاصيل المنتج والطلب عبر الواتساب.
- `admin-login.html`: شاشة تسجيل دخول الإدارة.
- `dashboard.html`: لوحة التحكم (إضافة، تعديل، حذف، عروض).

## 🚀 طريقة التشغيل المبدئي (Local)
1. قم بإنشاء مجلد جديد وضع فيه جميع الملفات الخمسة المذكورة أعلاه.
2. لا يمكنك فتح الملفات مباشرة عن طريق `file://` بسبب استخدام `type="module"`.
3. يجب استخدام Local Server. إذا كنت تستخدم VS Code، قم بتثبيت إضافة **Live Server**، ثم اضغط كليك يمين على `index.html` واختر "Open with Live Server".

## 🔥 طريقة إعداد Firebase
1. اذهب إلى [Firebase Console](https://console.firebase.google.com/).
2. اضغط على **Add Project** وأنشئ مشروعاً جديداً.
3. داخل المشروع، أضف تطبيق Web `</>` وسجل اسمه.
4. انسخ مصفوفة الإعدادات `firebaseConfig` الناتجة.
5. افتح ملف `firebase.js` في مشروعك واستبدل كائن `firebaseConfig` بالبيانات التي نسختها.

### 🔐 ربط Authentication (تسجيل الدخول)
1. من قائمة Firebase الجانبية، اختر **Authentication**.
2. اضغط على **Get Started** -> **Sign-in method**.
3. قم بتفعيل **Email/Password**.
4. اذهب إلى تبويب **Users** وأضف مستخدم جديد بالبريد الإلكتروني المخصص للإدارة (مثال: `Abdulmonemkaka@gmail.com`) وكلمة مرور قوية.
5. (مهم) في ملف `firebase.js`، تأكد من تغيير قيمة المتغير `ADMIN_EMAIL` ليتطابق مع البريد الذي أنشأته.

### 🗄️ ربط Firestore (قاعدة البيانات)
1. من القائمة، اختر **Firestore Database** واضغط **Create database**.
2. اختر وضع الإنتاج (Production Mode) واختر أقرب سيرفر (مثل europe-west).
3. بعد الإنشاء، اذهب إلى تبويب **Rules**، وقم بتعديل القواعد لتصبح كالتالي (للسماح للقراءة للجميع، والكتابة للأدمن فقط):
```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}