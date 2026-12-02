# Spendy — build the Android APK

## Option A: build in the cloud (no Android Studio needed)
1. Create a free GitHub account and a new empty repository.
2. Upload every file in this folder (keep the .github folder) to the repository.
3. Open the repository's Actions tab. The "Build APK" workflow runs automatically (about 5 minutes).
4. Open the finished run, download the "AA-apk" artifact, unzip it and copy app-debug.apk to your phone.
5. On the phone, open the file and allow "Install unknown apps" when asked.

## Option B: build on your computer
Requires Node 18+, JDK 17 and Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android   # then Build > Build APK(s)

The app lives in www/index.html. Data is stored on the phone only.
