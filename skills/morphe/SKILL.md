---
name: morphe
description: Create, inspect, verify, build, install and optionally publish Morphe patches for Android apps (.mpp bundles, app.morphe.patcher API, APK analysis, Fingerprint targets, version pinning, build toolchain requirements). Use whenever the user mentions Morphe/Morphy, .mpp, patch bundles, patching or modifying an APK, removing ads, unlocking local premium features, allowing screenshots, bypassing local root/emulator checks, MicroG RE / microG for patched apps, whether Google sign-in still works after patching, a patched app sending the user to the Play Store (installer-source checks), or auditing a patch source before installing it.
---

# Morphe patch engineering

Turn a plain-language goal into a real, installable Morphe patch — or an honest, ready-to-build source project when the toolchain is incomplete. This skill is for the coding agent itself: it defines what to inspect, what to write, what to build, and what to say.

**Two non-negotiable rules:**
1. **No evidence, no target.** Never invent a class/method to patch. The target must come from reading the APK (or from the user pointing at a specific method with evidence).
2. **No fake `.mpp`.** A bundle must contain compiled patch classes. Morphe Desktop CLI can load a class-only bundle, but Morphe Manager requires `classes.dex` (D8, min API 26) merged into the archive. Never present a ZIP of sources as an installable bundle; if no classes were compiled, say plainly that no `.mpp` was produced.

**Decision authority for unlocks:** decide *who has the final say*. If the app itself
decides locally (`if (isPremium) showFeature()`), a patch can win. If the backend decides — a
purchase token validated server-side, an entitlement fetched from the app's API, or a
subscription confirmed through the app's **website/web account** — no APK patch changes that
verdict. Hybrids are common: a local flag unlocks the UI while the server still refuses the real
data or feature. A backend call alone does not settle the question: some backends only store or echo
client-supplied state. When static analysis cannot settle the distinction, use runtime evidence
that separates those cases—for example, observe the server-dependent operation and, when
client-supplied entitlement state is suspected, compare the relevant request and response. A
Premium badge alone is not enough. Do this only as part of an authorized device test. If runtime
evidence is unavailable, not authorized, or inconclusive, report the authority as unconfirmed;
do not assume the server owns the verdict. Never present a UI-only change as a working
subscription.

## Decision flow (follow in order)

### 1. Intake — ask only what matters

Two hard gates:

- **No goal → stop.** Without a plain-language goal ("remove ads", "unlock local premium",
  "allow screenshots"), do nothing: no APK inspection, no generated files, no questions about
  names or versions. Ask once for the goal.
- **No APK path → ask / obtain it.** Once a goal exists, settle the deliverable, then ask for the APK or `.apkm`/`.xapk`/`.apks` path. For a real deliverable, try to fetch the matching original with `apkeep` or extract the installed app from a connected device; if tools, credentials, or a device are missing, ask the user. For analysis-only, stop at advice/analysis. Sourcing rules: `references/apk-sourcing.md`.

Then collect or derive the rest. The user may skip any optional item; choose the safe default
below and use it. When producing a deliverable (not analysis-only), record the decision in
`REPORT.txt`. Do not re-ask for data that can be read from the APK.

