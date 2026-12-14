KAMAL BANK - Android Studio project

Yeh native Android wrapper project hai. Isme Kamal Bank app local assets ke roop mein bundled hai aur WebView localStorage mein entries phone par store karta hai. Internet permission nahi maangi gayi hai.

APK banane ke liye:
1. Computer par Android Studio install karein.
2. ZIP extract karein.
3. Android Studio > Open > extracted KamalBankAndroid folder select karein.
4. Gradle sync complete hone dein. Android SDK Platform 35 install karne ka prompt aaye to install karein.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) select karein.
6. APK aam taur par app/build/outputs/apk/debug/app-debug.apk mein milega.
7. APK ko phone mein bhejein, open karein, aur Android ke prompt par is source se install allow karein.

Note:
- Is chat environment mein Android SDK/Gradle build tools maujood nahi hain, isliye yahan compiled APK banana/verify karna mumkin nahi tha.
- Yeh project source hai, ready-made APK nahi.
- App ka data isi app ke WebView storage mein rehta hai. App data clear/uninstall karne se pehle app ke Reports section se JSON backup export karein.
