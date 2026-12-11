# `app.morphe.patcher` API reference (current)

Use this when writing or reviewing Kotlin patch sources. Sources: `MorpheApp/morphe-patcher` docs (`2_2_patch_anatomy.md`, `2_2_1_fingerprinting.md`, `3_structure_and_conventions.md`, `4_apis.md`, `5_patcher_changes.md`) and source (`Fingerprint.kt`, `InstructionFilter.kt`, `InstructionExtensions.kt`, `patch/Patch.kt`, `patch/Compatibility.kt`), plus `MorpheApp/morphe-patches-template` and `SatanMerde/Morphy-Patches-Creator/morphy_creator/synthesizer/kotlin.py`.

## 1. Patch anatomy

```kotlin
fun patch(
    name: String? = null,
    description: String? = null,
    default: Boolean = true,
    block: PatchDefinition.() -> Unit = {},
): Patch
```

- The patch is a **public top-level `val`**; `@Patch` does not exist. `PatchLoader` will not load patches without `name`.
- DSL inside the block: `compatibleWith(...)`, `dependsOn(otherPatch)`, `extendWith("extensions/extension.mpe")`, `extendWithAll { ... }`, `execute { ... }`, `finalize { ... }`, options via `stringOption` / `option<T>()`.
- Dependencies run before `execute`; `finalize` runs in reverse order.
- Packages: generator uses `app.morphe.patches.<category>`; official template uses `app.template.patches.<category>`. Any package compiles; follow the project's convention.

```kotlin
@Suppress("unused")
val myPatch = patch(
    name = "Human-readable name",
    description = "What changes, and what it does not.",
    default = false,
) {
    compatibleWith(Compatibility("com.example.app", "App name"))
    execute { /* changes */ }
}
```

### Compatibility

```kotlin
Compatibility(
    packageName: String,
    name: String,
    description: String? = null,
    apkFileType: ApkFileType? = null,
    appIconColor: Int? = null,
    signatures: Set<String>? = null,
    targets: List<AppTarget> = listOf(AppTarget(version = null)),
    formFactor: FormFactor? = FormFactor.MOBILE,
)

AppTarget(
    version: String? = null,
    versionCodes: Map<SupportedAbi, Int>? = null,
    isExperimental: Boolean = false,
    minSdk: Int? = null,
    description: String? = null,
)
```

Positional order is `(packageName, name)`; named arguments are clearer. `version = null` means any version. `versionCodes` handles ABIs sharing one `versionName`. `minSdk = 28` is required if retaining the original v2 signature.

Pin the version when class/method names are obfuscated short identifiers (`a`, `az4`):

```kotlin
compatibleWith(
    Compatibility(
        name = "app",
        packageName = "com.example.app",
        targets = listOf(AppTarget(version = "3.72.0")),
    )
)
```

`compatibleWith` is a **display/compatibility declaration for Manager/CLI, not an execution barrier** — patches can still run on other packages/versions. Always include it (verifier warns otherwise).

**Universal-patch constraint:** with no `AppTarget(version = ...)` (the default
`targets = listOf(AppTarget(version = null))`), the patch is universal. Runtime
`PatchLoader.checkUniversalPatchDefaults` throws
`Universal patches must be declared with default false` for a universal patch with
`default = true`. Pin the version, or set `default = false` and enable explicitly
(CLI `-e "Patch name"`, Manager Expert mode).

### API migration note (2.3.0)

`bytecodePatch` / `resourcePatch` / `rawResourcePatch` and their contexts are deprecated in favour of single `patch(...)` plus global functions. Old code still compiles with warnings. `get(path)`/`this[path]` → `resourceFile(path)`; `delete(name)` → `deleteResource(name)`; `Patch<*>` → `Patch`.

## 2. Fingerprints

```kotlin
object MyFingerprint : Fingerprint(
    definingClass = "Lcom/example/FeatureManager;",
    name = "hasFeature",
    returnType = "Z",
    parameters = listOf(),
)
```

