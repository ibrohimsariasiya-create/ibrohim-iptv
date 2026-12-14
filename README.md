# IBROHIM IPTV — APK (telefon + Android TV)

1. GitHub'da yangi **private** repo oching va shu papkadagi hamma narsani yuklang (`.github` papkasi bilan).
2. Repo > **Actions** > **Build APK** > **Run workflow**.
3. 5–10 daqiqadan so‘ng ish tugagach, pastdagi **Artifacts** bo‘limidan `IBROHIM-IPTV-apk` ni yuklab oling (ichida `app-debug.apk`).
4. APK ni telefon yoki TV'ga o‘rnating (TV uchun: "Send Files to TV", USB flesh yoki `adb install`).

Eslatma: har yangi yig‘ishda debug imzo o‘zgarishi mumkin. Yangilashda xato chiqsa, eski ilovani avval o‘chiring.
Play Market uchun imzolangan AAB kerak — bu keyingi bosqich.
`capacitor.config.json` dagi `appId` ni o‘zingiznikiga almashtiring (birinchi yig‘ishdan oldin).