| Item | Required | How to obtain / default |
|------|----------|-------------------------|
| Goal id | yes | Map the plain goal to `ads`, `premium`, `screenshots`, `root`, `emulator`, `tracking`, `updates`, `screenshot_watermark`, `custom` (`morphy-creator recipes`). |
| APK path | yes | Obtain if missing (`apkeep` or device extraction; see `references/apk-sourcing.md`). Keep the original container (a full `.apk`, or `.apkm`/`.xapk`/`.apks`). Analysis may read the base member; the `patch` command must receive the original container, never an extracted base substituted for it. Do not use `bundletool` on Play-style `.apks` (no `toc.pb` → `NullPointerException`). |
| Package + version | yes, derived | Read from the manifest (`aapt dump badging` / decoded manifest). Never guess; ask only if the APK is ambiguous. |
| Deliverable | yes | Ask: analysis only / sources / real `.mpp` / publish later. "Analysis only" → write nothing. |
| Patch name | no | Default: short name derived from the goal ("Unlock premium", "Allow screenshots"). Must be unique inside the bundle; must not imply Morphe authorship. The exact name is what `-e "Patch name"` / Manager toggles use, so report it. |
| Patch description | no | Default: one sentence saying what changes and that it does **not** grant server-side entitlements. |
| Final package / clone mode | **yes** (ask; may be skipped) | Ask explicitly, offering context-derived options: **(A)** keep the original package name — in-place replacement, stock app must be uninstalled (data loss); **(B)** clone with a different package name — installs **side by side** with the original. Suggest 2–3 concrete names derived from the app/goal, e.g. `app.local.<short-app-name>`, `<original>.clone`, `<original>.patched`; do not imply official Morphe authorship. Never invent a package silently. If the user skips, choose **(B)** clone with the first suggested name because it avoids data loss, and record that choice in `REPORT.txt`. |
| Version pin | no | Default: pin the APK's exact version via `AppTarget(version = "...")` when names are obfuscated; otherwise declare `default = false` for a universal patch. |
| Output directory | no | `./morphy-output`. |
| Author / signing / remote source | no | Only for publishing (step 8). If the standard Gradle path is actually needed, ask the user for a GitHub PAT first; use the §3b fallback only if they decline or cannot provide it. |

**Asking rule:** turn open questions into a short multiple-choice proposal built from the
context (app name, goal, package). Example: "Install mode — A) replace original (must
uninstall, data lost), B) side-by-side clone named `app.local.foo` or `com.example.foo.clone`?"
The user may answer "auto"; then apply the default above and state it in the report.

**Clone-mode consequence:** choosing (B) requires actually changing the package identity —
enable Morphe's package-name-change patch or add a manifest patch — not just renaming the
output file. Apps that validate their own package name, certificate or deep links may behave
differently as a clone. Choosing (A) keeps identity but requires uninstalling the stock app
first because the signing certificate changes.

**Google sign-in consequence:** if the app offers "Sign in with Google", re-signing and any
package rename can break it (OAuth clients are bound to package name + SHA-1; Play Integrity
also checks the app identity/licensing). Ask about it at intake, load
`references/google-sign-in-and-microg.md`, and state the consequence before patching. Login
will not necessarily keep working for an arbitrary app; see `references/google-sign-in-and-microg.md`.
Separately — before recommending **any** patch source or prebuilt bundle — load
`references/auditing-patch-sources.md`: open source ≠ safe; a patch is instructions, not an
app; audit what it injects, provenance/mirror, compiled blobs and network calls, and prefer
rebuilding from reviewed source. Star count is only a weak signal.

If the user asks "can this app be patched / what would it change?" → **analysis only**, write nothing.

### 2. Check the environment

```bash
morphy-creator doctor
```

For the standard Gradle path to a Manager-ready `.mpp`: Python 3.10+, JDK 17+ on `PATH`, Android SDK (D8 step; `ANDROID_HOME` or Android Studio default), Git, and a GitHub token with **`read:packages`** (classic token or `gh auth refresh -h github.com -s read:packages`). JDK 17+ is the build requirement; if the workflow will apply the result with Morphe Desktop CLI, that runtime requires Java 21+. A JDK 21 installation can cover both. Apktool/JADX are **not needed by `morphy-creator`'s built-in DEX/manifest analysis**, but they are required for manual smali/Java inspection (`morphy-creator unpack` uses Apktool; JADX gives Java-like source) — see `references/build-and-mpp.md` §2. Network is needed on first build (Gradle + plugin).

