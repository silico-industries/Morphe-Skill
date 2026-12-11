# Objectives, evidence and limitations

Use this when deciding *what* to patch. Everything here is derived from `SatanMerde/Morphy-Patches-Creator` (`presets/objectives.py`, `core/analysis.py`, `core/investigate.py`, `core/preferences.py`, `docs/LIMITATIONS.md`).

## 1. Goal catalogue

| id | Primary signals (what the analyser looks for) | Change strategy | Typical limits |
|---|---|---|---|
| `ads` | `showAd`, `loadAd`, `isAdLoaded`, `shouldShowAd`; AdMob/gms, AppLovin, Unity, IronSource calls | `boolean_false` → `true` → void → clear body (`Z`, `V`) | Server-stitched/video ads survive; vendored SDK internals excluded |
| `premium` | `isPremium`, `hasSubscription`, `hasEntitlement`, `isProVersion`, `checkPurchase`; billing client, RevenueCat/Qonversion; `KEY_PREMIUM`, `is_premium` preference keys | `boolean_true` → `false` → zero (`Z`, `I`, `J`) | Server-verified purchases cannot be granted; requires context evidence |
| `screenshots` | `setFlags`/`addFlags` with literal `0x2000` (`FLAG_SECURE`) | only `drop_flag`: replace literal instruction with `const/16 vN, 0x0` | Custom overlay blanking is not covered |
| `root` | `isRooted`, RootBeer, `checkSu`, `/su`, `magisk`, `test-keys` | `boolean_false` → zero (`Z`, `I`) | Play Integrity strong verdict / TEE out of scope; needs textual or library context |
| `emulator` | `isEmulator`, goldfish, genymotion, generic_x86, bluestacks | `boolean_false` → zero (`Z`, `I`) | Hardware attestation out of scope |
| `tracking` | `logEvent`, `trackEvent`, `setUserId`; Firebase/Adjust/AppsFlyer/Amplitude/Mixpanel entry points | clear body / `return_void` (`V`) | Server logs unaffected; shared crash-report helpers may be lost; generic loggers (slf4j, logback, Guava, jetbrains, squareup) excluded |
| `updates` | `isUpdateRequired`, `forceUpdate`, `needsUpdate`, `showUpdateDialog` | `boolean_false` → void (`Z`, `V`) | Compatibility blocks that disable the app are not fixed |
| `screenshot_watermark` | `drawWatermark`, `addWatermark`, `showWatermark`, `drawLogo`; classes named watermark/overlay/logo | clear body / void (`V`) | OS-level or external overlays out of scope |
| `custom` | The user's own words in method names, class names and string constants | true/false/void/zero (`Z`,`V`,`I`,`J`) | min score 2; best-effort, always review manually |

Shortcut ids are accepted as comma-separated lists (`--for ads,premium`) or as plain English via `auto --prompt "..."`.

## 2. Evidence rule ("no evidence, no patch")

A matched method needs a **primary signal**, otherwise it is discarded:

- a method-name token match (`isPremiumUser` → `is`, `premium`, `user`);
- a call into a known SDK (`com.android.billingclient`, Firebase Analytics, …);
- a blocking literal used with the right call (`0x2000` + `addFlags`);
- or a valid entitlement preference key (below).

Context signals only corroborate: class-name tokens, text constants, return type, parameter count. **Score deductions** lower a method's rank; they are not an automatic rejection: constructors, display-only helpers (`…Hint`, `…Banner`, `…Placeholder`, `…Widget`, `…View`, `get…Label`), compiler-generated methods, obfuscated names, vendored support libraries (`androidx`, `kotlin`, `com.google.android.material`, …). Methods inside a bundled third-party SDK are excluded for decision goals (see the Vendored SDK filter below).

The user's requested change sets the goal. These deductions only order candidates within that goal; they must never remove a method when changing that method's category is precisely what the user asked for.

**Vendored SDK filter:** for `ads`, `premium`, `root`, `emulator`, `updates`, `screenshot_watermark`, methods *inside* a bundled SDK are dropped outright — patching `com.qonversion...getDurationDays` or `FirebaseCrashlytics...isRooted` never changes the app. `tracking` is the exception: it keeps SDK entry points but not generic logging. If the SDK exists but the app keeps no local hook, report **"SDK found, no hook"** and stop.

