# Smart App Lock – Secure Privacy

An Android app that locks any app on your phone with a PIN or your fingerprint/face.

## Features
- 4 or 6 digit PIN (stored as a salted PBKDF2 hash in EncryptedSharedPreferences)
- Fingerprint / face unlock (Android BiometricPrompt)
- "Forgot PIN" recovery using a security question
- Auto-lock delay (Instant / 1m / 5m / 15m)
- Option to automatically lock newly installed apps
- App search and Locked/Unlocked filters

## How to build the APK
1. Push this whole folder to a GitHub repository (branch: `main`).
2. Open the **Actions** tab. The *Build APK* workflow runs automatically (about 3–5 minutes).
3. Get the APK from either place:
   - **Releases → Smart App Lock (latest build) → SmartAppLock.apk**
   - **Actions → the run → Artifacts → SmartAppLock-APK**
4. Install the APK on your phone (you will need to allow installs from unknown sources).

## Using the app
Open the app → create a PIN → on Home tap **Enable protection** → turn on *Smart App Lock* in Accessibility settings → go to the Apps tab and switch on the apps you want to lock.