**Missing requirement — ask to install it for the current task first.** Name the exact missing
item and give the install/provision step (e.g. `pip install -e .`, JDK 17+, Android SDK +
`ANDROID_HOME`, `gh auth refresh -h github.com -s read:packages` and `gpr.user`/`gpr.key`), then
wait for the user to provide it or to choose to proceed without it. Only then switch to a
fallback, and state precisely what that fallback can and cannot deliver:
- No `read:packages` token: §3b of `references/build-and-mpp.md` compiles against the classes in `morphe-desktop-*-all.jar` and yields a CLI-usable `.mpp` without Gradle/GitHub Packages; add D8 before calling it Manager-ready.
- No JDK 17+ / Android SDK: the D8 step for Manager cannot run; say so rather than implying a Manager bundle was produced. If applying with Morphe Desktop CLI is part of the task, also require Java 21+ for that runtime; a JDK 17+ can still build the bundle without satisfying that CLI requirement.
- No `morphy-creator`: ask the user before switching to **Apktool** for decoded manifest/resources/smali (JADX for Java-like source, `strings`/`unzip` only as a weak fallback) and the manual build path. If they agree, never claim `doctor` ran or that the standard pipeline was used; report exactly what the fallback established and produced.

Do not silently swap the deliverable: report the gap and what was actually produced.

### 3. Analyse before generating — always

```bash
morphy-creator inspect app.apk --details
morphy-creator investigate app.apk --goal "unlock premium" --details --json
```

If `morphy-creator` is unavailable, gather the same evidence manually: `apktool d -f app.apk -o apk_out` for the manifest/resources/smali, then search with JADX (or `rg` on smali) for the primary signals in `references/objectives-and-analysis.md`, and apply the fingerprint quality gate from that file before choosing a target.

**Framework and protection check — before hunting.** Identify where the decision lives. Witnesses are files and call sites inside the package, not the app's brand name. Record them in `REPORT.txt` when a deliverable is in progress. If `apkid` is already installed, record its compiler/obfuscator/packer lines and do not over-read them; if it is absent, continue and do not install it for this check.

| Witness in the package | Likely case | What to do |
|---|---|---|
| `libflutter.so` and `libapp.so` | Flutter AOT (Dart, not Dalvik) | A DEX patch usually cannot change that logic. Continue only when the requested change is an ordinary Java/Kotlin call you can cite, and say the limit. |
| `assets/index.android.bundle` (React Native bundle; Hermes bytecode when `libhermes.so` is present) | React Native | Logic may live in JS/Hermes. Continue only for a native bridge you can cite. |
| `DexClassLoader` / `InMemoryDexClassLoader` loading code that is not in this package | Dynamic DEX | You are looking at the loader, not the program that runs. Say so; do not fingerprint the stub. |
| Packer: APKiD packer hit, or known libraries such as `libjiagu.so`, `libDexHelper.so`, `libsecexe.so`, or an encrypted stub DEX | Packed/encrypted | Report the blocker. Do not invent a target inside the stub. |

A witness is a limit, not an automatic stop, when part of the requested change is still ordinary Dalvik code. If the decision exists only in Dart AOT, JS/Hermes, a DEX that is not in the file, or a packed stub, stop and name the witness. Detail: `references/objectives-and-analysis.md`.

**The user's requested change defines the target.** The agent does not reassign the goal or discard a method because of its category when that category is exactly what the user asked to change.

Read the evidence for each matched method. Accept a target only when the APK supports it with a **primary signal** (method-name token, SDK call, distinctive literal/string, or entitlement preference key). Category-based rules only order the methods inside the goal the user selected. For decision goals (`ads`, `premium`, `root`, `emulator`, `updates`, `screenshot_watermark`), methods inside a bundled SDK are excluded; constructors and display-only helpers (`…Hint`, `…Banner`, `…Placeholder`, `…Widget`, `…View`, `get…Label`) receive **score deductions** because their return value does not represent the decision state. Those methods are valid targets when the user asked for UI work or a `custom` change. Discard generic names (`isAdded` is not `isAd`) and `weak`/`none` evidence. If nothing qualifies, say "SDK found, no hook" / "no evidence, no patch" and stop. Decision rules: `references/objectives-and-analysis.md`.

