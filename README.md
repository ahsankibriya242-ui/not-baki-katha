# খাতা (Android APK প্রজেক্ট)

পেমেন্ট ছাড়া অফলাইন-ফার্স্ট ডিজিটাল খাতা। কোনো পারমিশন লাগে না (ইন্টারনেট, SMS, কন্ট্যাক্ট, স্টোরেজ কিছুই না)। ডেটা শুধু ফোনে থাকে।

## APK বানানোর দুটো উপায়

### ১. GitHub দিয়ে (কম্পিউটার লাগলে সবচেয়ে সহজ, Android Studio লাগে না)
1. github.com-এ একটা নতুন repository খুলুন।
2. এই ZIP এক্সট্র্যাক্ট করে ভেতরের সব ফাইল ও ফোল্ডার (`.github` সহ) repository-তে আপলোড করুন (Add file → Upload files)।
3. Actions ট্যাবে "Build APK" চলবে (না চললে Run workflow চাপুন)। প্রায় ৩–৫ মিনিট লাগে।
4. শেষ হলে ওই run খুলে নিচের Artifacts থেকে `khata-apk` ডাউনলোড করুন। ZIP খুললে `app-debug.apk` পাবেন।

### ২. Android Studio দিয়ে
1. Android Studio-তে এই ফোল্ডারটি Open করুন।
2. Gradle sync শেষ হলে Build → Build APK(s)।
3. APK পাবেন `app/build/outputs/apk/debug/app-debug.apk`-এ।

## ফোনে ইন্সটল
APK ফাইল ফোনে নিয়ে খুলুন। "Unknown sources" বা "এই উৎস থেকে ইন্সটল" অনুমতি চাইলে দিন। Android 10 বা তার উপরে চলবে।

## জেনে রাখুন
- এটা debug কী দিয়ে সাইন করা। নিজের ব্যবহারের জন্য ঠিক আছে, Play Store-এ দিতে হলে release কী লাগবে।
- ডেটা ব্যাকআপ: সেটিংস থেকে JSON ব্যাকআপ নিলে ফাইল Downloads ফোল্ডারে যায়। অ্যাপ আনইন্সটল করলে ডেটা মুছে যায়, তাই ব্যাকআপ রাখুন।
- ক্লাউড সিঙ্ক এই APK-তে নেই।
