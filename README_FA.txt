CAREER RESCUE - پروژه اندروید
نسخه: 1.0.0 (پوسته اندروید اولیه)

این پروژه، رابط ادغام‌شده Career Rescue را در یک برنامه اندرویدی WebView بسته‌بندی می‌کند.
فایل اصلی برنامه در مسیر زیر قرار دارد:
app/src/main/assets/index.html

ساخت APK با GitHub Actions:
1) یک مخزن جدید در GitHub بساز.
2) تمام محتویات این پوشه را در مخزن بارگذاری کن.
3) وارد زبانه Actions شو.
4) گردش‌کار Build Career Rescue APK را انتخاب و Run workflow را اجرا کن.
5) پس از پایان موفق، از بخش Artifacts فایل Career-Rescue-APK را دانلود کن.
6) ZIP خروجی را باز کن و app-debug.apk را به گوشی منتقل و نصب کن.

ساخت محلی (نیازمند Android SDK و Gradle):
  gradle assembleDebug
خروجی:
  app/build/outputs/apk/debug/app-debug.apk

یادداشت فنی:
- minSdk برابر 23 است.
- JavaScript و DOM Storage فعال‌اند تا رابط و localStorage کار کنند.
- برنامه برای اجرای محلی از assets استفاده می‌کند و برای بخش‌های اصلی به اینترنت نیاز ندارد.
- همگام‌سازی آنلاین و API واقعی بازیکنان/مربیان هنوز پیاده‌سازی نشده است.
- APK فعلی نسخه debug است و برای انتشار عمومی باید نسخه release امضاشده ساخته شود.