**Smali gate — required before any patch source is written.** JADX output and `morphy-creator investigate` explain behaviour; they do not authorize a fingerprint or an instruction index. Before step 4, cite smali from `apktool d` or baksmali: the file path, the method signature, the instruction index, and the exact instruction line. A spike that already decoded the APK with apktool is that witness — do not decode a second time just to satisfy the gate. Analysis-only stops in this step and writes nothing. If no smali line can be shown, do not write a patch.

### 3b. Exploratory direct modification (spike) — prove it before codifying

Skip this section when the deliverable is analysis only.

For any change whose effect is not obvious from static analysis, make and verify the edit on the real APK first. Ask the user (do not choose for them):

- **Install mode:** (A) in-place — uninstall the stock app, data loss; (B) clone with a different package name — original and data stay; (C) root mount if the device is rooted and the version matches exactly. Reuse the intake package/clone answer if the user already gave one; if they decline to choose now, stop after producing the modified APK.
- **Device:** do not assume a phone is available. Decoding, editing, rebuilding, aligning and signing stay on this machine either way.

Flow on this machine: back up the APK → `apktool d -f app.apk -o work` → confirm the target from evidence → edit smali (or DEX/bytecode when finer control is needed; dexlib2/baksmali are examples, direct editing with basic tools also works; for clone mode rename the package before rebuilding) → `apktool b` → `zipalign` → `apksigner` → stop with the modified APK. That apktool decode is the smali witness for the gate above. Record old/new values, register and instruction index. Full procedure: `references/direct-apk-modification.md`.

**Putting that APK on a device is a separate step.** Choosing mode A, B or C earlier is not permission to run it. Immediately before `adb install`, `adb uninstall`, `pm clear`, or a root mount, show the user three things and wait for a new explicit yes:

- the device serial (`adb devices -l`);
- the exact commands;
- the effect: whether the stock app will be removed, whether its data will be lost, and that the certificate will differ.

If they decline, or no device is connected, stop at the modified APK and leave install to them. If install fails, do not run `adb uninstall` or clear data to recover. Uninstall the stock app only when mode A was confirmed again immediately before that uninstall command. After a confirmed install, watch `adb logcat` and have the user confirm the exact feature. Codify a device-proven change without asking for a second design approval only when that confirmation happened and the output is a fresh empty project. If the user never confirmed it on a device, you may still write the patch after the design approval in step 4, but say it is unproven and do not describe it as verified.

### 4. Write the patch

**Design approval — before creating or editing patch source.**

- Fresh empty output, and the spike already proved the change on a device: that confirmation is the approval. Do not ask again. The smali citation still has to be in what you write.
- An existing patch repository, or writing the patch before a spike proved the change: show a short design and wait for an explicit yes. Name the target method, the smali path, the fingerprint fields and why they survive obfuscation, the files you will add or edit, what will change, and what will not (server entitlements, Play Integrity, installer-source checks).
- Read patches that already exist for that app. Add a new file or a new top-level `val`. Do not overwrite or replace an existing patch unless the same yes allowed that replacement.

Layout produced by the generator (and expected by the template):

```
morphy-output/
├── src/app/morphe/patches/<goal>/<Name>Patch.kt
├── project/                     # cloned MorpheApp/morphe-patches-template (after build)
├── dist/patches-<version>.mpp   # only when compilation succeeded
├── dist/morphy-project.zip      # sources-only fallback
└── REPORT.txt                   # targets, reasons, limits, next steps
```

Minimal valid patch (skeleton — fill from real analysis):

```kotlin
package app.morphe.patches.custom

import app.morphe.patcher.Fingerprint
import app.morphe.patcher.patch.Compatibility
import app.morphe.patcher.patch.patch
import app.morphe.patcher.util.returnEarly

@Suppress("unused")
val myPatch = patch(
    name = "Short human-readable name",
    description = "What changes and what it does not change.",
    default = false,
) {
    compatibleWith(Compatibility("com.example.app", "App name"))

    execute {
        targetFingerprint.match().method.returnEarly(true)
    }
}

object targetFingerprint : Fingerprint(
    definingClass = "Lcom/example/app/FeatureManager;",
    name = "hasFeature",
    returnType = "Z",
    parameters = listOf(),
)
```

