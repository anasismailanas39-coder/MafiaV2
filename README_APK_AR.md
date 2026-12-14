# تحويل لعبة MAFIA إلى ملف APK للأندرويد

يحتوي هذا المجلد على مشروع **Capacitor Android** جاهز لتحويل لعبة المافيا إلى تطبيق أندرويد (`.apk`).

## الطريقة 1: بناء ملف APK سحابياً بدون تثبيت برامج (عبر GitHub Actions)
1. أنشئ مستودعاً (Repository) جديداً على حسابك في GitHub.
2. ارفع جميع ملفات هذا المجلد المضغوط داخله.
3. انتقل إلى تبويب **Actions** في GitHub، وشغّل **Build MAFIA Android APK**.
4. خلال دقيقتين سيظهر لك ملف `MAFIA-debug-apk` جاهز للتحميل بصيغة `.apk` وتثبيته على أي هاتف أندرويد.

## الطريقة 2: عبر Android Studio على جهازك
1. تأكد من تثبيت **Node.js** و **Android Studio**.
2. افتح موجه الأوامر داخل هذا المجلد ونفّذ:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. من قائمة **Build** في Android Studio اختر **Build Bundle(s) / APK(s) > Build APK(s)**.

## الطريقة 3: تحويل رابط الويب إلى APK خلال دقيقة (PWABuilder)
يمكنك أيضاً نسخ رابط التطبيق المباشر ولصقه في موقع **pwabuilder.com** لتوليد حزمة أندرويد (.apk) جاهزة مباشرة لأن هذا التطبيق مهيأ بالكامل كـ PWA.
