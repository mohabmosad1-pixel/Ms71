MS POS — الحزمة المرتبة والجاهزة للرفع على GitHub وبناء EXE و Firebase/Netlify
==================================================================================

هيكل الملفات داخل المجلد:
- package.json                     : إعدادات Electron و electron-builder لبناء نسخة الويندوز.
- main.js                          : نقطة تشغيل برنامج الويندوز (تفتح public/index.html مباشرة بدون شاشة بيضاء).
- .github/workflows/build-win.yml  : ملف البناء التلقائي على GitHub Actions لإخراج ملف .exe.
- firebase.json                    : إعدادات استضافة Firebase Hosting لمجلد public.
- .firebaserc                      : ربط المشروع بـ Firebase (ms-pos-a43c8).
- public/index.html                : ملف النظام الرئيسي الكامل والمربوط بالسحابة.
- public/manifest.json             : إعدادات تطبيق الويب التقدمي (PWA).
- public/sw.js                     : ملف العمل أوفلاين للويب.
- public/icon.svg                  : أيقونة التطبيق الرسمية.

طريقة الرفع على GitHub:
1. فك ضغط الملف MS-POS-Ready.zip.
2. ارفع جميع الملفات والمجلدات الموجودة بداخله (بما فيها مجلد .github ومجلد public) إلى مستودع Ms39 على GitHub.
3. سيبدأ GitHub Actions تلقائياً ببناء ملف التثبيت MS POS Platform Setup 2.4.0.exe بدون شاشة بيضاء.
