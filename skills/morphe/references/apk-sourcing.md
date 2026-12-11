# APK sourcing (before analysis)

Use this when the user has no APK file, or when the app's original build matters to the patch: Play-delivered apps with device-specific splits, native libraries, or region/ABI variants. This is upstream of `references/direct-apk-modification.md`; the artifact you obtain here is the input to analysis and to the patcher.

## Two acquisition paths

### A. `apkeep` (fetch a specific original build)

`EFForg/apkeep` is a Rust CLI that downloads APKs from Google Play, F-Droid, or APKPure. Install a release binary, `cargo install apkeep`, `pkg install apkeep` in Termux, or use `ghcr.io/efforg/apkeep:stable`. Check with `apkeep --version`; if missing, ask the user to install it or provide the APK.

**Google Play authentication** (default source): get a one-time OAuth token from `https://accounts.google.com/EmbeddedSetup`, exchange it for a long-lived AAS token, then download:

```bash
apkeep -e 'someone@gmail.com' --oauth-token oauth2_4/...        # prints AAS token
apkeep -a com.instagram.android -e 'someone@gmail.com' -t <aas_token> .
```

An auth token from a dispenser (Aurora-style `ya29...`) can be used with `--auth-token <token> --accept-tos`. Store credentials in `~/.config/apkeep/apkeep.ini` under `[google]` (`email`, `aas_token` or `auth_token`), or pass `-i <path>`; never commit tokens.

**Versions and sources:** `-a pkg@version` pins a version, and `-l -a pkg -d f-droid|apk-pure` lists versions — both work with APKPure/F-Droid. Google Play does not expose old versions: `-a pkg@version` is skipped and `-l` reports that older versions are unavailable. `-d f-droid|apk-pure|google-play` selects the source. APKPure is for research only. Paid/DRM apps are unavailable. Region-locked apps must first be bound to the account from a region where they are available.

**Device-specific options** matter when the patch touches native libraries or split resources:

```bash
apkeep -a com.instagram.android -d google-play -o device=ad_g3_pro,locale=es_MX,timezone=America/Mexico_City -e ... -t ... .
apkeep -a hk.easyvan.app.client -d google-play -o split_apk=true -e ... -t ... .
```

- `device` / `device_properties_file`: use a profile matching the user's device (default `px_9a`); an exported `device.properties` from a spoof manager is accepted.
- `locale`, `timezone`: default `en_US`, `UTC`.
- `split_apk=true`: try a split APK, fall back to a full APK.
- `include_dex_metadata=true`: include the DexMetadata (`dm`) cloud profile.
- `include_additional_files=true`: include `obb` expansion files.

### B. Extract the installed app from the user's device

Ask the user to install the original app from the store, then copy/extract the installed app into `.apks`, `.apkm`, or `.xapk`. This yields the base APK plus the exact splits delivered to that device: ABI-specific `.so` libraries, density, language, and platform splits. Keep that container. It is the file Morphe Desktop/Manager must be given. `morphy-creator merge bundle.apkm` may extract the base APK for reading only. Do not use `bundletool` on Play-style `.apks` archives (no `toc.pb` → `NullPointerException`).

## What may be read, and what must be patched

- You may unzip a split container, or run `morphy-creator merge`, to read the base member (manifest and DEX). Say in the report that this file is analysis-only.
- `java -jar morphe-desktop-*-all.jar patch` must receive the original `.apk`, `.apkm`, `.xapk`, or `.apks`. Do not pass an extracted `base.apk` in its place, and do not replace the user's container with that base and call the base the deliverable.
- If the file you read and the file you patch are different paths, name both in `REPORT.txt`.
- A single full `.apk` is a valid input when that is the original artifact. Preferring one never means discarding splits and patching whatever base remains.
- Morphe merges splits itself. Patching only the base drops ABI `.so` libraries, density resources and language splits. The installed app can crash or show broken screens.
- Do not use `bundletool` on Play-style `.apks` (no `toc.pb`).

## Decision rule

- If the goal is a normal DEX/resource change and the original artifact is a single full APK of the exact version, use that APK for both reading and patching.
- If the original artifact is a split container, read the base when you need to, and pass the container itself to `patch`. Do this whether or not the change touches native code: the splits are part of the app the user will install.
- If the patch touches native libraries, split resources, or a device-specific entitlement/attestation path, prefer a device-matched `apkeep` download (`split_apk=true` + matching device profile) or the extracted bundle from the device, and still patch that whole bundle.
- If no APK or no credentials/device are available, ask the user; do not guess a source. Never install the downloaded original before patching.

## Verify the artifact

Before analysis, confirm: package name, exact version and build code, device ABI matching, signing certificate, and archive format expected by the patch bundle. Morphe's download-helper contract passes the app's build codes (including the one matching the device ABI), device ABIs, device type, and expected archive format; signature verification from an archive needs Android 11+. Keep the original file and its certificate for rollback and for comparison with the patched output.
