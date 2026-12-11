# Direct APK modification (exploratory spike)

Use this before writing the final Morphe patch when you need to prove exactly what changes and what behaviour follows. A patch is a set of instructions; a spike is the same change executed on the real APK so the target, register, value and expected behaviour are known before any Kotlin is written.

## Ask the user first

Before rebuilding and installing anything, ask explicitly and let the user decide:

- **Install mode:**
  - **(A) In-place** — keep the original package name; the stock app must be uninstalled first, so its data is lost.
  - **(B) Clone** — change the package name; the original and its data stay installed side by side.
  - **(C) Root mount** if the device is rooted — the original stays installed; the exact app version must match.
- **Device:** do not assume one is connected. Produce the modified APK on this machine either way.

Choosing A, B or C is not permission to touch the phone. Immediately before `adb install`, `adb uninstall`, `pm clear`, or a root mount, show the serial from `adb devices -l`, the exact commands, and the effect (stock app removed or not, data lost or not, certificate changed). Wait for a new explicit yes. If the user declines or no device is connected, stop after the modified APK.

Do not choose an install mode silently. If install fails, do not uninstall or clear data to recover. Uninstall the stock app only when mode A was confirmed again immediately before that uninstall command.

## Workflow

1. **Back up** the original APK and note its version, package and signing certificate.
2. **Decode:** `apktool d -f app.apk -o work`.
3. **Locate the target from evidence**, not from a guess: `morphy-creator inspect app.apk --details`, `morphy-creator investigate ...`, JADX, or `rg` over the decoded smali. This decode is the smali witness: record the file path, method signature, instruction index, the exact instruction line, the register and the current value. Do not write a Morphe patch from JADX or from `investigate` alone.
4. **Edit smali first** because it is readable and directly rebuildable. When you need finer control over instructions or registers, edit at the DEX/bytecode level. Tools such as dexlib2 or baksmali/smali are examples, not requirements; direct editing with the basic tools you already have (text editor plus `apktool`) also works for smali. For clone mode, change the package name here, before rebuilding, and update provider authorities/permissions as needed; Morphe's `Clone app` patch does this automatically. Not all apps clone cleanly.
5. **Rebuild:** `apktool b work -o unsigned.apk`.
6. **Align and sign:**
   ```bash
   zipalign -P 16 -f 4 unsigned.apk aligned.apk
   apksigner sign --ks <keystore> --out patched.apk aligned.apk
   ```
   `zipalign`/`apksigner` come from the Android SDK build-tools. Run `zipalign` **before** signing; `-p` is deprecated, use `-P 16` for 16 KiB page alignment of native libraries.
7. **Stop on this machine** with `patched.apk`. Device install is a separate confirmation, as above.
8. **Only after that yes, install** according to the chosen mode:
   - In-place: uninstall the stock app only with a fresh yes for that command, then `adb install patched.apk`.
   - Clone: install side by side; the package rename must already be in the rebuilt APK.
   - Root mount: follow the device's mount procedure, still after the fresh yes.
9. **Verify the exact feature**, not just the UI:
   - `adb logcat` for crashes, exceptions, and the code path you changed.
   - Exercise the feature end to end and have the user confirm whether it works fully.
   - If the decision is server-side, check what the server returns; a local flag change is not proof.
10. **Record the result:** old value → new value, register/index, observed behaviour, server response if any, pass or fail.
11. **Codify only what was proven.** The smali citation is mandatory either way. If the user confirmed the feature on a device and the output is a fresh empty project, that confirmation is the design approval. If you are writing into an existing patch repository, or the device check never happened, show the design and wait for an explicit yes before editing sources, and say the behaviour is unproven when no device check happened. Then run `morphy-creator verify` and build the `.mpp`.

## Precision ladder

| Level | Use it when | Examples |
|---|---|---|
| Smali | Default: readable, rebuildable with `apktool` | edit a `const`, remove a branch, replace a call |
| DEX / bytecode | Exact instruction or register control needed | dexlib2, baksmali/smali |
| Binary DEX edit | Last resort, only with a documented before/after hash | hex editor or a targeted binary patch |

Never guess a register or instruction index: read them from the matched instruction (`getInstruction<OneRegisterInstruction>().registerA` is the same idea in the patch API).

## Rollback

- Keep the original APK and signing key.
- In-place: reinstall the original APK.
- Clone: uninstall the clone; the original is untouched.
- Root mount: unmount or reboot.

## Stop conditions

Stop and report instead of claiming success when: the app crashes, the feature still behaves the same, the server rejects the change, the app uses anti-tamper or attestation, no evidence-backed target exists, or the user declines installation. A changed UI alone is not proof that the change works.
