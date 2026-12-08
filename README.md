# مكتب عبدالله

## رفع المشروع على GitHub Pages من الهاتف

1. افتح المستودع الذي أنشأته على GitHub.
2. اضغط Add file ثم Upload files.
3. ارفع كل محتويات هذا المجلد كما هي، وليس ملف ZIP نفسه:
   - index.html
   - manifest.json
   - service-worker.js
   - مجلد icons وبداخله الأيقونتان
4. اضغط Commit changes.
5. من Settings ثم Pages:
   - اختر Deploy from a branch
   - اختر Branch: main
   - اختر Folder: / (root)
   - اضغط Save
6. انتظر نشر الموقع، ثم افتح رابط GitHub Pages من Chrome على هاتف Android.
7. من قائمة Chrome اختر Install app أو Add to Home screen.

## ملاحظات مهمة
- يجب فتح التطبيق من رابط HTTPS بعد نشره؛ فتح index.html كملف محلي لا يفعّل التثبيت أو العمل دون إنترنت.
- البيانات محفوظة محليًا في المتصفح على هذا الجهاز فقط، ولا تتزامن تلقائيًا مع جهاز آخر.
- استخدم قسم النسخ الاحتياطي داخل البرنامج لتصدير بياناتك واستعادتها.
- هذه نسخة PWA قابلة للتثبيت، وليست APK.
