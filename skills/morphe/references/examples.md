# Full patch examples (copy, then replace targets with real analysis results)

All examples below are adapted from real sources (`SatanMerde/Morphy-Patches-Creator/README.md`, `examples/SampleUnlockPatch.kt`, `morphy_creator/synthesizer/kotlin.py`, `MorpheApp/morphe-patches-template`, `morphe-patcher` docs). **Never ship an example unchanged** — the class, method, strings, version and `default` flag must come from `morphy-creator inspect` / `investigate` for the actual APK.

## 1. Allow screenshots (`FLAG_SECURE`, literal + replaceInstruction)

```kotlin
package app.morphe.patches.screenshots

import app.morphe.patcher.Fingerprint
import app.morphe.patcher.literal
import app.morphe.patcher.extensions.InstructionExtensions.replaceInstruction
import app.morphe.patcher.patch.Compatibility
import app.morphe.patcher.patch.patch
import com.android.tools.smali.dexlib2.iface.instruction.OneRegisterInstruction

@Suppress("unused")
val allowScreenshotsPatch = patch(
    name = "Allow screenshots",
    description = "Stop the app from blocking screen capture.",
    default = false,
) {
    compatibleWith(Compatibility("org.example.app", "app"))

    execute {
        // org.example.BaseActivity.onResume: remove the blocking flag
        val target = onResumeFingerprint.match()
        val match = target.instructionMatches.first()
        val register = match.getInstruction<OneRegisterInstruction>().registerA
        target.method.replaceInstruction(match.index, "const/16 v$register, 0x0")
    }
}

private object onResumeFingerprint : Fingerprint(
    definingClass = "Lorg/example/BaseActivity;",
    name = "onResume",
    returnType = "V",
    parameters = listOf(),
    filters = listOf(literal(8192)),   // 0x2000 = FLAG_SECURE
)
```

Why it works: the app calls `addFlags(0x2000)`; replacing the literal with `0x0` makes the call harmless. Only strategy for this goal.

## 2. Unlock a local premium check (`returnEarly`)

```kotlin
package app.morphe.patches.premium

import app.morphe.patcher.Fingerprint
import app.morphe.patcher.patch.Compatibility
import app.morphe.patcher.patch.patch
import app.morphe.patcher.util.returnEarly

@Suppress("unused")
val unlockPremiumPatch = patch(
    name = "Unlock premium / paid features",
    description = "Bypass local in-app purchase and subscription checks.",
    default = false,
) {
    compatibleWith(Compatibility("com.example.app", "app"))

    execute {
        // com.example.billing.BillingManager.isPremiumUser: always answer "yes"
        isPremiumUserFingerprint.match().method.returnEarly(true)
    }
}

private object isPremiumUserFingerprint : Fingerprint(
    definingClass = "Lcom/example/billing/BillingManager;",
    name = "isPremiumUser",
    returnType = "Z",
    parameters = listOf(),
    strings = listOf("INAPP_PURCHASE_ITEM_LIST"),
)
```

Polarity check: for `isTrialExpired()` the correct call is `returnEarly(false)`, not `true`.

## 3. Obfuscated target (`methodCall` filter + version pin)

```kotlin
package app.morphe.patches.premium

import app.morphe.patcher.Fingerprint
import app.morphe.patcher.methodCall
import app.morphe.patcher.patch.AppTarget
import app.morphe.patcher.patch.Compatibility
import app.morphe.patcher.patch.patch
import app.morphe.patcher.util.returnEarly

@Suppress("unused")
val obfuscatedPremiumPatch = patch(
    name = "Unlock premium (obfuscated build)",
    description = "Uses a stable callee and an exact app version; R8 names change each release.",
    default = true,
) {
    compatibleWith(
        Compatibility(
            name = "app",
            packageName = "com.example.app",
            targets = listOf(AppTarget(version = "3.72.0")),
        )
    )

    execute {
        az4Fingerprint.match().method.returnEarly(true)
    }
}

private object az4Fingerprint : Fingerprint(
    definingClass = "Laz4;",
    name = "a",
    returnType = "Z",
    parameters = listOf(),
    filters = listOf(
        methodCall(definingClass = "Lrd5;", name = "e"),
    ),
)
```

Never rely on a short R8 name alone; the structural filter and `AppTarget` are what keep this from breaking/mismatching.

## 4. Extension-based patch (official template style, `dependsOn` + `extendWith`)

