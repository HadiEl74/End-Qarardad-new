# Bazaar Commercial Release Security Plan

Baseline: app version 2.2.5 on main. This branch is for commercial-release work; do not overwrite the baseline APK or its source.

## Verified current state
- The current GitHub Actions workflow builds with `gradle assembleDebug`.
- The resulting APK certificate identifies itself as `CN=Android Debug, O=Android, C=US`.
- The Android project is currently packaged in the repository as `End File.zip`; the workflow extracts it before building.
- The current HTML app is copied into the Android assets by the workflow.
- No production signing configuration, Bazaar purchase verification, or license activation has yet been verified in the repository.

## Required release architecture
1. Free install from Cafe Bazaar; locked app until a verified one-time Bazaar purchase is confirmed.
2. Verify purchase tokens on a trusted backend using Bazaar's current official billing/verification requirements. Never trust a client-side "purchased" flag.
3. Issue a signed license after verification. The Android client must verify the license signature using an embedded public key; private signing keys remain server-side.
4. Enforce a maximum of two registered devices per purchaser using app-generated installation keys/Android Keystore, not IMEI or other restricted hardware identifiers.
5. Permit offline use after successful activation by validating the locally stored signed license. Define a safe renewal/recovery path for device replacement.
6. Keep contract records on the user's device. Do not upload contract contents for license checks.
7. Use a dedicated release keystore, store it only in protected GitHub Actions secrets or another secure signing environment, and never commit it.
8. Build a signed release APK/AAB, verify signing certificate consistency, package ID, version code, manifest permissions, target SDK, and install/update behavior.
9. Add integrity/tamper checks as defense-in-depth, not as a claim that APK copying can be made impossible.

## Release gates
- Obtain and validate official Bazaar developer/payment credentials and current SDK/API requirements.
- Confirm application package ID and Bazaar product/SKU.
- Implement backend purchase-token verification and device/license endpoints.
- Implement client billing flow, signature verification, lock screen, offline license cache, and device management.
- Test purchase success, cancellation, refund/revocation, no network, copied APK, modified APK, device limit, reinstall, backup/restore, and upgrade from prior versions.
- Do not publish until all gates pass.

## Secrets and account actions needed from publisher
- Bazaar developer account approval and app/product setup.
- Secure release keystore generation and off-repository backup; signing password must never be sent in chat.
- Backend hosting/domain and server-side secrets, configured privately.
- User-facing pricing and support/contact details.

## Important limitation
No system can guarantee that an APK file itself cannot be copied. The enforceable goal is that a copied or sideloaded build cannot unlock the paid features without a valid Bazaar purchase and a valid signed license.
