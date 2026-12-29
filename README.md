# Tuition & Cash Flow – একই APK

একটা APK-তে দুটো অংশ:
- **টিউশন ট্র্যাকার** (`app/src/main/assets/tuition.html`)
- **ক্যাশ ফ্লো** (`app/src/main/assets/cashflow.html`)

প্রথমে হাব পেজ (`index.html`) আসে, সেখান থেকে বেছে নিতে হয়। দুটোর data আলাদা storage key-তে থাকে, তাই একটার data অন্যটায় যায় না।

## ফাইল কাঠামো
- `app/src/main/assets/index.html` — হাব (ভাষা বদল, বাছাই)
- `app/src/main/assets/tuition.html` — টিউশন ট্র্যাকার
- `app/src/main/assets/cashflow.html` — ক্যাশ ফ্লো
- `app/src/main/java/.../MainActivity.java` — Android নেটিভ কোড (নোটিফিকেশন, ব্যাকআপ সেভ)
- `app/build.gradle` — version 2.1 (versionCode 4)

## APK বানানো
1. GitHub-এ repository বানিয়ে এই folder-এর সব file upload করো (`.github` সহ)।
2. Actions → **Build Android APK** → **Run workflow**।
3. শেষ হলে Artifacts থেকে `tuition-cashflow-apk` ডাউনলোড করে `app-debug.apk` ইনস্টল করো।

## গুরুত্বপূর্ণ
- ডেটা ফোনের app storage-এ থাকে; uninstall করলে হারাবে। আগে প্রতিটি অংশের Backup নিয়ে রাখো।
- টিউশনের ক্লাস রিমাইন্ডার নোটিফিকেশনে ট্যাপ করলে সরাসরি টিউশন অংশ খুলবে।
- Android back বোতাম: অংশের ভেতর থেকে হাবে ফেরে, হাবে থাকলে অ্যাপ বন্ধ হয়।
- এটা debug APK, personal ব্যবহারের জন্য ঠিক আছে।
