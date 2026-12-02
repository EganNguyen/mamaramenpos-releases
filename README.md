# Mama Ramen POS — public APK downloads

Public download home for the **Mama Ramen Kitchen** Android app
(`com.mamaramen.kitchen`). Source code, backend and deployment docs live in the private
[`EganNguyen/mamaramenpos`](https://github.com/EganNguyen/mamaramenpos) repository.

## Latest

**[Mama Ramen Kitchen 1.2.1](https://github.com/EganNguyen/mamaramenpos-releases/releases/latest)** —
Android 7.0+, debug-signed, sideload only.

```bash
adb install -r mama-ramen-kitchen-1.2.1.apk
```

Or open the release page on the tablet and download the APK directly. Each release lists its
SHA-256, signing certificate and update caveats.

Why a separate repo: GitHub release assets inherit the visibility of their repository, so a
private repo means every download needs a GitHub login. This repo is public and contains
only published APKs — no source.
