# Installer source checks and Play redirects

Use this when a patched app says "Get this app on Google Play", redirects to the Play Store, or refuses to start unless it looks Play-installed. Prefer the local app-code fix first; install-time spoofing and attestation are separate problems with different limits.

## How apps detect the install source

- **Legacy API:** `PackageManager.getInstallerPackageName(packageName)` (deprecated in API 30).
- **Modern API (Android 11+):** `PackageManager.getInstallSourceInfo(packageName)` returns `InstallSourceInfo` with `getInstallingPackageName()`, `getInitiatingPackageName()`, `getOriginatingPackageName()`, `getPackageSource()`, `getInitiatingPackageSigningInfo()`, and `getUpdateOwnerPackageName()`.
- **Play Integrity / licensing:** a server verifies `appRecognitionVerdict`, `appLicensingVerdict` and `deviceRecognitionVerdict`. A re-signed or sideloaded build typically gets `UNRECOGNIZED_VERSION` / `UNLICENSED`.
- **Google Play automatic protection:** Play Console can inject an installer check into the app at runtime (works offline, periodically needs network). It may also add anti-tamper and device checks that are obfuscated and can crash or show the Play prompt (anti-tamper and device check are available only to select Play partners). The prompt can lead to a custom Play listing.

The check is not one manifest line. It is one or more API calls in code, plus optionally signature and server attestation. Deleting a single line is usually not enough.

## Methods, in order of preference

### 1. Local app-code patch (portable; preferred)

The universal patch **`Change installer source`** in the official Morphe patches bundle spoofs the results of:

- `Landroid/content/pm/PackageManager;->getInstallerPackageName(Ljava/lang/String;)Ljava/lang/String;`
- `Landroid/content/pm/InstallSourceInfo;->getInstallingPackageName()Ljava/lang/String;`
- `Landroid/content/pm/InstallSourceInfo;->getInitiatingPackageName()Ljava/lang/String;`
- `Landroid/content/pm/InstallSourceInfo;->getPackageSource()I`

It is `default = false` and has the option `packageInstallerName` (default `com.android.vending`; presets for Google Play, Samsung Galaxy Store, Amazon Appstore, Huawei AppGallery, Xiaomi GetApps). Apply it through Morphe Desktop CLI:

```bash
java -jar morphe-desktop-*-all.jar patch -p patches.mpp \
  -e "Change installer source" -OpackageInstallerName=com.android.vending \
  -o patched.apk app.apk
```

This changes the app's own view, not Android's recorded installer, and does not re-enable Play Store updates. It does not patch `getOriginatingPackageName()`, `getInitiatingPackageSigningInfo()`, `getUpdateOwnerPackageName()` or a server-side Play Integrity verdict. If the app still redirects, inspect those checks.

### 2. Install-time spoof in Morphe Manager (device installs)

Settings → Installation → **Install as Play Store** records `com.android.vending` as the installation source. It is offered for the system installer, root install and Shizuku. Use it only when something outside the app checks the stored source (for example Android Auto) and turn off Play updates for that app, because Play may otherwise overwrite the patched build with the original.

This does not change the app's internal code. An app that inspects `getInitiatingPackageSigningInfo()` or Play Integrity can still reject the build.

### 3. ADB installer attribution (testing only)

```bash
adb install -i com.android.vending patched.apk
# or, when the APK is already on the device:
adb shell pm install -i com.android.vending -r /data/local/tmp/patched.apk
```

This records Play as the installer for a one-off test. It is not practical for distributing a patched app: Android 14+ does not fully allow overriding the install source without system or root access, especially when the app checks both installer and originating package; some devices also reject unknown installer packages (Morphe's ADB install retries without `-i`). It also fails against checks that compare the initiating/originating package or signing certificate.

### 4. Root mount (personal use)

Morphe's root mount keeps the stock package, signature and data directory, so installer-source and signature checks see the original app. It requires the exact stock version and root; it is not a distribution method.

### 5. Stock Play install (last resort)

Installing the unmodified app from Play satisfies the check but defeats the patch. If the check is enforced by Play Integrity on the server, no client-side method reliably bypasses it.

## What the CLI actually supports

- Patch enable/disable/options: `-e`/`-d` and `-Okey=value`; this is how `Change installer source` is applied.
- `-i`/`--install` installs the patched APK over ADB; it is not a "Install as Play Store" switch. The current CLI source defaults ADB installs to spoofing a non-Play store (to block Play auto-updates), not `com.android.vending`.
- There is no documented CLI flag for the Manager's Play Store installer mode. Use the Manager GUI for that mode, or the local patch above.

## Verify during a spike

```bash
adb shell pm list packages -i | grep <package>
adb shell dumpsys package <package> | grep -i -E 'installer|installSource|packageSource'
adb logcat | grep -i -E 'installer|play integrity|attest'
```

Confirm the exact user-visible feature works, not only that the Play dialog disappeared. Record the package, version, installer value, patch applied and result.
