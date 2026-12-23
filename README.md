# Jhoomzy — Android APK Builder (Capacitor + GitHub Actions)

Is package se GitHub Actions automatically aapka **Android APK (`app-debug.apk`)** build karega — bina PC ya Android Studio ke.

## APK Kaise Banayein (Steps)
1. Is ZIP (`jhoomzy-apk-builder.zip`) ko extract karke saari files (including `.github/workflows/build-apk.yml`, `package.json`, `capacitor.config.json`, aur `www/` folder) apne GitHub repository ke **root** mein upload karein.
2. Repo mein **Actions** tab par jaayein.
3. **Build Jhoomzy Android APK** workflow apne aap run hoga (ya manual run ke liye **Run workflow** dabayein).
4. 2–4 minute baad green checkmark aane par workflow par tap karein.
5. Niche **Artifacts** section mein **`jhoomzy-debug-apk`** download karein — uske andar `app-debug.apk` milega jise aap seedhe phone mein install kar sakte hain.
