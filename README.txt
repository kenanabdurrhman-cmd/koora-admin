حزمة البداية لإدارة مباريات كورة لايف

محتويات الحزمة:
1) admin.html: لوحة إدارة خاصة (تسجيل دخول، إضافة، تعديل، حذف).
2) public-widget.html: كود عرض المباريات في قالب بلوجر.
3) firestore.rules: قواعد قاعدة البيانات (قراءة عامة، والكتابة لحساب المدير فقط).

قبل التشغيل:
- أنشئ مشروعًا في https://console.firebase.google.com/
- أضف تطبيق Web وانسخ firebaseConfig.
- فعّل Authentication > Email/Password وأنشئ مستخدم المدير.
- أنشئ Cloud Firestore Database.
- تم إدخال إعدادات مشروع koora-live-890ea في الملفين تلقائيًا؛ لا تستبدلها.
- في firestore.rules استبدل PUT_ADMIN_EMAIL_HERE بنفس بريد حساب المدير الذي أنشأته في Authentication، ثم اضغط Publish. لا تترك النص كما هو.
- استضف admin.html على HTTPS (مثل GitHub Pages) ولا تضعه كملف عام مكشوف بلا حماية؛ قواعد Firestore هي الحماية الفعلية.
- ضع كود public-widget.html في موضع عرض المباريات بالقالب.

ملاحظات:
- لوحة الإدارة والواجهة تستخدمان Firebase SDK 10.12.5 عبر CDN.
- التواريخ تحفظ بصيغة YYYY-MM-DD، ويعرض كود الواجهة مباريات اليوم حسب تاريخ جهاز الزائر.
- تحتاج استعلامات Firestore إلى فهرس مركب date + time؛ إذا طلب Firebase إنشاءه، افتح الرابط الذي يظهر في رسالة الخطأ وأنشئ الفهرس.
- لا تشارك كلمة مرور حساب المدير.
- بيانات Firebase web config ليست كلمة مرور؛ حماية الكتابة تعتمد على Authentication وقواعد Firestore.
