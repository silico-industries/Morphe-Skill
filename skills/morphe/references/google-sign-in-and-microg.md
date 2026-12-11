# MicroG-RE and "Sign in with Google" after patching

Use this when the target app has a Google sign-in button, when the user asks whether login will still work after patching, or when deciding between Morphe's GmsCore fork, upstream microG, and root mount. Sources: `MorpheApp/MicroG-RE` (README, releases, issues, PRs), `morphe.software/faq` and `/microg`, `MorpheApp/morphe-documentation`, `MorpheApp/morphe-patches`, `microg/GmsCore` wiki/issues, Google OAuth and Play Integrity docs. Research date: 2026-12-07.

## 1. There really is a Morphe fork — and it is not upstream microG

**MicroG RE (GmsCore Redesign)** is a genuine **code fork of `microG/GmsCore`** maintained by the Morphe team (created as WSTxda/MicroG-RE in 2023, now under `MorpheApp/MicroG-RE`), Apache-2.0, retaining microG's copyright. "RE" = Redesign. At skill creation the observed stable was **7.4.0** (2026-11-25); the releases page showed **7.5.0** published on 2026-12-06 at review time, plus dev builds. Versions change: confirm the current one at https://github.com/MorpheApp/MicroG-RE/releases or https://morphe.software/microg.