Other confusions handled by the analyser: `isAdded` ≠ `isAd`; `getHasSubscriptionUpgradeHint` controls an upsell banner, not the entitlement, so it receives a score deduction rather than rejection and remains a valid target when the user asked for UI work or a `custom` change; `FilePathComponents.isRooted` is not root detection.

## 3. Preference-key evidence (survives R8/ProGuard)

Obfuscation renames `isPremiumUser()` to `a()`, but the `SharedPreferences` key usually survives. A constant is treated as an entitlement key only when:

- **Strong tokens** (`premium`, `licen`, `subscri`, `trial`, `entitle`, `vip`, `ad_free`, `no_ads`, …) pass on shape alone.
- **Weak tokens** (`purchas`, `paid`, `unlock`) additionally need a state prefix (`is_purchased`, `hasPaidPlan`, `KEY_PURCHASE`).
- Rejected: package/intent prefixes (`android.`, `com.`, `app_store_`, `firebase_`), analytics events (`…_started`, `…_purchased`), ALL-CAPS event vocabulary, negations (`playlistUnsubscriber` — `unsub` ≠ `subscri`), bare CamelCase event names, purchase bookkeeping (`LAST_QUERY_PURCHASE_HISTORY_TIME`, `PURCHASE_DETAILS_SET`, `*_refresh_time`), URLs.

Evidence levels:
- **method-level** (strongest): the parameterless method carries the key *and* touches `SharedPreferences`; key becomes a fingerprint anchor.
- **class-level**: class owns the key, method is a parameterless `Z`/`I`/`J` getter, class really touches prefs, ≤4 keys and ≤12 methods.

`morphy-creator investigate` ranks each matched method `strong` / `moderate` / `weak` / `none`. Only `strong` and `moderate` may be recommended.

## 4. Boolean polarity — avoid granting the opposite

`choose_strategy()` reads the method name before choosing the returned value:

- Base: `Z` → true/false/zero per goal; `V` → void/no-op; `I`,`J`,`F`,`D`,`String` → zero; other → clear body.
- Chosen `true` + negative word in name (`expired`, `invalid`, `revoked`, `denied`, `blocked`, `disabled`, `missing`, `bad`, `fake`) → return **`false`**. Example: `isTrialExpired` → `false`, not `true`.
- Chosen `false` + positive word (`free`, `premium`, `paid`, `unlocked`, `active`, `granted`, `licensed`) → return **`true`**.
- `hasNoAds`, `isAdFree`, `removeAd`, `withoutAd` → return **`true`** (negative wording, positive state).

Word matching uses camelCase/snake_case boundaries, not raw substrings.

## 5. Fingerprint quality gate

`core/fingerprint.py` re-counts matches in the APK:

| Verdict | Meaning | Action |
|---|---|---|
| `unique` | exactly one method | use as-is |
| `ambiguous` | several methods share class/name/strings | add a distinctive string or literal filter |
| `missing` | zero matches | discard the match |
| `generic-anchor` | one anchor reused by >200 methods | unstable; add structural filters or pin the version |

For obfuscated targets add `methodCall(...)` filters on stable callees and `AppTarget(version = "...")`; class/method names change every release.

## 6. Limits to state explicitly (do not promise otherwise)

- **Server-side entitlements — apply the decision-authority rule.** Some subscriptions only gate a local boolean; those are patchable. Others are confirmed by the backend — a purchase token validated server-side, an entitlement returned by the app's API, or a subscription verified through the app's **website / web account** — and no client patch changes that verdict. Verification that is **server-to-server** (not client-to-server) is outside the app's manipulation boundary. Hybrids are very common: the local check unlocks the menus/UI, but the server still withholds the actual feature or data. Never claim success from a changed UI alone: confirm the real feature with network access on, and say plainly when the server remains the decisive authority.
- **Hardware attestation** — Play Integrity strong verdict, KeyMint/StrongBox/TEE live below Dalvik bytecode.
- **Commercial packers** — Legu, Jiagu, SecNeo, Bangcle, DexGuard encrypt DEX; detect and report, require an unpacked dump; never guess targets.
- **Runtime-loaded code** — downloaded bytecode is invisible to static analysis.
- **Native-only decisions** — logic in `.so` is outside Morphe's bytecode patching.
- **Cross-platform UI** — Flutter AOT and React Native / Hermes keep the decision outside Dalvik. See the check below.
- **Fragile fingerprints** — app updates can rename classes/methods/strings or reorder instructions; no patch is update-proof.
- **Global "remove ads"** — only the local pattern; other ad paths may remain.

