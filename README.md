# Expressive Calculator — Android App & PWA (v1.2.0)

Material 3 Expressive calculator packaged as a **Capacitor 8 Android app** and an **offline-first PWA**.

## Highlights
- **Security & Validation:** XSS-safe history rendering (`textContent`) and strict `localStorage` validation.
- **Calculation Engine:** Context-aware percent (`50+10% = 55`), signed prefix args (`√−4` -> `Invalid root`, `sin−30 = −0.5`), 15-sig-fig trig rounding, and round-trippable scientific notation (`1.5×10^13`, copies as `1.5e13`).
- **Accessibility:** Zoomable viewport, `aria-label` on every control, focusable copyable display (`role="button"`), `role="dialog"` settings sheet, and `prefers-reduced-motion` support.
- **Native Android:** Hardware back button handling (`@capacitor/app`), native haptics (`@capacitor/haptics`), dynamic status bar colors (`@capacitor/status-bar`), and offline Google Sans Flex bundling (`scripts/fetch_fonts.py`).

## Build Debug & Signed Release APK/AAB on GitHub
1. Push all files (including `.github/workflows/build-apk.yml`) to your repository's `main` branch.
2. Every push automatically builds and uploads **ExpressiveCalc-Debug-APK**.
3. To also build a **Signed Release APK** and **Play Store AAB** (`ExpressiveCalc-Signed-Release`), generate an upload keystore and add these 4 secrets in **GitHub -> Settings -> Secrets and variables -> Actions**:
   - `ANDROID_KEYSTORE_BASE64` — Base64-encoded `.keystore` file (`base64 -w 0 release.keystore`)
   - `ANDROID_KEYSTORE_PASSWORD` — Keystore password
   - `ANDROID_KEY_ALIAS` — Key alias (e.g., `expressive-calc`)
   - `ANDROID_KEY_PASSWORD` — Key password
4. Push a commit or run **Actions -> Build Android APK & AAB -> Run workflow**, then download **ExpressiveCalc-Signed-Release** from Artifacts.

## Bundle Offline Fonts Locally (Optional)
```bash
python3 scripts/fetch_fonts.py
```
