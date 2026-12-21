# Version 2.2.5 source audit — corrected findings

The user supplied the repository's `End File.zip` from the link in the repository. This archive is the Android wrapper/project input used by the existing GitHub Actions workflow. It is not, by itself, the complete 2.2.5 app source.

The actual 2.2.5 build is assembled by combining:
- `End File.zip` (Android Gradle/WebView wrapper and Android resources), and
- `Daftar-Gharardad-Financial-Fixed.html` from the repository root (the current 2.2.5 app interface), copied by `.github/workflows/build.yml` into `app/src/main/assets/index.html`.

The existing workflow explicitly sets `versionName '2.2.5'`, builds `assembleDebug`, and uploads `app-debug.apk`. Therefore the 2.2.5 baseline is reproducible from these two repository inputs. Do not describe the user's ZIP as an incorrect download; the link and download were correct for the Android wrapper component.

## Confirmed security/release gaps
- Existing workflow produces a DEBUG APK, not a commercial release-signed APK.
- Android manifest allows cleartext traffic (`usesCleartextTraffic=true`).
- Current WebView wrapper enables JavaScript, DOM storage, database, file access and content access; it has no hardened navigation/origin policy.
- No Bazaar billing integration or purchase/license entitlement code was found in the Android wrapper.
- No server-side purchase verification or two-device license service exists in the supplied source.
- The archive's own README is an older project note; the root HTML is the current UI source used by the workflow.

## Correct next implementation sequence
1. Preserve the exact 2.2.5 baseline inputs and their hashes.
2. Create hardened Android wrapper changes on this branch; do not change main or the approved 2.2.5 artifact.
3. Confirm Bazaar's current official billing integration and obtain the app-specific product ID and public billing key from the developer portal before coding a live SKU.
4. Build a backend for purchase-token verification and signed license issuance; keep server private keys out of GitHub source and APK.
5. Add a permanent one-time non-consumable product, signed local license, max-two-device registration, and offline validation.
6. Add release signing via protected repository secrets, with keystore generated and retained by the publisher. Never ask the user to paste passwords/private keys in chat.
7. Test real Bazaar sandbox/test purchase and install/update behavior before release.

No placeholder SKU, fake purchase response, hard-coded license, or debug key may be treated as a production solution.
