تطبيق مبيعات ShieldGuard — خطوات التشغيل (مرة واحدة، حوالي 15 دقيقة)

الملفات: index.html, config.js, manifest.json, sw.js, icon-192.png, icon-512.png, firestore.rules
كلهم لازم يتحطوا في أول مجلد (root) في المستودع على GitHub.

== 1) إنشاء مشروع Firebase (مجاني) ==
1. افتح console.firebase.google.com وسجّل بحساب Google، واضغط Add project (ممكن تقفل Google Analytics).
2. من القائمة: Build > Authentication > Get started > Sign-in method > فعّل Email/Password.
3. في تبويب Users اضغط Add user وضيف: إيميل المدير + إيميل وباسورد لكل مندوب (من 1 لـ 3).
4. Build > Firestore Database > Create database > اختار أقرب منطقة > Production mode.
5. في تبويب Rules: امسح الموجود وانسخ محتوى ملف firestore.rules، وبدّل OWNER_EMAIL_HERE
   بإيميل المدير بحروف صغيرة (نفس إيميل الخطوة 3)، ثم Publish.
6. Project settings (أيقونة الترس) > General > Your apps > اضغط أيقونة الويب </> وسجّل تطبيق باسم أي حاجة.
   هيظهرلك firebaseConfig: انسخ apiKey و projectId.
7. افتح config.js وحط القيم: apiKey و projectId و ownerEmail (إيميل المدير).

== 2) الرفع على GitHub Pages ==
1. أنشئ مستودع جديد (Public) على github.com.
2. ارفع كل الملفات في أول المجلد (Add file > Upload files).
3. Settings > Pages > Source: Deploy from a branch > main / (root) > Save.
4. بعد دقيقة هيظهر الرابط: https://اسمك.github.io/اسم-المستودع/
5. افتح الرابط من موبايل كل مندوب (Chrome) واضغط «تثبيت»، وعلى iPhone: مشاركة > إضافة إلى الشاشة الرئيسية.

== 3) أول استخدام ==
- المدير يدخل > تبويب المخزون > «+ توريد» لكل منتج.
- لتحديث التطبيق بعد أي تعديل: غيّر رقم sg-sales-v1 في sw.js.
- لتغيير اسم المندوب اللي بيظهر: في Firebase Authentication عدّل Display name (وإلا بيظهر أول الإيميل).

== ملاحظات ==
- المندوب يشوف مبيعاته بس، والمدير يشوف الكل — ده متطبق في قواعد Firestore (مش مجرد إخفاء في الشاشة).
- لو النت قطع: العملية بتتحفظ على الموبايل وتتبعت أول ما النت يرجع.
- الأسعار بتتكتب يدويًا لكل صنف (سعر الوحدة) في كل عملية.
- لو سيبت config.js فاضي التطبيق بيشتغل «وضع تجريبي» على الموبايل ده بس (للتجربة).
