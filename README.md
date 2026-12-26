# حسابات Lens Aura — تطبيق الجملة

تطبيق ثابت (static) بالكامل: ملف واحد `index.html` + service worker + manifest + أيقونات.
مفيش build step، مفيش سيرفر، مفيش قاعدة بيانات — البيانات محفوظة في المتصفح على الجهاز.

## النشر على GitHub Pages

1. اعمل ريبو جديد باسم `hesabat` (Public).
2. ارفع الملفات دي في الجذر: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main` / folder `/ (root)` → Save.
4. بعد دقيقة اللينك يبقى: `https://<username>.github.io/hesabat/`
5. افتحه من الموبايل، وبعدين Safari → Share → Add to Home Screen.

## ملاحظات

- البيانات في `localStorage` تحت المفتاح `lensaura.wholesale.v1`. مسح بيانات المتصفح بيمسحها.
- النسخة الاحتياطية: زرار ⤓ فوق → «احفظ نسخة» بيفتح شيت المشاركة (Save to Files → iCloud Drive). الاسترجاع من نفس الصفحة.
- أيقونة/اسم التطبيق في manifest.