| | upstream microG | **MicroG RE** | ReVanced GmsCore |
|---|---|---|---|
| Package | `com.google.android.gms` | **`app.revanced.android.gms`** | `app.revanced.android.gms` (same — uninstall one before the other) |
| Signing certificate | microG keys | SHA-256 `0B:6C:95:15:AF:B1:95:FA:C5:96:01:69:6B:A0:A7:90:7A:0B:21:7C:CF:72:0B:43:14:84:27:CC:F6:43:43:E7` | different key (changed in RE 6.0) |
| Purpose | general GMS replacement on de-Googled devices | **patched apps only**; bridges the renamed package / re-signed APK to Google's auth | patched ReVanced apps |
| Drop-in for unpatched apps | yes, with signature spoofing | **no** — developer: "It cannot work as drop in replacement for ungoogled devices" (issue #259) | no |

Concrete RE-specific changes: Material 3 UI and redesigned Self-Check, hidden-icon and ABI-specific variants, in-app updates, account export/import, built-in "Huawei login" button, dynamic package aliasing + MCS push routing for modded Google apps (7.3.3), PoToken fix (7.4.0), `client_sig`/`callerSig` sent as SHA-1 instead of DER hex (PR #262, fixes `UNREGISTERED_ON_API_CONSOLE` in Google Drive sign-in), silent sign-in resolved against the installed package while keeping the alias in Google requests (PR #290, fixes `SIGN_IN_REQUIRED`), DroidGuard VM APK made read-only before loading to avoid `SecurityException: Writable dex file ... is not allowed`, with capability lookup, TLS 1.2 default and Dynamite resources restored (PR #289, 7.2.1), GoogleIdService/Credential Manager support (PR #235). RE is more than a distro/settings preset, but since 7.0 it is rebased on upstream and Morphe is trying to modularise its changes.

Morphe officially supports YouTube, YT Music and Reddit only; `morphe.software/microg` says MicroG is required for YouTube Morphe / YT Music Morphe. Reddit offers "Continue with Google", but Morphe has no Reddit GmsCore bridge; patched Reddit shows an email/password popup instead (morphe-patches #1369, v1.40.0). Other apps come from community bundles and are third-party maintained. The upstream-style patch named **GmsCore support** is what makes patched Google apps use a GmsCore package instead of real Play Services. A universal `Spoof signature` patch was implemented (PR #3330, v1.45.0; request #376 closed with "Was implemented by Hoodles"), but there is still no app-agnostic GmsCore **sign-in bridge** for arbitrary apps.

## 2. Does patching break "Sign in with Google"? — It depends

| Situation | Expected result |
|---|---|
| Non-root patch that renames the package (e.g. `app.morphe.android.youtube`) + re-signs with Morphe keystore, **without** GmsCore | Login usually **fails** in GMS-dependent apps |
| Same, but **MicroG RE installed**, recommended app version + recent patches | Login **usually works** for YouTube/YT Music via microG's own sign-in screen |
| **Root mount mode** (patched APK mounted over stock) | Least impact — original package, signature and data stay; no GmsCore needed |
| **Workspace / Family Link / supervised / managed accounts**, 2FA device confirmation, new device | Much higher failure rate even with healthy microG |
| Ordinary third-party app with only a community patch | **Not guaranteed**; no general promise. If it uses Google Sign-In/Credential Manager, expect the same identity and system-provider issues |

Why: OAuth Android clients are registered with **package name + SHA-1 certificate fingerprint** (Google OAuth client docs). Patching changes both, so the app no longer matches the registered client unless the GmsCore bridge translates it. Play Integrity adds three more checks: `appRecognitionVerdict = UNRECOGNIZED_VERSION`, `appLicensingVerdict = UNLICENSED` for sideloads, and possibly an empty `deviceRecognitionVerdict`; on Android 13+ BASIC/STRONG labels are not returned at all for unlicensed apps. A Morphe patch can change local branches but **cannot** mint a Google-signed ID token, register a new OAuth client, or make Google consider a device certified.

## 3. Documented failures (tell the user these are known, not invented)

| Issue | Symptom | Status / remedy |
|---|---|---|
| [MicroG-RE #127](https://github.com/MorpheApp/MicroG-RE/issues/127) | `Status[code=10, message="package name mismatch"]`, `UNREGISTERED_ON_API_CONSOLE` after migrating from ReVanced GmsCore | closed; rebase onto upstream |
| [#129](https://github.com/MorpheApp/MicroG-RE/issues/129) | stuck at "Just a sec…"; 2FA confirmation fails | closed as duplicate; clearing microG data, accepting the sign-in terms prompt, using "Another method" for the 2FA code, rebooting, or 6.1.1 helped some; managed accounts may never work |
| [#225](https://github.com/MorpheApp/MicroG-RE/issues/225) | HyperOS/Android 14: `failed to contact Google's servers` after 2FA | **open**; Huawei button, temporary 2FA off, VPN, battery whitelist, older builds tried with mixed success |
| [#341](https://github.com/MorpheApp/MicroG-RE/issues/341) | Workspace account: "Please check your network connection"; personal `@gmail.com` works | **open**; developer suggests reinstall microG; corporate accounts may not work |
| [#342](https://github.com/MorpheApp/MicroG-RE/issues/342) | Family Link: instant crash, `ThirdPartyDeviceManagementRequired` / `SupervisionDM` | **open**; removing the supervised account restores function |
| [#346](https://github.com/MorpheApp/MicroG-RE/issues/346) | Android 14+ Credential Manager: `GetCredentialUnknownException("No provider data returned")`; `TYPE_GOOGLE_ID_TOKEN_CREDENTIAL` renamed to `${BASE_PACKAGE_NAME}…` | **open**; temporary fix: force legacy `BeginSignIn` path |
| upstream [GmsCore #3694](https://github.com/microg/GmsCore/issues/3694) | `isSystemProviderRequired=true` in `GetGoogleIdOption` excludes a user-installed GmsCore → login fails in ordinary apps (Claude, ChatGPT, etc.) | structural limitation of Credential Manager |
| upstream [#3195](https://github.com/microg/GmsCore/issues/3195) | login completes, then `403`, `MissingDroidguard` when adding the account | server-side device checks |

## 4. Official workarounds

From `morphe.software/faq` (#22) and Morphe documentation:

1. `MicroG > Privacy > Authenticate with device registration` → **Off**. This *weakens* device-bound authentication (issue #93); it is a trade-off, not a free fix, and does not guarantee success.
2. Use **username/password** instead of device confirmation; some devices need 2FA temporarily off, then re-enable it. Choosing "Another method" and typing the 2FA code worked in #129.
3. Grant microG **"Appear on top"** temporarily.
4. Use the **"Huawei login"** button even on non-Huawei devices (documented in FAQ, issues #122/#129/#151).
5. Reinstall microG and/or clear the patched app's data; whitelist microG from battery optimisation; check Self-Check.
6. Try a different network/VPN and a different device profile in microG (Moto G / emulator helped some reporters in #65/#122).
7. Keep microG **updated** (old versions are a common cause; Morphe prompts to update outdated microG).
8. For managed accounts, loosening a Workspace screen-lock policy was described as a *diagnostic trade-off*, not a general recommendation (#318).
9. Root mount avoids the whole identity problem. **Do not install a pre-patched APK from a third party you have not verified.** Prefer patching the original APK yourself from a patch source you have actually reviewed (`references/auditing-patch-sources.md`). A patch is not an app — it is a set of instructions; the real question is **what those instructions inject into the app**. Open-source code is a chance to audit, not proof of safety.

## 5. What the agent must say

**Before patching an app with Google sign-in:**

> "The patched build will be re-signed and may get a different package name, so 'Sign in with Google' can stop working unless the app has GmsCore/MicroG-RE support. For YouTube/YT Music, install the current Morphe MicroG RE from morphe.software/microg (7.5.0 was current on 2026-12-06; check the official page), use the recommended app version and current patches. Managed Workspace/Family Link accounts and rooted devices have a much higher failure rate. Root mount mode preserves the original app identity. Prefer patching the original APK yourself from an open-source patch source you have actually reviewed — open source is a chance to audit, not proof of safety; check what the patch injects, whether the repo is a mirror, and any compiled `.mpe` or unrelated network endpoints. Do not install a pre-patched APK from an unverified third party."

**After patching, if login fails:** relay the official workarounds in section 4, label them as temporary/security-reducing, and never claim a patch can restore an OAuth token or Play Integrity verdict. Do not generalise YouTube's success to other apps: ask whether the app uses Google sign-in, whether its patches include a GmsCore bridge, and what account/device it uses.

## 6. Detection in the APK

Look for `com/google/android/gms/auth/api/signin/`, `GetGoogleIdOption`/Credential Manager classes, `com/google/android/play/core/integrity/`, `com/android/billingclient/`, and `<meta-data android:name="com.google.android.gms.version" ...>` via `jadx`, `apktool`, or `morphy-creator inspect`. Presence means the app *can* use GMS; confirm actual use by trying sign-in. For a patch, also check the bundle's patch list for a GmsCore-support patch before promising login will work.

## 7. Patch-source trust

Google login is only one part of the trust chain. **Before recommending or installing any patch source or pre-built `.mpp`, load `references/auditing-patch-sources.md`** — it covers provenance/mirrors, literal code review, compiled `.mpe` blobs, unrelated network endpoints, star counts and rebuilding from source. Open source is a chance to audit, not proof of safety.
