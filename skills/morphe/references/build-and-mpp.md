# `.mpp` bundles, toolchain, build, install, publish

Use this whenever the task involves producing, building, installing or publishing a patch bundle — or explaining what the build requires and why. Sources: `morphe-patches-gradle-plugin` (`PatchesPlugin.kt`, `BundleSigning.kt`), `morphe-patcher` (`PatchLoader`, `PatchBundleInfo`, `PatchBundleSignature`, `DexReadWrite`), `SatanMerde/Morphy-Patches-Creator` (`patch_writer.py`, `doctor.py`, `config.py`, `docs/GETTING_STARTED.md`, `docs/LIMITATIONS.md`), `morphe-manager/docs/patch-sources.md`, `morphe-patches-template`.

## 1. What a `.mpp` actually is

It is a **JAR/ZIP archive** (`archiveExtension.set("mpp")` on a Gradle `Jar` task) containing:

- compiled patch `.class` files (official plugin targets JVM 11; Manager refuses class files newer than Java 17 / class version 61);
- `implementation` dependencies bundled in, **excluding** `patcherProvided` (`app.morphe:morphe-patcher` and the smali fork) because the loader provides them at runtime;
- optional `.mpe` patch extensions;
- **`classes.dex`** produced by D8 (`setMode(RELEASE)`, `OutputMode.DexIndexed`, `setMinApiLevel(26)`) and merged into the archive;
- `META-INF/MANIFEST.MF`: `Name`, `Description`, `Version`, `Timestamp`, `Source`, `Author`, `Contact`, `Website`, `License`, `Patcher-Version`;
- optional Ed25519 signature stored as the **ZIP comment**: `MorpheSig1 <base64 public key> <base64 signature>` over the SHA-256 of the archive.

Typical size ~690 KB (compiled `classes.dex` plus patch classes).

**Rejection paths:** no loadable classes → no patches (this is the real "fake bundle" case); missing manifest → no metadata; `Patcher-Version` too old → Manager shows "Update Morphe"; class file version > 61 → explicit refusal; signature mismatch → `SecurityException`.

**CLI vs Manager:** Morphe Desktop CLI loads patches from `.class` entries directly
(`PatchLoader.Jar`), so a class-only bundle is usable from the CLI. Morphe Manager runs on
Android and needs `classes.dex`; without it `PatchLoader.Dex` finds no DEX and the source is
reported as crashed/empty. A bundle intended for Manager must include D8 output. Bundles
produced by `morphy-creator build` always carry the DEX.

## 2. Requirements (and why)

| Requirement | Why | Checked by |
|---|---|---|
| Python 3.10+ | runs `morphy-creator` itself | `pyproject.toml`, `doctor` |
| JDK 17+ on `PATH` | Kotlin/Gradle compile patch classes; Manager cannot load newer bytecode | `doctor` checks Java major ≥17 |
| Java 21+ runtime | Morphe Desktop CLI used to apply the built bundle | Morphe Desktop prerequisites; `java -jar morphe-desktop-*-all.jar -V` |
| Android SDK | D8 step needs `android.jar`, `platform-tools`, `platforms/android-XX` | `config.py: android_sdk_dir()` |
| Git | `git clone --depth 1` of `MorpheApp/morphe-patches-template` | `patch_writer.py` |
| GitHub token, classic scope `read:packages` | Required **only for the Gradle/template path**: plugin and patcher live in the `MorpheApp` GitHub Packages registry (401 anonymously); fine-grained tokens cannot read another org's packages. The manual fallback (§3b) needs no token. | `doctor` probes `maven.pkg.github.com/MorpheApp/registry/...` and `x-oauth-scopes` |
| Network (first build) | downloads Gradle distribution and plugin | `GETTING_STARTED.md` |
| Apktool / JADX | Not needed by the `morphy-creator` analysis pipeline: it parses DEX and the binary manifest directly. Required for the **manual inspection path** — `apktool d` gives decoded manifest/resources/smali, JADX gives Java-like source. Install them when the agent must read the app's literal code to write or review a patch. | `doctor` reports presence, but they are not a bundle-build requirement |

### Which tools actually read the APK

- `morphy-creator inspect` / `investigate` — built-in DEX and AXML parsers; **no Apktool or JADX needed**. This is the first choice for finding evidence and targets.
- `morphy-creator unpack` — needs **Apktool** (manifest, resources, smali); the Java-like decompilation view needs **JADX**.
- If `morphy-creator` is unavailable, Apktool becomes the primary way to decode the APK; `strings`/`unzip` alone are only a weak fallback, not a substitute for reading code.

So "optional" refers only to producing a bundle. For actually understanding the app's code, Apktool/JADX are the normal tools and should be used when the agent needs literal smali/Java source.