### Framework and protection check (before hunting)

Do this before searching for a method. Witnesses are files and call sites inside the package, never the app's brand name. Record what you actually found in `REPORT.txt` when a deliverable is in progress. If `apkid` or `uvx apkid` is already on `PATH`, record its compiler, obfuscator and packer lines and do not treat a guess as proof. If it is absent, continue; do not install it for this check.

| Witness | Case | Consequence |
|---|---|---|
| `lib/<abi>/libflutter.so` and `lib/<abi>/libapp.so` | Flutter AOT | Dart logic is in `libapp.so`, not in DEX. A bytecode fingerprint usually cannot change that screen. Continue only for a platform-channel or Android API call you can cite in smali, and say the rest is out of reach. |
| `assets/index.android.bundle` (Hermes bytecode when `libhermes.so` is present) | React Native | The feature may live in JS or Hermes bytecode. Java is often only the bridge. Continue only when the requested change is that bridge. |
| `Ldalvik/system/DexClassLoader;` or `InMemoryDexClassLoader` loading a DEX/JAR that is not in this package | Dynamic code | Static analysis sees the loader. Do not fingerprint the stub and call it the feature. |
| APKiD packer hit, or known packer libraries such as `libjiagu.so`, `libDexHelper.so`, `libsecexe.so`, or a tiny encrypted stub DEX | Packed/encrypted | Report the blocker. Targets inside the stub are not real. An unpacked dump is required before any fingerprint. |

A witness limits the claim. It does not cancel the task when part of the requested change is still ordinary Dalvik code: patch that part and name the limit. If the decision exists only in Dart AOT, JS/Hermes, a DEX that is not in the file, or a packed stub, stop. Do not promise a standard bytecode fingerprint for Flutter native logic or packed code.

### Who decides: client or server (premium / subscriptions)

| Case | Decisive authority | What a patch can achieve |
|---|---|---|
| Local gate: `if (isPremium) showFeature()`, pref key, local getter | the **client** | winnable — flip the branch / return value |
| Server gate: entitlement in an API response, purchase token verified by the backend, subscription confirmed on the provider's website/web account | the **server** (server-to-server, not client-to-server) | not winnable from the APK; only the UI can change, never the actual entitlement |
| Hybrid: local unlock plus server-delivered data | both; server has the final word | partial — UI opens, premium data/features stay locked |

To classify: trace whether the value comes from `SharedPreferences`/a local method or from a network response; look for API calls returning entitlement fields and for server-side purchase validation. A network request alone does not prove server authority: if the backend only stores or echoes a client-supplied value, static analysis cannot settle the case. During an authorized device test, gather runtime evidence that separates those cases—for example, observe the server-dependent operation and, when client-supplied entitlement state is suspected, compare the relevant request and response. Do not stop at "the Premium badge appeared". If runtime evidence is unavailable, not authorized, or inconclusive, report the authority as unconfirmed.

Real reference cases from the upstream README: Cryptomator 2.1.0 (342k methods, `returnEarly`, ~690 KB bundle), Showly 3.72.0 (obfuscated, `methodCall` + `AppTarget`), Claude 1.261113.19 (`literal(0x2000)` + `replaceInstruction`).

## 7. Investigation workflow with MCP tools

`morphy-creator mcp` exposes: `morphy_list_goals`, `morphy_inspect_apk`, `morphy_create_patch`, `morphy_xrefs`, `morphy_search_strings`, `morphy_preferences`, `morphy_class_details`, `morphy_investigate`, `morphe_unpack_apk`, `morphe_decompile_java`, `morphe_build_bundle`. A productive evidence chain:

1. `morphy_search_strings "KEY_PREMIUM"` → methods containing the literal.
2. `morphy_class_details <class>` → methods, strings, calls, fields.
3. `morphy_xrefs <method>` → callers/callees up to the activity that consumes the decision.
4. `morphy_preferences app.apk` → entitlement keys and getters.
5. `morphy_investigate app.apk --goal "..."` → ranked dossier.
6. Confirm the chosen method in smali (path, signature, instruction index, exact line). JADX and this dossier do not replace that line.
7. Only then generate Kotlin, and only after design approval when the output is an existing repository or the change is not yet proven on a device.