| Parameter | Meaning |
|---|---|
| `definingClass` | Class holding the method; compared per `StringComparisonType` |
| `name` | Exact method name; `<init>`, `<clinit>` for constructors |
| `accessFlags` | Exact flags (`AccessFlags.PUBLIC`, …) — brittle across versions |
| `isStatic` | Lighter alternative to `accessFlags`; cannot be combined with it |
| `returnType`, `parameters` | Descriptors, with partial comparison |
| `superclass`, `interfaces` | Describe the method's class |
| `classFingerprint` | Find the class via another fingerprint first |
| `filters` | Ordered instruction filters |
| `strings` | Unordered string matches (exact since 2.2.0); results in `stringMatches` |
| `custom = { method, classDef -> ... }` | Arbitrary condition; slower, use only when needed |

String comparison rules:

- `"Lfoo/Bar;"` or primitive / array descriptor → exact equality.
- `"L"`, `"Lcom/some/app/"`, `"["` → starts with.
- `"/String;"` → ends with.
- `"Ads"` → contains.

For obfuscated classes prefer `"L"` or structural filters. `"this"` inside `methodCall`/`fieldAccess` means the fingerprint's own class (not subclasses).

### Instruction filters (`filters`)

| Filter | Matches |
|---|---|
| `opcode(Opcode.X)` | one instruction |
| `string(value)` | `const-string`; `EQUALS` default or `StringComparisonType` |
| `methodCall(...)` | `definingClass`, `name`, `parameters`, `returnType`, `opcodes`, or `smali = "..."`, or `reference = { ... }` |
| `fieldAccess(...)` | `definingClass`, `name`, `type`, `opcodes`, or `smali = "..."` |
| `literal(value)` | `const` holding Int/Long/Float/Double, or `lambda () -> Long?` |
| `resourceLiteral(type, name)` | `const` holding an APK resource id; `exceptionIfResourceNotFound = false` for optional |
| `newInstance(type)`, `checkCast(type)`, `instanceOf(type)` | corresponding instructions |
| `anyInstruction(f1, f2, ...)` | OR of filters, for version differences |
| `OpcodesFilter.opcodesToFilters(*opcodes)` | consecutive opcode pattern; fragile, avoid |

```kotlin
import app.morphe.patcher.InstructionLocation.MatchAfterImmediately
import com.android.tools.smali.dexlib2.Opcode

object AdLoaderFingerprint : Fingerprint(
    definingClass = "Lcom/some/app/ads/AdsLoader;",
    name = "showAds",
    returnType = "Z",
    parameters = listOf("Ljava/lang/String;", "I", "L"),
    filters = listOf(
        fieldAccess(opcode = Opcode.IGET, definingClass = "this", type = "Ljava/util/Map;"),
        string("showBannerAds"),
        methodCall(definingClass = "Ljava/lang/String;", name = "equals"),
        opcode(Opcode.MOVE_RESULT, MatchAfterImmediately()),
        literal(1337),
        opcode(Opcode.IF_EQ),
    ),
)
```

```kotlin
methodCall(smali = "Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;")
fieldAccess(smali = "Landroid/os/Build;->MODEL:Ljava/lang/String;")
```

`strings = listOf("a", "b")` matches in any order, exact equality; `filters = listOf(string("a"), string("b"))` matches in order — prefer `filters` when order matters. Use `string("player_", StringComparisonType.STARTS_WITH)` for patterns or `anyInstruction(...)` for variants.

### Instruction locations

`MatchAfterAnywhere()` (default), `MatchAfterImmediately()` (not first), `MatchAfterWithin(n)`, `MatchFirst()` (must be first), `MatchAfterLast()`, `MatchBeforeAnywhere()`, `MatchBeforeImmediately()`, `MatchBeforeWithin(n)`, `MatchBeforeFirst()` (all `Before*` not first). Since 2.0.0 a failed later filter retries the previous filter's next match (visible mainly with `Immediately`/`Within`/`AfterLast`/`Before*`).

