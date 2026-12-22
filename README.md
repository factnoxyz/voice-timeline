# Voice Timeline

ভয়েস ফাইল + স্ক্রিপ্ট দিলে JSON / SRT / TXT ফাইল বানিয়ে দেয়।
Give it a voice file + script, get a JSON / SRT / TXT file with word timings.

## অ্যাপটা কী করে / What it does

1. ভয়েস ফাইল বেছে নাও (MP3 / WAV / M4A) — Pick a voice file
2. স্ক্রিপ্টটা বসাও — Paste the script
3. JSON, SRT বা TXT সিলেক্ট করে **কনভার্ট** চাপো — Choose a format, tap Convert
4. **ডাউনলোড** চাপলে ফাইলটা ফোনের Downloads ফোল্ডারে সেভ হবে — Tap Download; the file saves to Downloads

JSON ফাইলটা ElevenLabs-এর মতো: প্রতিটা শব্দের start/end সময়সহ।
The JSON matches the ElevenLabs style: every word has start/end times.

সব কাজ ফোনের ভেতরেই হয়, ভয়েস কোথাও আপলোড হয় না।
Everything runs on the phone; the voice file is never uploaded.

## APK কীভাবে পাবে / How to get the APK

কোড GitHub-এ তোলার পর APK নিজে নিজেই তৈরি হয়ে যাবে:

1. GitHub-এ এই প্রজেক্টের পেজ খোলো — Open this project on GitHub
2. উপরে **Actions** ট্যাবে যাও — Go to the **Actions** tab
3. সবচেয়ে উপরের **Build APK** রানটায় চাপ দাও (সবুজ টিক থাকলে তৈরি) — Open the latest **Build APK** run
4. নিচে **Artifacts** অংশে `voice-timeline-apk` পাবে, ওটায় চাপ দিয়ে ডাউনলোড করো — Download `voice-timeline-apk` from **Artifacts**
5. ডাউনলোড হওয়া zip খুলে ভেতরের `app-debug.apk` ফোনে ইনস্টল করো — Unzip and install `app-debug.apk`

ইনস্টলের সময় ফোন "unknown app" সতর্কতা দিলে **Install anyway** চাপলেই হবে।
If the phone warns about an unknown app, tap **Install anyway**.

## টেকনিক্যাল / Technical

- Android (Kotlin, single Activity + WebView), minSdk 24, compileSdk 35
- Converter page: `app/src/main/assets/index.html` (plain HTML/CSS/JS, WebAudio)
- Silence detection: RMS threshold ≈ −35 dB, min silence 0.35s
- CI: `.github/workflows/build-apk.yml` builds a debug APK on every push