For obfuscated targets, link fingerprints structurally instead of hardcoding a short R8 name:
`classFingerprint = owningClassFingerprint` or `definingClass = { otherFingerprint.originalClassDef.type }`.

**Universal-patch rule:** if `Compatibility` has no `AppTarget(version = ...)`, the patch is
universal. `PatchLoader.checkUniversalPatchDefaults` rejects a universal patch declared
with `default = true`. Either pin the exact version (`targets = listOf(AppTarget(version = "1.2.3"))`)
or declare the patch with `default = false` and enable it explicitly (CLI: `-e "Patch name"`;
Manager: Expert mode toggle). Always prefer pinning the version for obfuscated targets.

API facts you must respect (full details: `references/patch-api.md`):

- A patch is a public top-level `val x = patch(...) { compatibleWith(...); execute { ... } }`.
- `@Patch`, `BytecodePatch`, `ResourcePatch`, `replaceMethod` are **wrong** (ReVanced API) — they will not compile.
- `filtersOtherThan` does not exist; `instructionMatches` is a property of a `Match` result, not a top-level import. Use `filters` with `MatchBefore*`/`MatchAfter*`, `anyInstruction(...)`, or `custom` for alternatives.
- Fingerprints: `definingClass`, `name`, `returnType`, `parameters`, `strings`, `filters`, `classFingerprint`, `custom`. Match with `match()` / `matchOrNull()` / `matchAll()`, read `instructionMatches[i].index`.
- Changes: `returnEarly(value)` / `returnLate(value)` (void with no argument); `replaceInstruction(index, "smali")`, `addInstructions(index, ...)`, `removeInstruction(index)`; resource/manifest helpers (`resourceXml`, `resourceFile`, `deleteResource`, `document`).
- `Z` → `true`/`false` by polarity; `V` → no argument or no-op; `J` → `0L`; `F`/`D` → `0.0`; `String` → `""`; other objects → `null`/`0` as appropriate.
- **Obfuscated names** (e.g. `az4.a()Z`): add a structural `methodCall(...)` filter and pin `AppTarget(version = "...")`, because names change every release. When a Fingerprint would be ambiguous, a class-level scan is acceptable evidence-driven fallback: `mutableClassDefBy("L...;")` then iterate `getMethods()` and select by return type plus a stable structural trait.
- Fingerprints must be unique: 0 matches = discard, several = add a distinctive string/literal, anchor used by >200 methods = unstable.
- `returnEarly(value)` inserts `const/4 v0, ...; return v0` at index 0; the original body remains as unreachable code. Verify the first instructions, not the whole method body.
- **No Kotlin compiler?** Write the patch in Java against the patcher classes shipped inside `morphe-desktop-*-all.jar`: `PatchKt.patch(name, description, default, Function1<PatchDefinition, Unit>)`, `definition.execute(Function0<Unit>)`, `PatchFunctionsKt.mutableClassDefBy(...)`, `BytecodeUtilsKt.returnEarly(method, value)`. Compile with `javac --release 17` (class major 61 is the Manager ceiling).

### 5. Verify

```bash
morphy-creator verify ./morphy-output/src/app/morphe/patches/<goal>/<Name>Patch.kt
```

Score = `100 - 40*errors - 8*warnings`; valid means no errors. Treat **<80 as unacceptable, aim >=90**. Missing `compatibleWith`, generic anchors, single-anchor fingerprints, or "patch modifies nothing" are warnings to fix, not ignore. Verification is structural only and Kotlin-only — sources still have to compile in step 6. For a hand-built Java/manual bundle, the equivalent discovery check is:
`java -jar morphe-desktop-*-all.jar list-patches --patches bundle.mpp`,
which must list the patch with the expected name and enabled state.

