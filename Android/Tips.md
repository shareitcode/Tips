# 📱Start emulator
1. Emulator listing

`emulator -list-avds`

2. Start emulator

`emulator -avd avd_name`

# 📱List devices
`adb devices -l`

# Install APK
`adb -s {DEVICE_ID} install {APK}`

# 🔍 Find your keystore's signature
keytool -list -keystore {filename}.keystore

# 🔗 Android Deep Links
## Creation
https://developers.google.com/digital-asset-links/tools/generator?hl=fr

## Check
https://developer.android.com/training/app-links/verify-android-applinks?hl=fr

`adb shell pm verify-app-links --re-verify {package-name}`

`adb shell pm get-app-links {package-name}`

## Microsoft App Link (MAUI)
https://learn.microsoft.com/en-us/dotnet/maui/android/app-links?view=net-maui-8.0#test-an-app-link

## Tester
adb shell am start -W -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d YOUR_URI_HERE

# ✅ Vérifier les infos du paquet
``` powershell
aapt dump badging {nom-du-paquet}.apk  | Select-String -Pattern "version"
```
