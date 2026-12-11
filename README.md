# Neon Dodge 3D — Android (APK), iOS (IPA) va Windows (EXE)

Ushbu repozitoriy **Neon Dodge 3D** o‘yinining tayyor ko‘p platformali loyihasi bo‘lib, bitta `www/index.html` kodidan **Android APK**, **iOS IPA** va **Windows EXE** fayllarini **100% bir xil** qilib GitHub Actions orqali avtomatik yig‘adi.

## Qanday ishga tushiriladi?
1. GitHub'da yangi repozitoriy yarating va ushbu ZIP ichidagi barcha fayllarni (`.github` papkasi bilan birga) yuklang.
2. Hech qanday maxfiy kalit (`Secrets`) yoki Unity litsenziyasi shart emas!
3. GitHub repozitoriyingizda **Actions** bo‘limiga kiring -> **Build Neon Dodge 3D (APK, iOS, EXE)** ni tanlang -> **Run workflow** tugmasini bosing.
4. Jarayon tugagach, **Artifacts** bo‘limidan uchala faylni yuklab oling:
   - `NeonDodge3D-Android-APK` (`.apk`)
   - `NeonDodge3D-iOS-IPA` (`NeonDodge3D-unsigned.ipa`)
   - `NeonDodge3D-Windows-EXE` (`.exe`)
