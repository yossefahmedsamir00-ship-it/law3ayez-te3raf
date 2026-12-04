# لو عايز تعرف

موقع عربي بسيط: تسجيل دخول Google ثم الانتقال إلى خطوة (1).

## تشغيل GitHub Pages
1. افتح Settings في المستودع.
2. من Pages اختر Deploy from a branch.
3. اختر الفرع main والمجلد /(root)، ثم Save.

## تفعيل Google Sign-In
1. افتح Google Cloud Console وأنشئ OAuth Client ID من نوع Web application.
2. أضف رابط GitHub Pages النهائي إلى Authorized JavaScript origins.
3. استبدل `YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com` في `index.html` بالـ Client ID الحقيقي (في موضعَي HTML وJavaScript).
4. أعد تحميل الموقع.

## ملاحظة أمنية
النسخة الحالية تعرض بيانات الحساب في المتصفح فقط لتجربة واجهة تسجيل الدخول. فك ترميز ID token في المتصفح ليس تحققاً أمنياً من الهوية، ولا تستخدمه لحماية بيانات أو صفحات خاصة. لو هتضيف صلاحيات أو بيانات حساسة، اربط تسجيل الدخول بخادم/Backend يتحقق من Google ID token أو استخدم Supabase Auth.

## Cloudflare
يمكن ربط دومين تملكه بـ Cloudflare ثم توجيهه إلى GitHub Pages. لا يمكن إعداد DNS من غير اسم دومين تملكه.