### 6. Build (real `.mpp` vs dry fallback)

```bash
morphy-creator build ./morphy-output
```

- `kind = mpp` → `dist/patches-<version>.mpp`: compiled patch classes + `classes.dex` in a JAR. Report the path.
- `kind = project` → `dist/morphy-project.zip`: sources only. Report **"no .mpp produced"**, the exact reason, and the `next_steps` from `REPORT.txt`. Never call the zip an installable bundle.

`REPORT.txt` is generated by `morphy-creator` after `create`/`auto`/wizard produces a deliverable; analysis-only mode writes nothing. If you take the manual fallback, write your own report (or say none was produced) instead of implying the tool created it.

A `.mpp` is a JAR with compiled patch classes, `classes.dex` (D8), optional `.mpe`
extensions, and a manifest (`Name`, `Version`, `Patcher-Version`, …).
**Target matters:** Morphe Desktop CLI accepts a class-only bundle (verified discovery and
application), while Morphe Manager requires the DEX entry. For Manager, run D8
(`d8 --min-api 26`) on the compiled classes and merge `classes.dex` into the jar.
Class files newer than Java 17 (major 61) are refused everywhere.

**Manual fallback when `read:packages`/Gradle/`morphy-creator` are unavailable:** download
`morphe-desktop-*-all.jar`, compile a Java patch against it with
`javac --release 17 -cp morphe-desktop-*-all.jar -d classes ...`, package with
`jar cfm bundle.mpp MANIFEST.MF -C classes .`, then discover/apply with
`list-patches` / `patch -p bundle.mpp -e "Patch name" <original container>`. This yields a genuine
`.mpp` for the CLI; add D8 if Manager installation is required. See
`references/build-and-mpp.md` §3b. JDK can be downloaded locally (Adoptium) when there is
no sudo/apt access.

### 7. Apply locally (this machine only)

Do not install, uninstall, clear data, or mount as part of this step. `patch -i` / `--install` and `utility install` / `utility uninstall` change a device; they belong to step 7b.

**Installed CLI contract.** Before any `morphe-desktop` command, print the version and read that jar's help if a flag is in doubt:

```bash
java -jar morphe-desktop-*-all.jar -V
java -jar morphe-desktop-*-all.jar patch --help
```

The running jar wins. If `-V` or `--help` disagrees with this skill, follow the jar and say so. Flags below were checked against Morphe Desktop CLI documentation around v1.17.0; treat them as a checklist, not a memory:

- `--exclusive` applies only the patches you name with `-e`/`--ei`, instead of every patch that is on by default.
- `-Okey=value` and `--options-file` set patch options. `-e` only enables a patch by name.
- `--unsigned` skips signing. The default is to sign.
- The default keystore is `morphe.keystore` in the CLI data root (`MORPHE_DATA_DIR`, otherwise `morphe-data/` beside the jar, otherwise the home/XDG fallback). It is not the file beside the APK, and it is not automatically the keystore on the phone. Pass `--keystore` when Desktop and Manager must share one identity.
- `utility clear-cache` deletes downloaded bundles, logs and temp files as soon as it runs. Never call it to see whether it exists. Use `utility clear-cache --info` to inspect usage without deleting anything.

**Split input.** Pass the original container to `patch`. If the user gave `app.apks` / `app.apkm` / `app.xapk`, that path is the input. An extracted `base.apk` is for reading only (`morphy-creator merge` included). Name both paths in `REPORT.txt` when they differ. The CLI merges splits itself; patching the base alone drops ABI libraries, density resources and languages.

```bash
java -jar morphe-desktop-*-all.jar patch -p bundle.mpp -e "Patch name" -o patched.apk original.apks
```

The CLI accepts `.apk/.apkm/.xapk/.apks`; `-p` is repeatable and `-e`/`-d` enable/disable by name. It needs Java 21+. Report the output path and stop. Rollback notes and the Manager keystore caveat: `references/build-and-mpp.md` §5.

### 7b. Device install — separate, and only after a new yes

