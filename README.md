# ND ICT HUB – Android app

Offline WebView app (no dependencies, no native code => tiny universal APK, 32-bit + 64-bit, Android 5.0+).

## APK හදාගන්න ක්‍රම
### A) GitHub Actions (පහසුම – PC / Android Studio ඕනේ නෑ)
1. github.com එකේ අලුත් repo එකක් හදන්න (Private වුනාට කමක් නෑ).
2. මේ folder එකේ ඇති සියලු files (.github folder එකත් එක්ක) upload කරන්න.
3. **Actions** tab -> **Build APK** -> ඉවර වෙනකම් ටිකක් ඉන්න (~3-5 min).
4. Run එක open කරලා පහළ **Artifacts -> ND-ICT-HUB-apk** download කරන්න, zip එක extract කරලා `app-debug.apk` install කරන්න.

### B) Android Studio
File -> Open -> මේ folder එක -> Build -> Build APK(s). APK: `app/build/outputs/apk/debug/`

### C) Command line (JDK 17 + Gradle 8.5+)
`gradle assembleDebug`

## ගොනු ව්‍යුහය
- app/src/main/assets/index.html  -> මුළු UI + Code Labs (සියල්ල මෙතන)
- app/src/main/assets/me.jpg      -> header/welcome image (වෙනස් කරන්න පුළුවන්)
- app/src/main/res/drawable/ic_launcher.png -> app icon
