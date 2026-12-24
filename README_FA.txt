پروژه اندروید بازی «آزمایشگاه واکنش‌ها»

این پروژه فایل HTML بازی و هر سه مدل GLB را داخل assets قرار می‌دهد و بازی را در WebView اندروید اجرا می‌کند.
برای بارگذاری صحیح مدل‌ها از WebViewAssetLoader استفاده شده است؛ بنابراین آدرس‌های نسبی ./girl.glb و ./model.glb و ./ctable.glb از پوشه assets خوانده می‌شوند.

ساخت APK:
1) Android Studio را نصب کنید.
2) پوشه PeriodicLabAndroid را در Android Studio باز کنید.
3) اجازه دهید Gradle Sync و دانلود وابستگی‌ها کامل شود.
4) از منوی Build گزینه Build Bundle(s) / APK(s) > Build APK(s) را بزنید.
5) فایل خروجی معمولاً در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

نکته مهم: بازی برای بارگذاری Three.js و GLTFLoader از CDN استفاده می‌کند؛ برای اجرای کامل، اینترنت دستگاه باید روشن باشد. فایل‌های GLB داخل خود برنامه بسته‌بندی شده‌اند و نیازی به کپی جداگانه آن‌ها روی گوشی نیست.