Do not start this because the build succeeded or because step 1 chose a mode. Immediately before any `adb install`, `adb uninstall`, `adb push`, `pm clear`, `patch -i`, `utility install` / `utility uninstall`, or a root mount, show the serial (`adb devices -l`), the exact commands, and the effect (stock app removed or not, data lost or not, certificate changed). Wait for an explicit yes. If install fails, do not uninstall or clear data to recover. Uninstall the stock app only when mode A was confirmed again immediately before that command.

Then confirm `patched.apk` in the chosen mode and watch `adb logcat`. In-place mode conflicts with the stock app because the certificate changed. Clone mode installs side by side only if a package-name-change patch was actually applied (verify the output manifest). Root mount needs an exact version match. If no device is available or the user declines, stop at `patched.apk`. Rollback: reinstall the original APK (A), uninstall the clone (B), unmount/reboot (C).

Morphe Manager on device is the alternative when the user wants to do this themselves: copy the `.mpp` → Sources → `+` → Local → select file → pick app → apply → install. Export/save the patched APK from Manager if needed. Version-specific patches require the exact app version Manager asks for. Do not push those Manager steps onto the device for the user.

If the app redirects to the Play Store or refuses to run because of an installer-source check, handle it separately from signature conflicts: the `Change installer source` patch fixes the app's own check, Manager's **Install as Play Store** changes the recorded installer, and `adb install -i com.android.vending` is for testing only. Details: `references/install-source-and-play-checks.md`.

For patched apps that depend on Google Play Services, Morphe points users to its own fork **MicroG RE** (`app.revanced.android.gms`, v7.4.0+ from `morphe.software/microg`), not upstream microG (`com.google.android.gms`). It is a real code fork aimed at patched apps, **not** a general drop-in for unpatched devices. Login can still fail (Workspace/Family Link, 2FA device confirmation, Credential Manager, device registration). Follow `references/google-sign-in-and-microg.md` for the exact failures, official workarounds and the user-facing note.

### 8. Publish (only if the user asks)

Use `MorpheApp/morphe-patches-template` as a new repo, update `group` and `patches.about`, generate a signing key (`./gradlew generateSigningKey`, commit only `morphe-signing.pub`, keep `morphe-signing.key` as `MORPHE_SIGNING_KEY` secret), develop on `dev`, use `release.yml` rather than manual releases, then submit the repository URL at `morphe-patches.software` ("Submit a bundle") or let users add a remote patch source. Full checklist: `references/build-and-mpp.md`.

## Fast reference

| Need | Command / source |
|---|---|
| Goals and ids | `morphy-creator recipes` |
| Fetch original APK | `apkeep -a pkg -d google-play -e <email> -t <aas_token> -o split_apk=true .`; version pin only with `-d f-droid|apk-pure -a pkg@version` (see `references/apk-sourcing.md`) |
| Analyse APK, no writes | `morphy-creator inspect app.apk --details` |
| Evidence dossier | `morphy-creator investigate app.apk --goal "..." --details --json` |
| Generate non-interactively | `morphy-creator create app.apk --for ads,premium -y -o ./out` |
| Natural language goal | `morphy-creator auto app.apk --prompt "remove ads and allow screenshots"` |
| Structural check | `morphy-creator verify file.kt` |
| Decompile / split merge | `morphy-creator unpack app.apk` / `morphy-creator merge bundle.apkm` |
| Decode / rebuild APK | `apktool d -f app.apk -o work` / `apktool b work -o unsigned.apk` |
| Align / sign | `zipalign -P 16 -f 4 unsigned.apk aligned.apk` / `apksigner sign --ks <keystore> --out patched.apk aligned.apk` |
| Environment check | `morphy-creator doctor` |
| Build | `morphy-creator build ./out` |
| CLI version (do this first) | `java -jar morphe-desktop-*-all.jar -V` — the installed jar wins over this file |
| Apply `.mpp` locally | `java -jar morphe-desktop-*-all.jar patch -p bundle.mpp -e "Patch name" -o patched.apk <original container>` |
| Device install | Only after a fresh yes: `adb devices -l`, then the exact install command / `adb logcat`. Inspect cache with `utility clear-cache --info`; do not clear it casually. |
| Installer-source redirect | `-e "Change installer source" -OpackageInstallerName=com.android.vending` / Manager **Install as Play Store** (see `references/install-source-and-play-checks.md`) |
| Manual compile (no token) | `javac --release 17 -cp morphe-desktop-*-all.jar -d classes ...` |
| Manual package | `jar cfm bundle.mpp MANIFEST.MF -C classes .` |
| Manual discovery / apply | `java -jar morphe-desktop-*-all.jar list-patches --patches bundle.mpp` / `patch -p bundle.mpp -e "Patch name" <original container>` |
| DEX for Manager | `mkdir -p dex && d8 --release --min-api 26 --output dex ... && jar uf bundle.mpp -C dex classes.dex` |
| AI tools over MCP | `morphy-creator mcp` (`morphy_inspect_apk`, `morphy_investigate`, `morphy_xrefs`, `morphy_search_strings`, `morphy_preferences`, `morphy_class_details`, `morphe_build_bundle`, …) |

