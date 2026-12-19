# ChatBond — Android APK Project

এটি আপনার দেওয়া ChatBond HTML ডেমো UI-কে Android WebView অ্যাপে প্যাকেজ করার জন্য সাজানো Gradle project।

## GitHub থেকে APK তৈরি (মোবাইল দিয়েও করা যাবে)

1. ZIP extract করুন।
2. Extract করা `ChatBond` ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার GitHub repository-র root-এ upload করুন। ZIP ফাইলটিকে ZIP হিসেবেই upload করবেন না।
3. একই নামের ফাইল থাকলে replace করুন। বিশেষ করে `.github/workflows/android.yml` এবং `settings.gradle` আপডেট হবে।
4. GitHub-এ **Commit changes** করুন।
5. Repository-র **Actions** tab খুলুন।
6. **Build ChatBond APK** workflow নির্বাচন করুন। Push-এর পর এটি নিজে থেকেই শুরু হওয়ার কথা; না হলে **Run workflow** চাপুন।
7. সবুজ সফল run খুলে নিচের **Artifacts** থেকে `ChatBond-APK` ডাউনলোড করুন।
8. ZIP extract করে `app-debug.apk` Android ফোনে ইনস্টল করুন।

## Project structure

- `build.gradle` — Android Gradle Plugin 8.7.3
- `settings.gradle` — `:app` module অন্তর্ভুক্ত
- `app/build.gradle` — Android application module
- `app/src/main/AndroidManifest.xml` — launcher activity
- `app/src/main/java/com/example/chatbond/MainActivity.java` — WebView activity
- `app/src/main/assets/index.html` — মূল ChatBond UI
- `.github/workflows/android.yml` — GitHub Actions APK build

## গুরুত্বপূর্ণ সীমাবদ্ধতা

এই অ্যাপটি আপনার দেওয়া HTML-এর অফলাইন demo। এতে নমুনা কন্টাক্ট ও লোকাল demo message UI আছে; বাস্তব multi-user chat, login, message sync বা server/database backend নেই।
এটি debug APK তৈরি করে; Play Store release-এর জন্য আলাদা signed release configuration প্রয়োজন।