### Linking fingerprints with lambdas

```kotlin
object SearchBoxListenerFingerprint : Fingerprint(
    filters = listOf(
        fieldAccess(definingClass = "this", type = { SearchBoxHintFingerprint.originalClassDef }),
        methodCall(reference = { SearchBoxUpdateFingerprint.originalMethod }),
    )
)

object RequestFingerprint : Fingerprint(
    superclass = "Lcom/some/app/network/",
    returnType = "Lcom/some/app/network/RequestTask;",
    parameters = listOf("Lcom/some/app/network/HttpRequest;", "Lcom/some/app/network/RequestCallbacks;"),
)
```

If one type parameter uses a lambda, all type parameters must. `filtersOtherThan` does not exist in this API: `instructionMatches` is a property of a `Match` result, not a top-level import, and alternative instruction matching is done with `filters` plus `MatchBefore*`/`MatchAfter*`, `anyInstruction(...)`, or `custom`.

### Consuming matches

```kotlin
execute {
    AdLoaderFingerprint.let { result ->
        val filter4 = result.instructionMatches[3]   // 4th filter, same order
        val index = filter4.index
        val reg = filter4.getInstruction<OneRegisterInstruction>().registerA
        result.method.addInstructions(index + 1, "const/4 v$reg, 0x0")
    }
}
```

`Match` exposes `index`, `instruction`, `getInstruction<T>()`, `methodReference`, `fieldReference`, `getMethodCalled()`, `getFieldAccessed()`. Fingerprint results: `match()`, `matchOrNull()`, `matchSingle()`, `matchAll()` (+ `OrNull` variants), `instructionMatches(OrNull)`, `stringMatches(OrNull)`, `clearMatch()`, `patchException()`, `originalMethod(OrNull)`, `method(OrNull)`, `originalClassDef(OrNull)`, `classDef(OrNull)`. `original*` is read-only; the others copy the class for editing.

Rules: a fingerprint matches once unless `clearMatch()`; editing instructions invalidates indices (edit from the bottom up or re-match); shared fingerprints need `clearMatch()` between patches; `@validate` with `--validate` enforces single matches.

## 3. Changing bytecode

### `returnEarly` / `returnLate` (safest)

Imports: `app.morphe.patcher.util.returnEarly`, `...returnLate`. These imports bring Kotlin extension functions on `MutableMethod` into scope; they are not top-level functions.

```kotlin
IsPremiumFingerprint.method.returnEarly(true)
ShouldShowAdsFingerprint.method.returnLate(false)
LogAnalyticsFingerprint.method.returnEarly()          // void
GetAdConfigFingerprint.method.returnEarly(null)       // object/array
```

`returnEarly` skips all original code; `returnLate` keeps side effects then returns the value on every exit. Use `returnLate` when other code depends on those side effects. `returnBoxedBooleanEarly(Boolean)` exists for `Boolean`/`Object` boxes. `returnEarly(value)` inserts the return instructions at index 0, so the original body remains as unreachable code; verify by inspecting the first instructions of the method rather than expecting the body to be empty.

Value mapping: `Z` → `true`/`false` (polarity!); `V` or clear-body → no argument; `J` → `0L`; `F`/`D` → `0.0`; `Ljava/lang/String;` → `""`; others → `0`/`null`.

### Instruction extensions

Import individually from `app.morphe.patcher.extensions.InstructionExtensions`:

| Function | Signature |
|---|---|
| `addInstruction` | `(index: Int, smali: String)`, `(smali: String)` to append, plus `BuilderInstruction` variants |
| `addInstructions` | `(index: Int, smali: String)`; the index-less overload is `@Deprecated(level = HIDDEN)` |
| `addInstructionsWithLabels` | `(index, smali, vararg ExternalLabel)` |
| `addInstructionsAtControlFlowLabel` | `(index, smali, labels...)` |
| `removeInstruction` | `(index: Int)` |
| `removeInstructions` | `(index, count)` or `(count)` |
| `replaceInstruction` | `(index: Int, smali: String)` or `(index, BuilderInstruction)` |
| `replaceInstructions` | `(index, smali: String)` or `(index, List<BuilderInstruction>)` |

`invoke` is **not** a Kotlin function — it is smali text:

```kotlin
Fingerprint.method.addInstructions(0, """
    invoke-static {}, $EXTENSION_CLASS;->showAds()Z
    move-result v0
    return v0
""")
```

For branches use `ExternalLabel("skip", index)` with `addInstructionsWithLabels` or `addInstructionsAtControlFlowLabel`. For free registers: `findFreeRegister(index, excluded...)`, `getFreeRegisterProvider(index, count, excluded...).getFreeRegister4Bit()`, `cloneParameters()`, `addFreeRegisters(n)`; remember `invoke/range` uses `registersUsed` differently.

FLAG_SECURE example (literal + index from filter):

```kotlin
import com.android.tools.smali.dexlib2.iface.instruction.OneRegisterInstruction

val target = onResumeFingerprint.match()
val match = target.instructionMatches.first()
val register = match.getInstruction<OneRegisterInstruction>().registerA
target.method.replaceInstruction(match.index, "const/16 v$register, 0x0")
```

### Resources and manifest (global functions after 2.3.0)

```kotlin
execute {
    document("AndroidManifest.xml").use { doc -> /* DOM edits */ }
    resourceFile("res/values/strings.xml").let { f -> f.writeText(f.readText()) }
    resourceXml("res/layout/player.xml").use { layout ->
        val button = layout.elementByAttribute("android:id", "@id/play_button")
        button.setAttribute("android:visibility", "gone")
        button.parent!!.insertChild(button.index, "ImageView") {
            setAttribute("android:id", "@+id/morphe_button")
        }
    }
    deleteResource("res/values/strings.xml")
    listApkEntries("lib/").filterNot { it.startsWith("lib/arm64-v8a/") }.forEach { deleteResource(it) }
    decode("res/values*/colors.xml")
    val id = resourceId(ResourceType.STRING, "app_name")
}
```

`resourceXml` edits compiled XML directly and must be closed with `use` to persist. `resourceFile(path, false)` replaces a file without decoding. `strings.resource("app_name")` edits a single string. Apps reading their own signature may need `retainOriginalV1Signature()` / `retainOriginalV2Signature()` (v2 needs `minSdk = 28`).

### Extensions and advanced helpers

- `extendWith("complex-patch.mpe")` merges precompiled DEX before execution; `extendWithAll { ... }` resolves suppliers at execution time.
- `addPatchInterface(INTERFACE, "patch_method", SomeFingerprint.method | field | smali)` lets extension code call obfuscated members.
- `mutableClassDefBy(...)`, `classDefBy(...)`, `classDefByStrings(...)`, `replaceStrings(old to new, ...)` (2.5.0), `matchAllMethodIndicesForEach(requireMatches = false) { index -> ... }`, `findInstructionIndicesReversed(filter)`, `validate`, `packageMetadata.obbFiles`.

The Morphy generator itself only emits `returnEarly(...)` and `replaceInstruction(...)`; the other APIs are available when hand-writing patches.

### From a direct-modification spike to a patch

| Spike edit (see `references/direct-apk-modification.md`) | Patch API |
|---|---|
| Replace a literal instruction | `replaceInstruction(index, "const/16 v$register, 0x0")` |
| Force a boolean return | `returnEarly(true)` / `returnEarly(false)` |
| Remove a branch | `removeInstruction(index)` |
| Insert a call | `addInstructions(index, "invoke-...; move-result ...")` |
| Change a resource or layout value | `resourceXml("...").use { ... }` |
| Change a manifest attribute | `document("AndroidManifest.xml").use { ... }` |