SDK discovery order: `ANDROID_HOME`, `ANDROID_SDK_ROOT`, `~/AppData/Local/Android/Sdk`, `~/Library/Android/sdk`, `~/Android/Sdk`, `C:\Android\Sdk`, `C:\Program Files\Android\Sdk`; requires both `platform-tools` and `platforms`. The writer writes `sdk.dir=<posix path>` into the template's `local.properties` and exports the variable to Gradle.

### Token setup

```bash
# Fastest with GitHub CLI
gh auth refresh -h github.com -s read:packages
gh auth token        # copy into gpr.key
```

`~/.gradle/gradle.properties` (Windows: `%USERPROFILE%\.gradle\gradle.properties`):

```properties
gpr.user=your-github-username
gpr.key=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Or environment variables (official template):

```bash
gh auth login --scopes read:packages
export GITHUB_ACTOR=your-github-username
export GITHUB_TOKEN=$(gh auth token)
```

`doctor` reports the exact missing scope/requirement; a 401 is usually a token problem, a 404 on the registry probe may mean the repo is accessible. Never put a token in a patch source or committed file.

## 3. Build path (real bundle)

Run environment check first, then generation and build:

```bash
morphy-creator doctor
morphy-creator create app.apk --for premium,screenshots -y -o ./morphy-output
morphy-creator verify ./morphy-output/src/app/morphe/patches/premium/UnlockPremiumPatch.kt
morphy-creator build ./morphy-output
# success → morphy-output/dist/patches-<version>.mpp
```

What `build` does internally:

1. clones `https://github.com/MorpheApp/morphe-patches-template.git` into `<output>/project` (skipped if `project/settings.gradle.kts` exists);
2. copies generated Kotlin from `<output>/src/<package>/...kt` to `patches/src/main/kotlin/<package>/...kt`;
3. writes `local.properties` with the located SDK;
4. runs `./gradlew :patches:buildAndroid --no-daemon --console=plain --stacktrace` (via `cmd /c gradlew.bat ...` on Windows), timeout 1800 s, up to 3 attempts with auto-repair of the 8 known imports;
5. copies the newest non-sources/javadoc `.mpp` from `patches/build/libs` into `<output>/dist/`.

From a plain template repo, the equivalent is `./gradlew buildAndroid` → `patches/build/libs/patches-*.mpp`.

### 3b. Manual fallback — real `.mpp` without token, Gradle, or `morphy-creator`

Verified working path when the registry returns 401, there is no JDK/Gradle on `PATH`,
or `morphy-creator` is not installed:

1. Get a JDK (a local tarball is fine when `sudo`/apt is unavailable):
   `https://api.adoptium.net/v3/binary/latest/21/ga/linux/x64/jdk/hotspot/normal/eclipse`.
2. Download Morphe Desktop (bundles the patcher API classes):
   `https://github.com/MorpheApp/morphe-desktop/releases/latest` → `morphe-desktop-*-all.jar`.
3. Write the patch in **Java** (Kotlin compiler is not required). The API is reachable as
   `app.morphe.patcher.patch.PatchKt.patch(...)`, `PatchFunctionsKt.mutableClassDefBy(...)`,
   `BytecodeUtilsKt.returnEarly(...)`, with `kotlin.jvm.functions.Function0/Function1` and
   `kotlin.Unit.INSTANCE` for the DSL lambdas.
4. Compile and package:
   ```bash
   javac --release 17 -cp morphe-desktop-*-all.jar -d classes src/.../*.java
   jar cfm bundle.mpp MANIFEST.MF -C classes .
   ```
   `--release 17` keeps class files at major version 61 (Manager ceiling).
   `MANIFEST.MF` must carry at least `Manifest-Version`, `Name`, `Description`, `Version`,
   `Patcher-Version`.
5. Discover and apply with the same jar:
   ```bash
   java -jar morphe-desktop-*-all.jar list-patches --patches bundle.mpp
   java -jar morphe-desktop-*-all.jar patch -p bundle.mpp -e "Patch name" -o patched.apk app.apk
   ```
6. If Manager installation is required, D8 the compiled classes and merge the result:
   `mkdir -p dex && d8 --release --min-api 26 --lib "$ANDROID_HOME/platforms/android-XX/android.jar" --output dex ... && jar uf bundle.mpp -C dex classes.dex`.
   D8 accepts an existing directory or a `.zip`/`.jar`/`.apk` as `--output`; it does **not** accept a
   non-existent `classes.dex` path. CLI use does not need this step.

**Universal patches:** `Compatibility(packageName)` with no `AppTarget(version = ...)`
makes the patch universal. With Morphe Patcher 2.0.0+ (`STRICT_UNIVERSAL_PATCH_DEFAULT`),
`PatchLoader.checkUniversalPatchDefaults` rejects a universal patch with `default = true`;
older bundles only warn and force `default = false`. Pin `AppTarget(version = "...")` or declare
the patch with `default = false` and enable it via `-e "Patch name"` / Manager Expert mode.

