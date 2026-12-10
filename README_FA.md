# ساخت APK اپلیکیشن AI Assistant

این پروژه یک پوسته اندرویدی سبک برای وب‌اپ فعلی شماست. محتوای سایت را از آدرس
`https://ai-danyar.kdns.fr/` داخل WebView امن بارگذاری می‌کند.

## ساخت APK با GitHub Actions
1. محتویات این پوشه را در ریشه یک مخزن GitHub جدید یا مخزن موجود آپلود کنید.
2. از تب **Actions**، workflow با نام **Build Android APK** را باز کنید.
3. روی **Run workflow** بزنید (یا پس از push خودکار اجرا می‌شود).
4. پس از پایان موفق، وارد اجرای workflow شوید و از بخش **Artifacts** فایل
   `ai-assistant-debug-apk` را دانلود کنید.
5. ZIP دریافتی را باز کنید و `app-debug.apk` را روی گوشی اندروید نصب کنید.

## نکات
- نام موقت برنامه: AI Assistant
- شناسه برنامه: `com.danyar.aiassistant`
- حداقل نسخه: Android 6.0 (API 23)
- این خروجی debug برای نصب و آزمایش است. برای انتشار رسمی در Google Play باید
  نسخه release با کلید امضای اختصاصی ساخته شود.
- سایت و Cloudflare Worker باید آنلاین باشند؛ این APK نسخه آفلاین مستقل از مدل نیست.
- کلید Gemini در APK قرار نمی‌گیرد و باید فقط در Cloudflare Worker secret باقی بماند.
