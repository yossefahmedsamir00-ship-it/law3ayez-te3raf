# بسم الله الرحمن الرحيم

موقع عربي بسيط: تسجيل دخول Google ثم الانتقال إلى خطوة (1).

## تشغيل الموقع
المصدر موجود في هذا المستودع. لتشغيله على GitHub Pages:
1. افتح Settings في المستودع.
2. من Pages اختر Deploy from a branch.
3. اختر الفرع main والمجلد /(root)، ثم Save.

## Google Sign-In
1. أنشئ OAuth Client ID من نوع Web application في Google Cloud Console.
2. أضف عنوان الموقع الفعلي إلى Authorized JavaScript origins.
3. لو هتشغّل الموقع من خلال Cloudflare Tunnel الحالي، أضف هذا الـ origin:
   https://altered-rod-colony-arrangements.trycloudflare.com
4. استبدل `YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com` في `index.html` بالـ Client ID الحقيقي (في موضعَي HTML وJavaScript).
5. احفظ التغييرات وأعد تحميل الموقع.

**مهم:** رابط `trycloudflare.com` هو Quick Tunnel مؤقت، وقد يتغير عند إعادة تشغيل الـ Tunnel. كمان لازم يكون فيه Web server شغال على الجهاز/الخدمة اللي الـ Tunnel موصّله؛ إضافة الرابط في GitHub وحدها لا تنشر الموقع عليه.

## ملاحظة أمنية
النسخة الحالية واجهة تجريبية تعرض بيانات الحساب في المتصفح. فك ترميز ID token في المتصفح ليس تحققاً أمنياً من الهوية، فلا تستخدمه لحماية بيانات أو صفحات خاصة. قبل استخدام تسجيل الدخول كحماية فعلية، يلزم Backend يتحقق من Google ID token أو استخدام Supabase Auth.

## Cloudflare
لو هدفك رابط دائم، استخدم دومين تملكه واربطه بـ Cloudflare. لا تشارك Google Client Secret أو أي مفاتيح خاصة داخل ملفات الموقع أو المحادثات.