## 4. Dry / fallback path (honest reporting)

`kind = project` is returned when: no `.kt` files; clone failed (no Git/network); copy failed; Java/Git/wrapper/token/SDK missing; Gradle failed after 3 attempts; timeout; or no `.mpp` produced. Output is `dist/morphy-project.zip` containing only `patch-sources/...`.

**Say explicitly:** "No `.mpp` was produced; sources are in `morphy-project.zip`." Then relay the exact `message` and `next_steps` from `REPORT.txt`:

- SDK missing → install Android Studio/platforms, set `ANDROID_HOME`, re-run `morphy-creator build`.
- Auth missing → `gh auth refresh -h github.com -s read:packages`, set `gpr.user`/`gpr.key`, run `doctor`, then `build`.
- Java missing → install JDK 17+, verify `java -version`, re-run `build`.
- Other → "Gradle build did not finish; full log in REPORT.txt", run `doctor`, re-run `build`.

Never describe the zip as installable. Never hand the user a hand-crafted "mpp" without compiled classes. If the §3b fallback produced a bundle with compiled classes, report it as a real CLI-usable `.mpp`, state explicitly whether it contains `classes.dex`, and do **not** claim "no `.mpp` was produced".

## 5. Apply locally, install, verify, roll back

### Installed CLI contract

The jar on this machine is the contract. Before the first `morphe-desktop` command in a session:

```bash
java -jar morphe-desktop-*-all.jar -V
java -jar morphe-desktop-*-all.jar patch --help
```

If `-V` or `--help` disagrees with this file, follow the jar and say so. The flags below were checked against Morphe Desktop CLI help as documented around v1.17.0 (`Paresh-Maheshwari/morphe-ai` `.kiro/skills/cli-reference` and `plugins/morphe-patch-creator/references/upstream-baseline.md`, pinned 2026-09-29 to desktop `4eadc2d`). They are a checklist, not a reason to skip `--help`.

Prefer long options. Short options collide in older notes (`-f` is `--force` in that v1.17.0 table, and some notes also used `-f` as if it were a file). Read the installed help before using a short option.

- Commands include `patch`, `list-patches`, `list-versions`, `options-create`, and `utility`.
- `patch -p` / `--patches` is required and repeatable. Name and option selectors apply to the bundle they follow.
- `--exclusive` disables every patch you did not name with `-e`/`--ei`.
- `-e` / `-d` enable or disable by name. `-Okey=value` and `--options-file` set options. `-e` alone does not set `packageInstallerName` or any other option.
- Patching signs by default. `--unsigned` opts out. `--keystore` selects a BKS, PKCS12, or JKS file (the CLI byte-detects it and does not modify the source). The default key is `morphe.keystore` in the data root: writable `MORPHE_DATA_DIR`, otherwise `morphe-data/` beside the real jar, otherwise the documented home/XDG fallback. That desktop key is not automatically the Manager key on the phone; pass `--keystore` when they must match.
- `patch -i` / `--install` and `utility install` / `utility uninstall` change a device. They are step 7b in `SKILL.md`, not part of producing `patched.apk`. There is no CLI flag for Manager's **Install as Play Store**; see `references/install-source-and-play-checks.md`.
- `utility clear-cache` has no required arguments and deletes downloaded bundles, logs and temp files immediately. Never run it to discover it. `utility clear-cache --info` shows usage without deleting anything.
- The runtime is JRE 21+. A missing jar or an older Java is a stop, not a guessed command line.

### Local apply

Apply the bundle on this machine. Do not pass `-i`. Pass the original container, not an extracted base:

```bash
java -jar morphe-desktop-*-all.jar patch -p bundle.mpp -e "Patch name" -o patched.apk original.apks
```

The CLI accepts `.apk/.apkm/.xapk/.apks` and merges split bundles internally; `-p` is repeatable, `-e`/`-d` enable/disable by name, and `--force` skips the version check. `morphy-creator merge` and an unzipped `base.apk` are for reading only. If those paths differ from the `patch` input, name both in `REPORT.txt`. Patching the base alone drops ABI libraries, density resources and languages.

Stop at `patched.apk`. Device install is a new confirmation: serial from `adb devices -l`, the exact commands, and the effect (stock app removed or not, data lost or not, certificate changed). An earlier choice of in-place, clone, or root mount is not that yes. If install fails, do not `adb uninstall` or clear data to recover. Uninstall the stock app only when in-place mode was confirmed again immediately before that command. If no device is available or the user declined, leave install and verification to them. Have the user confirm the exact feature, not just the UI.