## Load a reference when the task needs it

- `references/objectives-and-analysis.md` — goal → signal → strategy mapping, polarity, evidence scoring, framework/packer limits.
- `references/patch-api.md` — exact API signatures, filters, locations, instructions, resources, complete example files.
- `references/build-and-mpp.md` — `.mpp` internals, toolchain/token setup, installed CLI contract, build commands, dry fallback, install, publishing.
- `references/apk-sourcing.md` — obtaining the original APK with `apkeep` or device extraction; split containers stay the `patch` input.
- `references/install-source-and-play-checks.md` — Play-redirect / installer-source checks: local `Change installer source` patch, Manager Play Store installer, adb attribution, root mount, and attestation limits.
- `references/direct-apk-modification.md` — exploratory spike: smali/DEX edits, rebuild, sign, then a separate device confirmation, then codify into the Morphe patch.
- `references/examples.md` — copyable full patches: screenshots, premium, obfuscated target, extension-based, resource/manifest patch.
- `references/google-sign-in-and-microg.md` — Morphe's MicroG RE fork vs upstream microG; whether "Sign in with Google" survives patching; documented failures, workarounds, user-facing note.
- `references/auditing-patch-sources.md` — general supply-chain rule for any patch source / prebuilt `.mpp`: open source ≠ safe, review what the patch injects, mirrors, blobs, stars, rebuild.

## Primary sources

- `SatanMerde/Morphy-Patches-Creator` (CLI, analyser, generator, verifier, existing narrow skill).
- `MorpheApp/morphe-patcher` docs (patch anatomy, fingerprinting, APIs, changes) and `MorpheApp/morphe-patches-template`.
- `morphe-manager/docs/patching-simple-mode.md`, `patch-sources.md`, `apk-download-helper.md`, `installers.md`; `morphe.software`; `morphe-patches.software`.
- `EFForg/apkeep` (`README.md`, `USAGE`, `USAGE-google-play.md`) for original APK acquisition.
- `MorpheApp/morphe-patches` (`ChangeInstallerSource.kt`) and Android `InstallSourceInfo` for installer-source checks.
- `MorpheApp/MicroG-RE` (releases/issues/PRs) and `morphe.software/faq` for GmsCore fork behaviour and Google-login troubleshooting.
- `Paresh-Maheshwari/morphe-ai` `plugins/morphe-patch-creator` (smali-before-code, design approval, installed CLI contract, split-container input, framework/packer limits, device actions not implied by a build). The operational rules were adapted; Claude-only plugin mechanics were not copied.

When these sources disagree, trust the current `morphe-patcher` API docs/source over older tutorials, trust the installed `morphe-desktop` jar (`-V` / `--help`) over this file's flag list, and trust `morphy-creator doctor`/Gradle logs over guesses.
