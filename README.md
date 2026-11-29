# FOLLO

تطبيق PWA (Progressive Web App) مع Firebase.

## الملفات
- `index.html` — الصفحة الرئيسية + تسجيل الـ Service Worker + إعدادات Firebase
- `manifest.json` — إعدادات التثبيت كتطبيق
- `sw.js` — الكاش والعمل بدون إنترنت
- `icon-192.png`, `icon-512.png` — أيقونات التطبيق

## التشغيل
1. ضع إعدادات Firebase في `index.html` (متغير `firebaseConfig`).
2. ارفع كل الملفات في نفس المجلد على GitHub Pages أو Firebase Hosting (يجب أن يكون الموقع على HTTPS).
3. افتح الرابط من Chrome ثم اختر "تثبيت التطبيق".

## ملاحظة
عند تعديل أي ملف، غيّر `CACHE = 'follo-v1'` في `sw.js` إلى `follo-v2` وهكذا حتى يصل التحديث للمستخدمين.