The spike's confirmed class, method, register and instruction index become the fingerprint anchors and the index used by the patch. Codify only the change you actually verified.

## 4. Java interop fallback (no Kotlin compiler)

When `kotlinc`/Gradle are unavailable, the patcher API shipped inside
`morphe-desktop-*-all.jar` can be used directly from Java. Compile with
`javac --release 17` so class files stay at major version 61.

```java
package app.local.patches;

import app.morphe.patcher.patch.Compatibility;
import app.morphe.patcher.patch.Patch;
import app.morphe.patcher.patch.PatchDefinition;
import app.morphe.patcher.patch.PatchFunctionsKt;
import app.morphe.patcher.patch.PatchKt;
import app.morphe.patcher.util.BytecodeUtilsKt;
import app.morphe.patcher.util.proxy.mutableTypes.MutableClass;
import app.morphe.patcher.util.proxy.mutableTypes.MutableMethod;
import kotlin.Unit;
import kotlin.jvm.functions.Function0;
import kotlin.jvm.functions.Function1;

public final class ExamplePatch {
    public static final Patch examplePatch = PatchKt.patch(
        "Example patch",
        "Changes a local decision only.",
        false, // universal patches must not default to true
        new Function1<PatchDefinition, Unit>() {
            @Override public Unit invoke(PatchDefinition def) {
                def.compatibleWith(new Compatibility("com.example.app"));
                def.execute(new Function0<Unit>() {
                    @Override public Unit invoke() {
                        MutableClass owner = PatchFunctionsKt.mutableClassDefBy("Lcom/example/app/FeatureManager;");
                        boolean changed = false;
                        for (MutableMethod m : owner.getMethods()) {
                            if ("hasFeature".equals(m.getName()) && "Z".equals(m.getReturnType())) {
                                BytecodeUtilsKt.returnEarly(m, true);
                                changed = true;
                            }
                        }
                        if (!changed) throw new IllegalStateException("target method not found");
                        return Unit.INSTANCE;
                    }
                });
                return Unit.INSTANCE;
            }
        }
    );
}
```

Package the compiled classes into a JAR renamed `.mpp` with a manifest carrying `Name`,
`Description`, `Version`, `Patcher-Version`. `PatchLoader` discovers the public static
`Patch` field. The class-scan approach above is an evidence-driven fallback for
obfuscated targets; prefer a `Fingerprint` with a structural filter when names are stable.

## 5. Verifier rules

`morphy-creator verify <file.kt>` checks structure, not compilation. `score = max(0, 100 - 40*errors - 8*warnings)`, `valid = errors == 0`. Aim ≥90; <80 means fragile fingerprint or missing `compatibleWith`.

Errors: file missing/empty; `@Patch`; `replaceMethod`; no `val \w+ = patch(`; no package declaration; no `object X : Fingerprint(`; fingerprint with no class/name/strings; unbalanced brackets.

The missing-fingerprint error is a limitation for resource-only patches: a patch that only edits resources or the manifest has no bytecode target and therefore no fingerprint. Treat that single message as expected for resource-only patches; do not invent a fake fingerprint to silence it.

Warnings: deprecated `bytecodePatch`/`resourcePatch`; single-anchor fingerprint; generic anchors (`true`, `false`, `error`, `value`, `data`, `result`, short strings <3); no modification call; no `compatibleWith`.

The generator auto-repairs a known set of missing imports on Gradle `unresolved reference` errors (up to 3 attempts): `Fingerprint`, `literal`, `methodCall`, `returnEarly`, `replaceInstruction`, `Compatibility`, `AppTarget`, `patch`. It never invents API or edits patch logic. `import app.morphe.patcher.instructionMatches` is **wrong** — `instructionMatches` is a property of a match result.