Morphe Manager on device is the alternative when the user wants to do it themselves. `adb push` is a device write: include it in the same confirmation as an install.

1. Copy `.mpp` to device: `adb push patches.mpp /sdcard/Download/latest.mpp`.
2. Morphe Manager → **Sources** → `+` → **Local** → select the `.mpp` (multiple files can be added at once). Local sources do **not** auto-update: choose **Update** on the source card and pick the new file.
3. Pick the app → apply patches → install; grant unknown-source permission when prompted. A different package name (e.g. `app.morphe.android.youtube`) installs side by side; keeping the original package name requires uninstalling the original (data loss) — Manager reports "Uninstall required".
4. Rollback: reinstall the original APK, or install a previously exported patched APK from Manager → Storage management → Patched APKs.
5. Updates: Manager signs builds with its own keystore; changing/losing that keystore forces uninstall with data loss. Export it from `Settings → Signing key`.

Remote sources accept a GitHub/GitLab repo URL or a metadata JSON URL; deep links: `https://morphe.software/add-source?github=owner/repo` (or `gitlab=`), optional `&name=`, `&app=<package>`. Source badges: Crashed, Metadata N/A, Update Morphe, Blocked. Only add sources you trust.

Version rules: patches are version-specific; Manager verifies package/version/signing certificate and warns "Unsupported Version" / "Unverified APK". Experimental versions need "Experimental app versions" enabled. Pass the original split container (`.apkm`/`.apks`/`.xapk`) to Desktop or Manager; both merge before patching. A full single APK is simpler when that is the artifact you actually have, but do not manufacture one by extracting `base.apk` and patching only that. `morphy-creator merge bundle.apkm` extracts the base for analysis only. Do not use `bundletool` on Play-style `.apks` archives: they lack `toc.pb` and `get-size`/`install-apks` throw a `NullPointerException`. Keep the original package name means uninstalling the stock app first (different certificate), and only after a fresh confirmation of that uninstall; a changed package name installs **side by side**, but only when a package-name-change patch was actually applied — verify the output manifest rather than assuming the rename happened. Root-mount mode keeps the original installed but requires an exact version match.

## 6. Publishing (only on request)

1. Create a repo from `MorpheApp/morphe-patches-template` with "Include all branches", allow Actions to create/approve PRs.
2. Update `patches/build.gradle.kts`: `group = "app.template"` → your group, and the `patches.about` block (name, description, source, author, contact, website, license). Update README/issue templates. Do not imply official Morphe endorsement (see template `NOTICE`).
3. Generate signing: `./gradlew generateSigningKey`. Commit only `morphe-signing.pub`; keep `morphe-signing.key` secret as `MORPHE_SIGNING_KEY`. `buildAndroid` signs the bundle; users must confirm a key change.
4. Work on `dev`; `feat:`/`fix:` produce pre-releases (need "Pre-release patches" enabled in Manager), `chore:` does not. Merge `dev` → `main` (merge, not squash). Always use `release.yml`; never edit generated `patches-list.json`, `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md` by hand.
5. Community index: submit the public repository URL at `morphe-patches.software` → "Submit a bundle" (GitHub/GitLab/Codeberg). Or users add the repo as a remote patch source. Morphe does not review third-party patches.

## 7. Build troubleshooting quick table

| Symptom | First action |
|---|---|
| `401/403` from registry, Gradle 404 on plugin | token scope: `gh auth refresh -h github.com -s read:packages`; check `gpr.*` |
| "newer Java version than Java 17" | compile with JDK ≤17 (plugin targets JVM 11) |
| SDK/D8 failure | `doctor`, set `ANDROID_HOME`, ensure `platforms` + `platform-tools` |
| `unresolved reference` on a known symbol | let writer retry (max 3); fix import from `references/patch-api.md` |
| no patch matches / `PatchException` | fingerprint invalid for this APK version → re-run `inspect`, add filters or pin version |
| Manager "Crashed" source | bundle upgrade/re-add; check `Patcher-Version`; if it was built manually with `.class` only, D8 classes and merge `classes.dex` |
| `401/403` and no token available | use §3b manual fallback against `morphe-desktop-*-all.jar`; do not report "no `.mpp`" if compiled classes exist |
| "Universal patches must be declared with default false" | pin `AppTarget(version = "...")` or set `default = false` and enable with `-e` / Expert mode |
| `bundletool` NPE on a `.apks` | Play-style archive has no `toc.pb`; pass the container to Morphe Desktop. Unzip only to read, never as the `patch` input |
| No `javac`/`gradle` and no sudo | download a local JDK tarball (Adoptium) and use §3b |
| app crashes after patching | revert with original APK; narrow to one patch; check for instruction index/register errors |
