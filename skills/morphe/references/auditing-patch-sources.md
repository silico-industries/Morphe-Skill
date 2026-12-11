# Auditing a patch source (supply chain)

Use this **before recommending, building from, or installing any third-party patch source or pre-built `.mpp`** — not only when Google sign-in is involved. Sources: Morphe FAQ/pre-patched-APK warning, `morphe-patches.software` third-party-source notice, `MorpheApp/morphe-patches` (patch list/README), `MorpheApp/morphe-manager/docs/patch-sources.md`, and the signing/manifest facts in `references/build-and-mpp.md`.

## Core rule

Most published Morphe patch sources are public repositories (GitHub/GitLab/Codeberg), so **source review is a real, available check — use it**. But **open source ≠ safe**: the patch source being public says nothing about the app itself (usually closed source) and nothing about compiled artifacts shipped beside it. A patch is **not an application** — it is a set of instructions for modifying one. Audit **what the patch actually adds to the app**, not the repository README.

## Checklist for the agent

1. **Provenance, not the label.** Is the repo original or a **mirror/fork** ("forked from", commit history, release tags, matching author accounts)? Can the published `.mpp` actually be rebuilt from the published source? A repo that only reposts someone else's compiled bundle with no code is not a reviewable source.
2. **Read the patch code literally.** Open every Kotlin/smali/resource file. In `execute { ... }`, inspect the actual `Fingerprint`, `returnEarly`/`returnLate`, `replaceInstruction`, `addInstructions`, `resourceXml`, `document`, `deleteResource`, `extendWith`, `dependsOn`, `finalize`. Say plainly what changes: "this method returns false", "this flag literal becomes 0", "this layout attribute is hidden". If the agent cannot explain a patch in one sentence, do not install it.
3. **Look for exfiltration and suspicious behaviour.** Network/URL constants and domains with no plausible relation to the app; reads of account/preference/token/SMS/contact data; new permissions, accessibility services, device-admin, notification listeners; reflection/dynamic class loading (`DexClassLoader`, `Class.forName`, `loadClass`); writes to external files; added native libraries; obfuscation/packing of the patch itself; downloads at build or runtime.
4. **Non-open-source parts break the guarantee.** A compiled `.mpe` extension, a fetched binary, a private Gradle repository, or a dependency with no source means the "open-source" label no longer covers what runs in the patched app. Treat those as unreviewed code and say so.
5. **The app itself is usually not open source.** Even a perfectly clean patch modifies a closed-source APK; the risk question is the combination (patch + app + GmsCore/microG + install mode). Do not imply the resulting app is audited because the patch repo is public.
6. **Stars are a weak signal, not a verdict.** More stars → more people *may* have looked at the code → slightly less suspicion. Fewer stars → fewer eyes → more caution. Never present star count as proof of safety; a popular repo can still ship a bad release.
7. **Verify what you install.** Prefer building the `.mpp` yourself from reviewed source; check the bundle manifest (`Patcher-Version`, `Name`, `Version`) and its published signing key, and compare any prebuilt bundle against a local build. If you cannot review or rebuild it, do not install it. Never install a pre-patched APK from an unverified third party.
8. **Community bundles are third-party.** Morphe officially supports YouTube, YT Music and Reddit; other sources in `morphe-patches.software` are maintained by their authors and not reviewed by Morphe. Say that explicitly.

## Suggested agent wording

> "Most patch sources are open on GitHub — good, we can read what they do. Open source alone is not a safety guarantee: I checked what the patch injects (methods/flags/resources/network calls/extensions), whether the repo is original or a mirror, and whether any part is a compiled blob or an unrelated external domain. Stars only tell us how many people *might* have reviewed it. Prefer building from this reviewed source yourself rather than installing someone else's pre-patched APK."
