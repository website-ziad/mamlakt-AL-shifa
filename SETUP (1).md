# تشغيل مملكة العيادات

الملفات: index.html (التطبيق) + sw.js (الإشعارات) + firestore.rules + firebase.json

## ربط قاعدة البيانات (Firebase مربوط فعلاً بمشروع mamlket-el-ayadat)
1. افتح Firebase Console ← المشروع mamlket-el-ayadat ← Firestore Database ← Rules
2. الصق محتوى firestore.rules واضغط Publish (ده بيفتح كمان مجموعة الصور media).
3. Authentication ← Sign-in method ← فعّل Phone.
4. Authentication ← Settings ← Authorized domains ← ضيف دومين موقعك.
5. للكود SMS الحقيقي: خطة Blaze + SMS region policy ← اسمح بمصر.

## النشر (لازم من لينك https مش من ملف)
npm i -g firebase-tools
firebase login
firebase deploy --only hosting,firestore
اللينك هيكون: https://mamlket-el-ayadat.web.app

حط الأربع ملفات في نفس المجلد قبل ما تنشر.