```kotlin
package app.template.patches.example

import app.morphe.patcher.extensions.InstructionExtensions.addInstructions
import app.morphe.patcher.patch.patch
import app.template.patches.shared.Constants.COMPATIBILITY_EXAMPLE

private const val EXTENSION_CLASS = "Lapp/template/extension/ExamplePatch;"

@Suppress("unused")
val examplePatch = patch(
    name = "Example Patch",
    description = "Example patch to start with.",
    default = true,
) {
    compatibleWith(COMPATIBILITY_EXAMPLE)
    dependsOn(internalPatch)
    extendWith("extensions/extension.mpe")

    execute {
        AdLoaderFingerprint.method.addInstructions(
            0,
            """
                invoke-static {}, $EXTENSION_CLASS;->showAds()Z
                move-result v0
                return v0
            """
        )
    }
}
```

Fingerprint from the same template:

```kotlin
import app.morphe.patcher.Fingerprint
import app.morphe.patcher.InstructionLocation.MatchAfterImmediately
import app.morphe.patcher.fieldAccess
import app.morphe.patcher.literal
import app.morphe.patcher.methodCall
import app.morphe.patcher.opcode
import app.morphe.patcher.string
import com.android.tools.smali.dexlib2.Opcode

object AdLoaderFingerprint : Fingerprint(
    definingClass = "Lcom/some/app/ads/AdsLoader;",
    name = "showAds",
    isStatic = false,
    returnType = "Z",
    parameters = listOf("Ljava/lang/String;", "I", "L"),
    filters = listOf(
        fieldAccess(opcode = Opcode.IGET, definingClass = "this", type = "Ljava/util/Map;"),
        string("showBannerAds"),
        methodCall(definingClass = "Ljava/lang/String;", name = "equals"),
        opcode(Opcode.MOVE_RESULT, MatchAfterImmediately()),
        literal(1337),
        opcode(Opcode.IF_EQ),
    )
)
```

`invoke` is smali text here, not a Kotlin function. Use `ExternalLabel` with `addInstructionsWithLabels` if you need to jump past inserted code.

## 5. Resource / manifest patch (structure from official docs)

```kotlin
package app.morphe.patches.custom

import app.morphe.patcher.patch.patch

@Suppress("unused")
val uiCleanupPatch = patch(
    name = "Hide playback button",
    description = "Hides a layout element from the player.",
    default = false,
) {
    compatibleWith(app.morphe.patcher.patch.Compatibility("com.example.app", "app"))

    execute {
        resourceXml("res/layout/player.xml").use { layout ->
            val button = layout.elementByAttribute("android:id", "@id/play_button")
            button.setAttribute("android:visibility", "gone")
        }
        document("AndroidManifest.xml").use { doc -> /* DOM edits */ }
    }
}
```

`resourceXml` must be closed with `use` to persist changes. `resourceFile(path, false)` replaces a file without decoding; `deleteResource(path)` removes it. Apps that read their own certificate may need `retainOriginalV1Signature()` (or v2 with `AppTarget(minSdk = 28)`).

This resource-only patch has no bytecode change, so it has no `Fingerprint` object. `morphy-creator verify` is a structural Kotlin-only check and will report the missing fingerprint as an error even though the patch is valid for Morphe. Either add a fingerprint when the patch also changes bytecode, or ignore that specific verifier message for resource-only patches and say so in the report.

## 6. Always-on void method (`returnEarly` without a value)

```kotlin
import app.morphe.patcher.util.returnEarly

TrackingFingerprint.method.returnEarly()
```

Use for `tracking` / `screenshot_watermark` / void update prompts. If other code relies on the original side effects, use `returnLate()` instead.

## 7. Java fallback when Kotlin/Gradle are unavailable

Build against the patcher classes inside `morphe-desktop-*-all.jar`; compile with
`javac --release 17` and package with `jar cfm bundle.mpp MANIFEST.MF -C classes .`.
Full API details are in `references/patch-api.md` §4.

```java
public static final Patch examplePatch = PatchKt.patch(
    "Example patch",
    "Changes a local decision only.",
    false, // universal patch: must not default to true
    new Function1<PatchDefinition, Unit>() {
        @Override public Unit invoke(PatchDefinition def) {
            def.compatibleWith(new Compatibility("com.example.app"));
            def.execute(new Function0<Unit>() {
                @Override public Unit invoke() {
                    MutableClass owner = PatchFunctionsKt.mutableClassDefBy("Lcom/example/app/FeatureManager;");
                    for (MutableMethod m : owner.getMethods()) {
                        if ("hasFeature".equals(m.getName()) && "Z".equals(m.getReturnType())) {
                            BytecodeUtilsKt.returnEarly(m, true);
                        }
                    }
                    return Unit.INSTANCE;
                }
            });
            return Unit.INSTANCE;
        }
    }
);
```

Verify discovery with `list-patches --patches bundle.mpp` and apply with
`patch -p bundle.mpp -e "Example patch" app.apk`. Add D8 `classes.dex` if the bundle must
also work in Morphe Manager.
