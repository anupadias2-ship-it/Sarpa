# Sarpa (සර්පයා): Android APK ව්‍යාපෘතිය

ගේම් එක `www/index.html` ෆයිල් එකේ තියෙනවා. ඒක Capacitor හරහා Android ඇප් එකක් බවට හරවනවා.

## ක්‍රමය 1: GitHub හරහා (Android Studio ඕනේ නෑ)

1. github.com එකේ නොමිලේ ගිණුමක් හදාගන්න (නැත්නම්).
2. අලුත් repository එකක් හදන්න (Private වුනත් කමක් නෑ).
3. මේ ෆෝල්ඩරයේ ඇති සියලු ෆයිල් (`.github` ෆෝල්ඩරය ඇතුළුව) repository එකට upload කරන්න.
4. repository එකේ **Actions** tab එකට ගිහින් **Build APK** workflow එක ඉවර වෙනකම් (මිනිත්තු 5-10) ඉන්න.
5. ඉවර වුනාම ඒ run එක ඇතුළේ **Artifacts** යටතේ `sarpa-apk` බාගන්න. ඒ zip එක ඇතුළේ `app-debug.apk` තියෙනවා.

## ක්‍රමය 2: ඔබේ පරිගණකයේ (Android Studio සමඟ)

1. Node.js (18+), JDK 17 සහ Android Studio install කරන්න.
2. මේ ෆෝල්ඩරයේ terminal එකක් විවෘත කරලා මේවා දුවන්න:

```
npm install
npx cap add android
npx cap sync android
npx cap open android
```

3. Android Studio එකේ **Build > Build APK(s)** එබුවම APK එක හැදෙනවා.

## ෆෝන් එකේ install කිරීම

APK ෆයිල් එක ෆෝන් එකට යවලා open කරන්න. "Install unknown apps" අවසර ඉල්ලුවොත් ඒක ඉඩ දෙන්න.

## සටහන්

- මේ හැදෙන්නේ **debug APK** එකක්. ඒක ඔබේම ෆෝන් එකේ install කරන්න හොඳයි. Google Play එකට දාන්න නම් signed release build එකක් (AAB) වෙනම හදන්න ඕනේ.
- `capacitor.config.json` හි `appId` (`com.example.sarpa`) ඔබේම එකකට වෙනස් කරන්න (උදා: `com.yourname.sarpa`). Play Store එකට දැම්මාම ඒක අද්විතීය වෙන්න ඕනේ.
- ෆොන්ට් Google Fonts වලින් එන නිසා offline වෙලාවට system font එක පෙන්වයි. ගේම් එක දිගටම වැඩ කරයි.
