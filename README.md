# بلاش PWA — خطوات التشغيل (كلها مجانية)

1. أنشئ مشروعاً في supabase.com. من SQL Editor الصق schema.sql كاملاً ثم Run.
2. Project Settings > API: انسخ Project URL ومفتاح anon (publishable)، وضعهما في أول سكربت داخل index.html بدل PUT_YOUR_...
3. Authentication > Providers > Email: عطّل "Confirm email" للتجربة السريعة، أو اتركه مفعلاً.
4. اجعل نفسك مديراً بعد إنشاء حسابك في التطبيق (SQL Editor):
   update profiles set role='admin' where id=(select id from auth.users where email='ayadmahdi787@gmail.com');
   ولتفعيل حساب تاجر: update profiles set is_merchant=true where id='...';
5. ارفع المجلد كما هو على استضافة مجانية بـ HTTPS (Cloudflare Pages أو Netlify أو GitHub Pages). افتح الرابط من الجوال وجرّب: تسجيل، نشر عرض بصور، حجز بحسابين، تأكيد الاستلام من الطرفين.
6. Google Play: ادخل pwabuilder.com بالرابط، ولّد حزمة Android (TWA)، وارفعها في Play Console. حساب شخصي جديد يحتاج اختباراً مغلقاً بـ 12 مختبراً لمدة 14 يوماً قبل النشر العام. ابدأ بفتح الحساب الآن.

## ما ينقص قبل النشر على المتجر
- صفحة سياسة خصوصية (رابط مطلوب في Play Console) وخيار حذف الحساب (تحقق من متطلبات Play الحالية).
- لوحة الإدارة، الإشعارات الفورية، واجهة التاجر وPremium، ومراجعة البلاغات: لم تُبنَ في هذه المرحلة.
- الكود لم يُجرَّب على Supabase حقيقي. اختبره كاملاً قبل أي مستخدمين.
